# ACTIVE-RECON-LAB-4

# Lab 4: Active Footprinting / Reconnaissance
* **Name:** Jad Nafis bin Jefri
* **Student ID:** 52215226018
* **Class**: L01:B01
* **Subject:** Vulnerability Analysis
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

**Procedure & Explanation:**
Checked active network interfaces (`ip -br addr`) and routing table entries (`ip route`) on the Kali Linux VM to verify IP addressing, interface state, and default gateway routing before launching active probes.

**Command executed:** `ip -br addr && ip route`

<img width="624" height="263" alt="image" src="https://github.com/user-attachments/assets/05efef01-6936-4ff8-9b0c-f0e1423bb431" />



---

## Findings, Evidence, and Limitations (Interpretation / Analysis)


### 1. TCP Port & Service Version Scan (Nmap)

- **Command/Action:** Executed Nmap service/version detection (-sV) on ports 80 and 443 against juice-shop.herokuapp.com to identify open ports and exposed service banners.

<img width="624" height="565" alt="image" src="https://github.com/user-attachments/assets/0d767d43-e716-4301-9eb3-4295ccd6d7c1" />


<img width="624" height="565" alt="image" src="https://github.com/user-attachments/assets/ab8d10e1-1fd3-444e-91ad-1e675bf2302c" />

- **Findings & Explanation:** Ports 80/tcp and 443/tcp are open and reachable, with responses handled through Heroku's edge infrastructure. This confirms HTTP and HTTPS reachability while showing that cloud routing mediates direct banner probes.



### 2. HTTP / HTTPS Response Header & Banner Enumeration

- **Command/Action:** (curl -I / nmap --script http-headers) to https://juice-shop.herokuapp.com/ to inspect response headers, server banners, redirect behavior, and security headers.

<img width="906" height="355" alt="Screenshot 2026-12-04 165658" src="https://github.com/user-attachments/assets/07164b4f-7bd4-4d80-b0f0-c933c191ec37" />


- **Findings & Explanation:** Inspected HTTP status codes ( Server/platform headers, caching/proxy headers, and presence or absence of security headers). HTTP/2 503 from Heroku (server: Heroku, via: 2.0 heroku-router)


### 3. TLS / SSL Certificate & Cipher Footprinting

- **Command/Action:** Inspected the TLS certificate chain, subject/SAN domains (herokuapp.com), issuer, and validity period on port 443 using openssl s_client or Nmap's ssl-cert script.

<img width="915" height="928" alt="image" src="https://github.com/user-attachments/assets/4a42b032-2063-46e6-98c7-a935e981d630" />

<img width="902" height="925" alt="Screenshot 2026-12-04 170407" src="https://github.com/user-attachments/assets/f8e20263-9273-4521-8a9a-393abf2f1c8c" />

- **Findings & Explanation**: Retrieved TLS certificate details including issuer, Subject Alternative Names (SANs), and expiration dates. Certificate metadata helps verify hostname alignment, TLS configuration, and associated domain/infrastructure clues.


### 4. Web Endpoint, Directory & Asset Discovery

- **Command/Action:** Probed common web paths/endpoints on https://juice-shop.herokuapp.com/ (using gobuster, ffuf, or curl) to observe how the server responds to known or common application routes.

<img width="901" height="352" alt="image" src="https://github.com/user-attachments/assets/f83c9ca8-5513-4b56-a183-fde607bbd5be" />


- **Findings & Explanation**: Observed HTTP response codes (200, 301/302, 400, 403, 404) across tested paths. Comparing status codes and response sizes shows how the edge proxy or application routes valid vs. non-existent paths.


### 5. HTTP Methods & Application Fingerprinting Probe

- **Command/Action:** Tested allowed/supported HTTP methods (OPTIONS / GET / HEAD) and basic web fingerprinting against https://juice-shop.herokuapp.com/ to understand request handling and client-side application structure.

<img width="907" height="290" alt="Screenshot 2026-12-04 172139" src="https://github.com/user-attachments/assets/79c3c743-6eb1-4b16-8245-8b8768887d07" />


  
- **Findings & Explanation**: Recorded server responses to OPTIONS and application entry requests. Understanding permitted HTTP methods and front-end behavior helps scope later authorized web assessment activities. (HTTP/2 204 response and access-control-allow-methods: GET,HEAD,PUT,PATCH,POST,DELETE + access-control-allow-origin)



---

### 2. Evidence Interpretation
* **What it proves:**
  * Ports 80/tcp (HTTP) and 443/tcp (HTTPS) are open and actively accepting connections, with traffic routed through Heroku's cloud platform.
  * Each active footprinting activity provides observable external indicators (open ports, HTTP headers, TLS certificate metadata, path responses, and HTTP method handling) from the attacker's vantage point.
    
* **What it suggests:**
  * The target uses a cloud reverse-proxy / load-balancing layer that terminates or routes incoming connections based on HTTP host headers and TLS SNI.
  * Edge routing and platform controls shape how external scanners and HTTP clients interact with the application.
    
* **What it cannot establish (Limitations):**
  * No Vulnerability Proof: Identifying open ports (80/tcp, 443/tcp), headers, or endpoints confirms reachability—not exploitable vulnerabilities—without deeper authorized testing.
  * Cloud Proxy & Edge Abstraction: Cloud load balancers and reverse proxies (such as returning default HTTP 400/404 pages or abstracting backend services) can mask internal application versions and obscure direct backend fingerprints.
  * Cloud-hosted platforms often employ rate-limiting, edge firewalls, or load balancers that can cause Nmap to experience scan delays, timeouts, or filtered port responses.
  * Rate Limiting & Latency: Cloud-hosted targets may introduce network latency, throttling, timeouts, or filtered responses during active scans, increasing scan times and affecting consistency.



  

  

  
