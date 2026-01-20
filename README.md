# 🕵️‍♀️ Employee Misconduct – Network & Disk Forensics Simulation

This is a detailed forensic investigation simulation focused on insider threat and employee framing. It showcases forensic techniques across disk analysis, network packet inspection, deception tactics, and email traceability.

📄 Full Report: [EmployeeMisconduct_.pdf](./EmployeeMisconduct_.pdf)

---

## 🔍 Project Summary

In this simulation, Person A and Person B attempt to frame Person C by:

- Planting a file (`Meeting_Notes.txt`) containing Base64-encoded executive credentials
- Simulating network access patterns to impersonate Person C
- Using deceptive file hosting and packet manipulation to mask their activities

---

## 🛠️ Tools Used

- 🧠 **Autopsy**, **FTK Imager** (Disk Forensics)
- 🕸️ **Wireshark**, **tcpdump**, **Scapy** (Network Analysis)
- 🔧 **Apache Tomcat** (HTTP file drops), **Kali Linux**, **Base64 Decoder**
- ✉️ **Gmail Logs, DMARC/DKIM/SPF Analysis**, Google Drive forensic traces

---

## 📁 Key Investigative Elements

### 1. 🧾 Disk Artifact: `Meeting_Notes.txt`
- Base64-encoded sensitive content found at `/home/personc/Documents/`
- Decoded secrets include:
  - First pet: `Fluffy`
  - Favorite movie: `The Godfather`
- Forensic insight: Timing of creation & access suggests deliberate planting:contentReference[oaicite:0]{index=0}

---

### 2. 🌐 Network Deception Tactics

| Technique          | Description                                                 | Detection Method          |
|--------------------|-------------------------------------------------------------|---------------------------|
| HTTP Port Switching| Used port 8080 to mimic file transfer to Person C          | Wireshark Port Filter     |
| IP Spoofing        | Simulated SSH login from Person C's IP                     | TCP SYN packets via Scapy |
| ICMP Exfiltration  | Covert password transfer embedded in ping packets          | `tcpdump -X`              |

🖼️ *See pages 5–11 in the PDF for screenshots and traffic capture details.*

---

### 3. 💻 Log and Email Forensics

- Gmail activity confirmed `Meeting_Notes.txt` interaction at the time of file transfer
- Google Docs access, email send logs, and file `.lnk` shortcuts corroborate usage
- Full email header shows valid SPF, DKIM, DMARC — confirming authenticity:contentReference[oaicite:1]{index=1}

---

## 📊 Learning Outcomes

- ✅ Designed a realistic internal threat simulation scenario
- ✅ Captured disk and network artifacts for analysis
- ✅ Identified deception techniques used in insider attacks
- ✅ Practiced end-to-end forensics: acquisition → analysis → attribution

---

## 🧠 Author

**Devika Kishor**  
Graduate Student, Cybersecurity @ Florida Institute of Technology  

---

## 📝 Repo Contents

```

.
├── EmployeeMisconduct_.pdf   # Complete forensic investigation report
├── README.md                 # This file

```

---

## ⚠️ Disclaimer

All actions simulated here are for educational purposes only and comply with ethical hacking principles.
```
