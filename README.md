# ACTIVE-RECON-LAB-4

# Lab 4: Active Footprinting / Reconnaissance
* **Name:** Jad Nafis bin Jefri
* **Student ID:** 52215226018
* **Subject:** Vulnerability Analysis
* **Submission Due Date:** 20/11/2026
---

  ## Target Setup (Victims)
* **Chosen Target:** OWASP Juice Shop
* **Target URL / Host:** `https://juice-shop.herokuapp.com/`
* **Scope Limitation:** Testing was strictly limited to web services running on ports 80 and 443.
---
  ## Own Hosts (Attacker)
* **Attacker OS:** Kali Linux (VirtualBox VM)
* **Network Adapter Mode:** NAT / Host-Only 
* **Network Interface & Routing Evidence:**

Command executed: `ip -br addr, ip route'

<img width="624" height="263" alt="image" src="https://github.com/user-attachments/assets/05efef01-6936-4ff8-9b0c-f0e1423bb431" />




---

## Findings, Evidence, and Limitations (Interpretation / Analysis)

### 1. Active Scan Evidence
Command executed: `nmap -sV -p 80,443 juice-shop.herokuapp.com`

<img width="624" height="565" alt="image" src="https://github.com/user-attachments/assets/0d767d43-e716-4301-9eb3-4295ccd6d7c1" />


<img width="624" height="565" alt="image" src="https://github.com/user-attachments/assets/ab8d10e1-1fd3-444e-91ad-1e675bf2302c" />



---

### 2. Evidence Interpretation
* **What it proves:**
  * Ports `80/tcp` (HTTP) and `443/tcp` (HTTPS) are open and actively accepting connections, and the target infrastructure is managed by Heroku's routing layer.
    
* **What it suggests:**
  * The application utilizes a cloud reverse proxy setup that routes traffic based on HTTP headers and TLS handshakes (SNI).
    
* **What it cannot establish (Limitations):**
  * Because the cloud load balancer intercepts direct raw probes (returning default HTTP 400/404 error pages), Nmap's `-sV` scan cannot directly map out the deep internal application framework version or verify specific backend vulnerabilities without authorized authenticated testing.
  * Identifying open ports (80/tcp and 443/tcp) and service headers proves that the web server is online and accessible, but it does not confirm the presence of exploitable security     vulnerabilities or flaws without deeper authorized testing.
  * Cloud-hosted platforms often employ rate-limiting, edge firewalls, or load balancers that can cause Nmap to experience scan delays, timeouts, or filtered port responses.
    
* **Operational Risk / Note:**
  * Cloud-hosted targets introduce latency and throttling during service version scans, which can increase scan durations and obscure exact software signatures.


  

  

  
