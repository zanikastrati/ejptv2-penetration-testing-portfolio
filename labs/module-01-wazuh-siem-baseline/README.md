# Module 01 - Wazuh SIEM Baseline, UFW Integration & Detection Rule 100100

## Objective & Attack/Audit Vector
Establish an isolated Host-Only security monitoring baseline (192.168.56.0/24) running Wazuh SIEM (192.168.56.106), verify REST API and agent enrollment listeners, integrate UFW firewall telemetry into wazuh-logcollector, and validate custom rule 100100 mapped to MITRE ATT&CK T1046 (Network Service Discovery).

## Affected Systems & Commands Executed
- Wazuh SIEM All-in-One VM (Ubuntu Server 24.04 LTS, enp0s8: 192.168.56.106)
- Windows 11 Pro Host (Wazuh Root CA 7A4CFBF248658ACAF1A1D865365FB504DC2C18D5 imported to CurrentUser\Root)
- Metasploitable2-Lab (192.168.56.103 - ARP FAILED / 100% packet loss during baseline verification)

~~~bash
systemctl is-active wazuh-manager wazuh-indexer wazuh-dashboard
sudo cp /var/ossec/etc/ossec.conf /var/ossec/etc/ossec.conf.bak
sudo /var/ossec/bin/wazuh-analysisd -t
sudo systemctl restart wazuh-manager
sudo tee /var/ossec/etc/rules/local_rules.xml >/dev/null <<'EOF'
<group name="local,syslog,firewall,">
  <rule id="100100" level="5">
    <decoded_as>kernel</decoded_as>
    <match>[UFW BLOCK]</match>
    <description>UFW firewall blocked connection attempt.</description>
    <mitre>
      <id>T1046</id>
    </mitre>
    <group>firewall_block,</group>
  </rule>
</group>
EOF
sudo /var/ossec/bin/wazuh-logtest <<'EOF'
2026-12-26T17:18:09.668888+00:00 wazuh-siem kernel: [UFW BLOCK] IN=enp0s8 OUT= MAC=08:00:27:87:16:dd:0a:00:27:00:00:0c:08:00 SRC=192.168.56.1 DST=192.168.56.106 LEN=52 TOS=0x00 PREC=0x00 TTL=128 ID=59015 DF PROTO=TCP SPT=57853 DPT=22 WINDOW=65535 RES=0x00 SYN URGP=0
EOF
curl -k -s -o /dev/null -w "%{http_code}\n" https://127.0.0.1:55000
sudo ss -tulpn | grep -E "1514|1515"
sudo /var/ossec/bin/manage_agents -l
ping -c 2 -W 2 192.168.56.103 || true
~~~

## Verification Outputs & Detection Artifacts
- Core services active: wazuh-manager, wazuh-indexer, wazuh-dashboard.
- Logcollector confirmed monitoring /var/log/ufw.log (INFO 1950).
- wazuh-logtest v4.9.2 matched custom rule 100100 (level 5, MITRE T1046, Alert to be generated) on [UFW BLOCK] TCP/22 from 192.168.56.1.
- API listener on 55000/tcp returned HTTP 401; wazuh-authd (1515/tcp) and wazuh-remoted (1514/tcp) active; client.keys empty (0 bytes).
- Metasploitable2-Lab (192.168.56.103) remained unreachable (ARP FAILED, 100% packet loss).

## Remediation & Hardening Takeaways
- Back up ossec.conf before editing localfile collectors and validate XML with wazuh-analysisd -t.
- Use custom rules in local_rules.xml when native rulesets lack distribution-specific UFW block coverage.
- Restrict 1514/1515/55000 access to the isolated 192.168.56.0/24 Host-Only network and verify target reachability before running active scans.
