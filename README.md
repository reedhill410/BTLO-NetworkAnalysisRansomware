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

<img width="2559" height="1439" alt="Screenshot 2026-12-06 150443" src="https://github.com/user-attachments/assets/c24551fe-1dcf-4996-a8b9-05cdaa7759ca" />


---

# 1. Initial Reconnaissance

### Evidence Collected

- `ransom_traffic.pcap`
- `help_recover_instructions.txt`
- Encrypted Tender document

<img width="743" height="186" alt="Screenshot 2026-12-06 151202" src="https://github.com/user-attachments/assets/518aba85-df38-40a1-a800-37227093085d" />


### Findings

**Victim Operating System:**
- Windows 7 Service Pack 1
- 32-bit
- Build 7601

<img width="1698" height="701" alt="Screenshot 2026-12-06 151419" src="https://github.com/user-attachments/assets/be6565f7-13db-4610-95eb-c4f9d1b42f3f" />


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
http
```

<img width="1278" height="1437" alt="Screenshot 2026-12-06 153106" src="https://github.com/user-attachments/assets/8eea4a87-33e6-4969-be83-74d087da3929" />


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

Identified an HTTP GET request showing the victim downloading the ransomware executable from an HTTP server.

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

<img width="508" height="764" alt="Screenshot 2026-12-06 154211" src="https://github.com/user-attachments/assets/835174c8-2b54-499b-90cf-b81342f0161e" />

2. Located and extracted `safecrypt.exe` (Extracted in a Kali Linux VM to mitigate risk while working with a known virus).

<img width="744" height="547" alt="Screenshot 2026-12-06 154225" src="https://github.com/user-attachments/assets/95b76b72-ff03-4f9f-a738-86b6e8ec079a" />
<img width="2554" height="1416" alt="Screenshot 2026-12-06 155431" src="https://github.com/user-attachments/assets/7637e50e-b393-4458-9fd4-082dc4dd8fb5" />

3. Calculated the MD5 hash using Kali Linux.

<img width="2555" height="1430" alt="Screenshot 2026-12-06 180028" src="https://github.com/user-attachments/assets/b3d61081-68b2-4742-bda6-3d66ef6b8ac9" />
<img width="484" height="446" alt="Screenshot 2026-12-06 180042" src="https://github.com/user-attachments/assets/c9c63725-59a0-49dc-90e6-a89201a592d5" />


### Findings

**MD5 Hash:**

```text
4a1d88603b1007825a9c6b36d1e5de44
```

### Analysis

Submitted the MD5 hash to VirusTotal to identify the ransomware family and gather threat intelligence.

<img width="2559" height="1439" alt="Screenshot 2026-12-06 180215" src="https://github.com/user-attachments/assets/c60269f6-c2a1-4557-8482-070f846806ac" />
<img width="2559" height="1439" alt="Screenshot 2026-12-06 180251" src="https://github.com/user-attachments/assets/3566c226-fd75-4049-b406-d1169d07692d" />


**Malware Identification:**

TeslaCrypt

---

# 4. Ransomware Analysis

### Objective
Examine the ransom note to identify the encryption algorithm claimed by the ransomware.

### Evidence

`help_recover_instructions.txt`

<img width="2559" height="1437" alt="Screenshot 2026-12-06 180712" src="https://github.com/user-attachments/assets/79b2e327-9c76-4b94-9f29-7eb8f67dac1d" />


### Findings

**Encryption Algorithm (according to ransom note):**

RSA-4096

<img width="592" height="470" alt="Screenshot 2026-12-06 180808" src="https://github.com/user-attachments/assets/59d706bd-cdda-458e-9181-36a1a3ec87be" />


### Analysis

Reviewed the ransom note to identify the encryption algorithm referenced by the attackers.

---

# 5. DNS Traffic Analysis

### Objective
Identify the domain associated with ransomware-related network traffic.

### Wireshark Filters

Display DNS traffic:

```wireshark
dns
```

<img width="2548" height="756" alt="Screenshot 2026-12-06 181125" src="https://github.com/user-attachments/assets/1733a098-c21e-4ba0-bd25-9bae9a2f65a3" />

Filter domains beginning with the letter D:

```wireshark
dns.qry.name matches "(?i)^d"
```

<img width="2555" height="407" alt="Screenshot 2026-12-06 181252" src="https://github.com/user-attachments/assets/54cc49a0-c41d-4b1d-97e7-7a762cddace6" />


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
- Trendmicro Ransomeware File Decryptor

### Procedure

1. Located the encrypted Tender document.

<img width="672" height="498" alt="Screenshot 2026-12-06 183055" src="https://github.com/user-attachments/assets/ce00a8f7-30aa-4559-8015-94578e4ddec1" />

   
2. Identified the ransomware family as TeslaCrypt.

<img width="489" height="545" alt="Screenshot 2026-12-06 183023" src="https://github.com/user-attachments/assets/9fad0677-4e04-437c-8b10-3032c99a32db" />

3. Verified the recovered document.

<img width="1289" height="507" alt="Screenshot 2026-12-06 183114" src="https://github.com/user-attachments/assets/8f41c208-1f26-4b4a-baf1-126ddd4ed18a" />


### Findings

**Recovered File:** ```Tender.pdf```

**Challenge Flag:**

```text
BTLO-T3nd3r-Fl@g
```

<img width="1065" height="1380" alt="Screenshot 2026-12-06 183121" src="https://github.com/user-attachments/assets/d20c23e6-9815-4c1b-90f3-feb5144dbeb0" />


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

<img width="2559" height="1439" alt="Screenshot 2026-12-06 183222" src="https://github.com/user-attachments/assets/fb6cd0c7-1740-4721-93f6-282898e24cd9" />
