# noc-in-a-box
NOC L1 home lab: monitoring, 10 incidents and SNMP hardening
# NOC in a Box

NOC L1 home lab for monitoring and troubleshooting practice.

- [Final report](final-report.txt)
- [Screenshots](screenshots)

## Real (run in my lab)
- Ubuntu 24.04 server in VirtualBox
- Zabbix 7.0 monitoring with SNMP
- rsyslog, chrony, UFW
- Wireshark and Nmap

## Simulated
- Head Office and 2 branches with OSPF (Cisco Packet Tracer)
- The 10-minute clock drift in Incident 5 was forced

## Incidents
10 incidents: Apache stopped, wrong SNMP community, disk
filling, high CPU, clock drift, SSH blocked, wrong IP,
switch port shutdown, wrong VLAN, OSPF neighbor down.

## Security hardening
Disabled the default SNMP "public" community and tested it.

Screenshot names starting m7-01 to m7-10 belong to
Incidents 1 to 10, and m8 to the hardening.
