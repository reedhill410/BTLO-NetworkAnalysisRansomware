# BTLO – Network Analysis: Ransomware

## Lab Overview

| Category | Details |
|---|---|
| Platform | Blue Team Labs Online (BTLO) |
| Challenge | Network Analysis - Ransomware |
| Difficulty | Medium |
| Category | Network Forensics / Malware Analysis |
| Tools Used | Wireshark, Kali Linux, VirusTotal, Trendmicro Ransomeware File Decryptor |

### Objective

Investigate a ransomware infection by analyzing network traffic, identifying the malicious executable, examining its characteristics, identifying associated infrastructure, and recovering an encrypted document to obtain the challenge flag.

---

# 1. Initial Reconnaissance

### Evidence Collected

- `ransom_traffic.pcap`
- `help_recover_instructions.txt`
- Encrypted Tender document

### Tools Used

- Wireshark
- Kali Linux

### Findings

**Victim Operating System:**
- Windows 7 Service Pack 1
- 32-bit
- Build 7601

**Notes:**
- Examined PCAP metadata using Wireshark.
- Identified the operating system associated with the captured traffic.

---

# 2. Network Traffic Analysis

### Objective
Identify the ransomware download location and executable.

### Wireshark Filters

Filter HTTP requests:

```wireshark
http.request
```

Filter communication between the victim and download server:

```wireshark
ip.addr == 10.0.2.4 && ip.addr == 10.0.2.15
```

### Findings

**Victim IP Address:**
`10.0.2.4`

**Download Server:**
`10.0.2.15`

**Ransomware Download URL:**

`http://10.0.2.15:8000/safecrypt.exe`

**Ransomware Executable:**
`safecrypt.exe`

### Analysis

Identified an HTTP GET request showing the victim downloading the ransomware executable from an internal HTTP server.

---

# 3. Malware Identification

### Objective
Extract the ransomware executable and identify it using file hashing and threat intelligence.

### Tools Used

- Wireshark
- Kali Linux
- VirusTotal

### Procedure

1. Navigated to File → Export Objects → HTTP in Wireshark.
2. Located and extracted `safecrypt.exe`.
3. Calculated the MD5 hash using Kali Linux.

```bash
md5sum safecrypt.exe
```

### Findings

**MD5 Hash:**

```text
4a1d88603b1007825a9c6b36d1e5de44
```

**Malware Identification:**

TeslaCrypt

### Analysis

Submitted the MD5 hash to VirusTotal to identify the ransomware family and gather threat intelligence.

---

# 4. Ransomware Analysis

### Objective
Examine the ransom note to identify the encryption algorithm claimed by the ransomware.

### Evidence

`help_recover_instructions.txt`

### Findings

**Encryption Algorithm (according to ransom note):**

RSA-4096

### Analysis

Reviewed the ransom note to identify the encryption algorithm referenced by the attackers.

Note: The algorithm claimed in the ransom note should be distinguished from the actual encryption implementation used by TeslaCrypt.

---

# 5. DNS Traffic Analysis

### Objective
Identify the domain associated with ransomware-related network traffic.

### Wireshark Filters

Display DNS traffic:

```wireshark
dns
```

Identify DNS queries originating from the victim:

```wireshark
ip.src == 10.0.2.4 && dns.flags.response == 0
```

Filter domains beginning with the letter D:

```wireshark
dns.qry.name matches "(?i)^d"
```

### Findings

**Suspicious Domain:**

`dunyamuzelerimuzesi.com`

### Analysis

Examined DNS queries originating from the infected workstation and identified a domain associated with the ransomware activity.

---

# 6. File Recovery and Decryption

### Objective
Recover the encrypted Tender document and retrieve the BTLO challenge flag.

### Tools Considered

- Kali Linux
- TeslaDecrypt
- Alternative TeslaCrypt recovery utilities

### Procedure

1. Located the encrypted Tender document.
2. Identified the ransomware family as TeslaCrypt.
3. Researched compatible decryption utilities.
4. Attempted recovery without executing the ransomware.
5. Verified the recovered document.

### Findings

**Decryption Status:** [Pending]

**Recovered File:** [Insert filename]

**Challenge Flag:**

```text
[INSERT FLAG HERE]
```

---

# 7. Key Takeaways and Skills Learned

Through this investigation, I gained practical experience with:

- Network traffic analysis using Wireshark.
- Identifying operating systems through PCAP metadata.
- Analyzing HTTP requests and file downloads.
- Extracting files from network packet captures.
- Calculating MD5 file hashes in Kali Linux.
- Using VirusTotal for malware identification.
- Analyzing ransomware ransom notes.
- Understanding DNS traffic and suspicious domain activity.
- Identifying ransomware infrastructure.
- Investigating file encryption and recovery methods.

---

# 8. Conclusion

This investigation demonstrated the importance of network forensics during ransomware incident response.

By analyzing the provided PCAP file, I identified the ransomware download, extracted and hashed the malicious executable, identified the malware as TeslaCrypt, examined the ransom note, and identified a domain associated with the ransomware activity.

The final stage of the investigation involved recovering the encrypted Tender document and retrieving the challenge flag.

---

## Disclaimer

This writeup documents an educational cybersecurity lab performed through Blue Team Labs Online.

All malware analysis and recovery activities were conducted for educational purposes in a controlled environment.

**No malicious executables should be executed on a personal or production system.**
