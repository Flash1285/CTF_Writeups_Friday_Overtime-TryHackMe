# 🟣 TryHackMe — Friday Overtime

**Category:** Cyber Threat Intelligence  
**Difficulty:** Easy – Medium  
**Author:** Madhav Garg  
**Platform:** TryHackMe  
**Room:** Friday Overtime  

---

## 📘 Room Summary

You are a **Cyber Threat Intelligence (CTI) Analyst** at PandaProbe Intelligence.  
A high-priority ticket arrives from **SwiftSpend Finance** with suspected malware samples. Your objective is to safely retrieve the samples, analyse them, extract Indicators of Compromise (IOCs), map behaviour to MITRE ATT&CK, and enrich findings using OSINT tools.

This writeup documents the full investigation process — commands used, thought process, resources, and final answers.

---

# 🛠 Tools & Resources Used

- Linux terminal (bash) inside the TryHackMe VM  
- `unzip`, `sha1sum`, `md5sum`  
- Web OSINT: ESET / WeLiveSecurity report, VirusTotal  
- CyberChef (for defanging URLs/IPs)  
- Notes & screenshots (place in `screenshots/`)

---

# 🔍 Full Investigation Process

> Note: All analysis was done in a controlled VM. Do not open malware samples on your host system.

---

## 1) Accessing DocIntel & Retrieving the Sample

1. Start the TryHackMe VM and open the DocIntel web portal (credentials provided by the room).  
2. Open the latest message — it contains `samples.zip` as an attachment and includes the password to extract it.  
3. Download `samples.zip` to the VM's Downloads folder.

_Screenshots:_ `Screenshots/Screenshots_1.png`, `Screenshots/Screenshots_2.png`

---

## 2) Extracting Samples (Password-protected ZIP)

Open a terminal and navigate to the folder containing the downloaded file:

```bash
cd ~/Downloads
ls -lah
# you should see samples.zip
```

Try to unzip:

```bash
unzip samples.zip
```

If prompted for a password, copy the password from the DocIntel message and paste it when prompted.

After extraction, list files:

```bash
ls -lah
# e.g., pRsm.dll  other_module.dll  readme.txt
```

_Screenshots:_ `Screenshots/Screenshots_3.png`

---

## 3) Static Analysis — Hashing the DLL

Compute SHA-1 for `pRsm.dll`:

```bash
sha1sum pRsm.dll
```

**Result:** `9d1ecbbe8637fed0d89fca1af35ea821277ad2e8`

Record the hash in your notes and in a local IOC file.

_Screenshots:_ `Screenshots/Screenshots_4.png`

---

## 4) OSINT — Researching pRsm.dll

Search for `pRsm.dll` using web search engines. The top match is an ESET / WeLiveSecurity article describing a campaign by the Evasive Panda APT group.

Key findings from the report:
- `pRsm.dll` is an add-on module used by the **MgBot** malware framework.
- The module is associated with spying capabilities including audio capture and data exfiltration.
- The article contains network IOCs (URLs, IPs) and timestamps.

Link for reference: ESET / WeLiveSecurity (search "pRsm.dll ESET").

_Screenshots:_ `Screenshots/Screenshots_5.png`
---

## 5) MITRE ATT&CK Mapping

From the article's MITRE ATT&CK section, `pRsm.dll` usage maps to:

- **T1123 – Audio Capture**

Add this mapping to your report for context on attacker behaviour.

_Screenshots:_ `Screenshots/Screenshots_6.png`

---

## 6) Network IOC Extraction & Defanging (CyberChef)

From the ESET article's network section, extract the malicious URL first seen on **2020-11-02**:

Original URL (as listed in report):
```
http://update.browser.qq.com/qmbs/QQ/QQUrlMgr_QQ88_4296.exe
```

Defang it with CyberChef (Operation: *Defang URL*), producing:
```
hxxp[://]update[.]browser[.]qq[.]com/qmbs/QQ/QQUrlMgr_QQ88_4296[.]exe
```

Also extract the C2 IP first seen on **2020-09-14**:
```
122.10.90.12
```

Defanged:
```
122[.]10[.]90[.]12
```

Record both defanged URL/IP in the IOC list.

_Screenshots:_ `Screenshots/Screenshots_7.png`

---

## 7) VirusTotal Enrichment — Finding Related Android Spyware

1. Open VirusTotal and search the C2 IP: `122.10.90.12`.  
2. In the search results, switch to the **Relations** tab to view associated files and samples.  
3. Locate an Android-related sample (SpyAgent family) reported on **Jun 2025** (or as listed).  
4. Open the file details and note the MD5 hash.

**Android SpyAgent MD5 (from VirusTotal):**  
`951F41930489A8BFE963FCED5D8DFD79`

_Screenshots:_ `Screenshots/Screenshots_8.png`, `Screenshots/Screenshots_9.png`

---

# 📝 Final Answers (Concise)

1. **Who shared the malware samples?**  
   **Oliver Bennett**

2. **SHA1 of `pRsm.dll`:**  
   `9d1ecbbe8637fed0d89fca1af35ea821277ad2e8`

3. **Malware framework:**  
   **MgBot**

4. **MITRE ATT&CK Technique:**  
   **T1123 – Audio Capture**

5. **CyberChef defanged URL (2020-11-02):**  
   `hxxp[://]update[.]browser[.]qq[.]com/qmbs/QQ/QQUrlMgr_QQ88_4296[.]exe`

6. **CyberChef defanged C2 IP (2020-09-14):**  
   `122[.]10[.]90[.]12`

7. **MD5 of SpyAgent Android sample (Jun 2025):**  
   `951F41930489A8BFE963FCED5D8DFD79`

---

# 🧠 Analysis & Recommendations

**Impact:** MgBot modules (like `pRsm.dll`) provide espionage capabilities (audio capture). If present in a finance environment, this indicates a high-risk data exposure and potential targeted surveillance.

**Immediate actions for SwiftSpend Finance:**
- Block the C2 IP `122.10.90.12` at network perimeter and IDS/IPS.  
- Block domain and URL patterns related to `browser.qq.com` or the exact path.  
- Search endpoint telemetry for the provided SHA1 and related filenames.  
- Quarantine affected hosts and capture volatile memory for forensic analysis.  
- Rotate credentials, especially for privileged accounts, and check for lateral movement.  
- Execute a full malware removal and system restore from clean backups.

**Long-term:**
- Implement application allowlisting and endpoint detection.  
- Invest in network monitoring for unusual audio capture or exfiltration channels.  
- Share IOCs with threat intelligence sharing groups.



---

# 🔚 Credits & Notes

Writeup by **Madhav Garg**.  
Room: **Friday Overtime — TryHackMe**.

*This writeup is for educational purposes only. Do not run malware samples on your host machine. Always use isolated environments and follow legal/ethical guidelines when handling malware.*

