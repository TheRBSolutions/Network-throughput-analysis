# Network-throughput-analysis



Perfect, RB 👏 — here’s a clean and professional **Markdown (`.md`) version** of your full benchmarking and testing plan, formatted neatly for GitHub documentation.

---

````markdown
# 🔧 Linux File Server & Windows Client Performance Benchmark Plan

**Author:** RB  
**Date:** 27 Oct 2025  
**Purpose:**  
To measure, compare, and optimize **network**, **SMB (file sharing)**, and **disk I/O** performance between a **Linux server (LibreNMS/File Server)** and a **Windows client**, both during off-peak and peak traffic hours.

---

## 🗓️ PART 1 — Baseline (Today’s Off-Peak Test) ✅ Completed

### 🖥️ Linux Server
Start iperf3 listener:
```bash
iperf3 -s
````

### 🪟 Windows Client

**Upload (Windows → Linux):**

```cmd
iperf3.exe -c 172.99.0.80
```

✅ **Result:** ~874 Mbit/sec

**Download (Linux → Windows):**

```cmd
iperf3.exe -c 172.99.0.80 -R
```

✅ **Result:** ~791 Mbit/sec

**Interpretation:**
Both speeds are near Gigabit capacity — excellent.
No packet loss or congestion detected.

---

## ⏰ PART 2 — Peak Hour Test (Next Day Plan)

Run during office hours (e.g., **10 AM or 2 PM**) to measure live traffic impact.

### 🖥️ Linux Server

Restart listener:

```bash
sudo pkill iperf3
iperf3 -s
```

Or run in background:

```bash
nohup iperf3 -s > /var/log/iperf3_server.log 2>&1 &
```

### 🪟 Windows Client

Save results:

```cmd
iperf3.exe -c 172.99.0.80 > upload_peak.txt
iperf3.exe -c 172.99.0.80 -R > download_peak.txt
```

Compare these with today’s baseline.

---

## 💾 PART 3 — Disk I/O Speed Tests

### 🖥️ Linux Server

Install tools:

```bash
sudo apt install hdparm sysbench fio -y
```

**1️⃣ Disk Read Speed:**

```bash
sudo hdparm -Tt /dev/sda
```

(Replace `/dev/sda` with actual disk)

**2️⃣ Mixed Read/Write Test:**

```bash
sudo fio --name=io-test --rw=readwrite --bs=1M --size=1G --numjobs=2 --runtime=60 --group_reporting
```

Save results:

```bash
sudo fio --name=io-test --rw=readwrite --bs=1M --size=1G --numjobs=2 --runtime=60 --group_reporting > /root/io_results.txt
```

---

### 🪟 Windows Client

**Tool:** [CrystalDiskMark](https://crystalmark.info/en/software/crystaldiskmark/)

Run tests on:

* Local drive (C: or D:)
* Mapped network drive (`Z:`)

Record results (MB/s) for both.

---

## 📂 PART 4 — SMB File Sharing Test

### 🪟 Windows Client

1. **Map Network Share**

   ```
   \\172.99.0.80\share
   ```

   Assign drive letter → e.g., `Z:`

2. **Copy Large File (1–2 GB)**

   * From Windows → `Z:` (Upload)
   * From `Z:` → Windows (Download)
   * Note Explorer transfer speed (MB/s)

**Optional (Timed Copy via PowerShell):**

```powershell
Measure-Command { Copy-Item "C:\testfile.iso" "Z:\testfile.iso" }
```

---

### 🖥️ Linux Server

Monitor server resource usage:

```bash
sudo iotop -oPa
```

or

```bash
sudo dstat -cdnm
```

---

## 🧮 PART 5 — Comparison Table

| Layer                  | Tool                  | Today (Off-Peak) | Peak Test | Notes               |
| ---------------------- | --------------------- | ---------------- | --------- | ------------------- |
| **Network Upload**     | iperf3 -c             | 874 Mbit/s       | TBD       | Excellent           |
| **Network Download**   | iperf3 -c -R          | 791 Mbit/s       | TBD       | Excellent           |
| **Disk I/O (Linux)**   | hdparm / fio          | TBD              | TBD       | Check tomorrow      |
| **Disk I/O (Windows)** | CrystalDiskMark       | TBD              | TBD       | —                   |
| **SMB File Copy**      | Explorer / PowerShell | TBD              | TBD       | Real transfer speed |

---

## 🧰 PART 6 — Monitoring Tools (Linux)

Install optional packages:

```bash
sudo apt install iotop dstat nmon netdata -y
```

| Tool                   | Purpose                     |
| ---------------------- | --------------------------- |
| **iotop**              | Live disk I/O per process   |
| **dstat**              | CPU, disk, net overview     |
| **nmon** / **netdata** | Full performance dashboards |

---

## 🗂️ PART 7 — Automated Logging (Windows)

To keep a daily history:

```cmd
echo "=== Upload Test %date% %time% ===" >> network_test_log.txt
iperf3.exe -c 172.99.0.80 >> network_test_log.txt

echo "=== Download Test %date% %time% ===" >> network_test_log.txt
iperf3.exe -c 172.99.0.80 -R >> network_test_log.txt
```

---

## 🧠 Analysis Reference

| If This Happens            | Likely Cause               | Next Step                   |
| -------------------------- | -------------------------- | --------------------------- |
| iperf3 < 500 Mbit/s        | Network congestion         | Check switch/cable          |
| Disk I/O < 200 MB/s        | Slow HDD or I/O bottleneck | Upgrade or optimize         |
| SMB < 70 MB/s but iperf OK | Samba tuning needed        | Adjust `smb.conf`           |
| High CPU on `smbd`         | Encryption overhead        | Optimize or disable signing |

---

## ✅ Summary

* **Today’s baseline:**

  * Upload: 874 Mbit/s
  * Download: 791 Mbit/s
* **Next step:** Run same tests in **peak hours**
* **Then:** Perform disk + SMB copy speed tests
* **Goal:** Identify if any slowness is due to **network**, **disk**, or **SMB protocol**

---

### 🧾 Optional Scripts

Would you like to generate ready-to-run scripts?

* `server_diagnostics.sh` → Linux side (iperf3 + disk + monitor)
* `client_tests.bat` → Windows side (iperf3 + auto logging)

If yes, you can add them in this repository under `/scripts/`.

---

**End of Report**
📘 *Created by RB — IT Admin*

```

---

Would you like me to now generate both helper scripts (`server_diagnostics.sh` and `client_tests.bat`) and include them as separate files for your GitHub repo?  
They’ll automate the same steps above with timestamped logs.
```
