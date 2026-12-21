No.,Source Zone,Source,Destination,Port / Protocol,Action,Justification
1,Users (VLAN 30),Alias_Admin_PC,MGMT (10.10.0.0/24),"TCP 22, 443, 8006",ALLOW,"Admin access to OPNsense, Cisco, Proxmox"
2,Users (VLAN 30),10.30.0.0/24,Servers (10.20.0.0/24),"TCP 80, 443",ALLOW,User access to internal web services
3,Servers (VLAN 20),10.20.0.0/24,Backup (10.60.0.0/24),Scoped backup ports,ALLOW,Scheduled backups/replication
4,Monitoring (VLAN 40),10.40.0.0/24,"MGMT, Servers, Backup","UDP 161, TCP 9100/exporter",ALLOW,Telemetry/metrics scraping (adjust to stack)
5,Guest (VLAN 50),10.50.0.0/24,10.10.0.0/8 (RFC1918 internal),Any,BLOCK,Block guest access to all internal VLANs
6,Backup (VLAN 60),10.60.0.0/24,10.10.0.0/8 (except WAN/NTP),Any,BLOCK,Prevent lateral movement from backup zone
7,Users/Servers/Mon/Guest,VLAN net,OPNsense (Firewall),UDP/TCP 53,ALLOW,Local DNS resolution where required
8,ALL,Any,WAN,Any (per zone policy),ALLOW,Internet egress
9,ALL,Any,Any,Any,BLOCK,Explicit default deny all
