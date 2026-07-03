# NETWORK PORT SCANNING USING NMAP

## Objective:

- To perform network reconnaissance and identify active hosts and open ports within a local area network (LAN) using Nmap.

## Tool Used:

- Nmap (Network Mapper)
- Command prompt

## Methodology:

- This assessment was conducted to discover active devices connected to the local network and identify open or filtered ports. 
- The scan helps in understanding the network exposure and detecting services that may require security review.

## Command Used:

- bash 
nmap -sS 192.168.x.x/24

## Findings and Results:

### Network Scan Summary

- Target Network Range: 192.168.x.x/24
- Active Hosts Detected: 4

### Host 1 — 192.168.x.36

**Open Ports:**

| Port | Service | Status |
|------|----------|---------|
| 135/tcp | msrpc | Open |
| 139/tcp | netbios-ssn | Open |
| 445/tcp | microsoft-ds | Open |
| 2869/tcp | icslap | Open |

### Host 2 — 192.168.x.37

**Filtered Ports:**

| Port | Service | Status |
|------|----------|---------|
| 5060/tcp | sip | Filtered |

### Host 3 — 192.168.x.33

No open ports were detected. All scanned ports were filtered or closed.

### Host 4 — 192.168.x.x

**Open Ports:**

| Port | Service | Status |
|------|----------|---------|
| 53/tcp | DNS | Open |
| 80/tcp | HTTP | Open |
| 443/tcp | HTTPS | Open |
| 1119/tcp | bnetgame | Open |

**Filtered Ports:**

- 23/tcp
- 139/tcp
- 445/tcp

## Security Observations:

- Multiple hosts were discovered on the local network.
- Several systems exposed network services through open TCP ports.
- SMB-related ports (139 and 445) were found open on one host and should be reviewed for security risks.
- Web services were detected on another host through ports 80 and 443.
- Filtered ports indicate the presence of firewall or access-control mechanisms.

## Conclusion:

- The network scan was successfully completed using Nmap. 
- A total of four active hosts were identified within the target network range.
- Several open ports and services were discovered, providing valuable insight into the network's attack surface. 
- Regular network scanning can help identify exposed services and improve overall network security.
