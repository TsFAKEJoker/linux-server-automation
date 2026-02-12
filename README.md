# linux-server-automation
A Discord bot configured using Python3 to automate server and website management

# **Linux Server Automation – Monitoring & Backup (Python-Based)**

A practical Linux server automation project built around a **Python monitoring bot** and automated backup workflows.
This project focuses on visibility, alerting, and recovery for a self-hosted WordPress server using Python where it made sense instead of pure Bash.

This reflects how I actually built and run the system.

---

What This Project Does

🤖 Python Monitoring Bot

* Custom Python script monitors:

  * CPU usage
  * Memory usage
  * Disk usage
  * System uptime
  * Critical service status
* Uses Python libraries to gather system metrics
* Designed to be readable, extendable and easy to debug
<img width="1790" height="995" alt="image" src="https://github.com/user-attachments/assets/468a7260-7651-449a-91f9-acc3f230f61a" />


The bot acts as an early warning system instead of waiting for the server to fail silently.

---

💾 Automated WordPress Backups

* Backs up WordPress files and database
* Site files archived and compressed
* Backups are timestamped for easy identification
* Uploads backups to cloud storage using **rclone**
* Designed so restores are straightforward when things go wrong

---

🌐 WordPress Hosting Environment

* Ubuntu Server
* Apache web server
* MariaDB database
* WordPress installed and configured manually
* SSL enabled
* Basic Linux hardening applied

---

Tech Stack

* **OS:** Ubuntu Server
* **Scripting / Automation:** Python, Bash
* **Monitoring:** Custom Python bot
* **Alerts:** Discord Webhooks
* **Backups:** mysqldump, tar, rclone
* **Web Server:** Apache
* **Database:** MariaDB
* **CMS:** WordPress
* **Version Control:** Git & GitHub

---

Project Structure

```
server-automation/
│
├── monitor_bot/
│   ├── monitor.py
│   ├── config.py
│   └── requirements.txt
│
├── backups/
│   ├── wp_backup.sh
│   └── restore_notes.md
│
├── docs/
│   └── setup-notes.md
│
└── README.md

```
---

How the Python Monitoring Bot Works

* Script runs on a scheduled cron job
* Python collects system metrics using system libraries and shell calls where required
* Metrics are evaluated against defined thresholds
* When a threshold is exceeded:

  * A formatted Discord alert is sent
  * Alert includes hostname, metric, and severity

This mirrors how lightweight monitoring agents work in real environments.

---

How Backups Work

1. WordPress database is dumped using `mysqldump`
2. Site files are archived and compressed
3. Backup is named using date and time
4. Backup is uploaded to cloud storage via `rclone`
5. Optional rotation removes older backups
<img width="1101" height="789" alt="image" src="https://github.com/user-attachments/assets/e4d72dd6-ef4e-4bb9-bb33-de103ab6164c" />


---

Why This Project Exists

This project was built to:

* Practice **real Linux server administration**
* Apply Python to infrastructure automation
* Reduce manual recovery effort
* Understand monitoring and backups through hands-on failures
* Demonstrate job-ready skills for **entry-level IT / sysadmin roles**

Everything here reflects tasks I can explain, troubleshoot, and rebuild.

---

What I Learned

* Python is excellent for readable automation
* Monitoring is useless without clear alerts
* Backups only matter if restores are possible
* Logs and metrics tell stories if you listen

---

Future Improvements

* Log-based monitoring
* Email alert support
* Backup integrity checks
* Firewall and Fail2Ban automation
* Containerized deployment

---

Disclaimer

This project was built for **learning and demonstration purposes**.
Security practices are applied thoughtfully but should be reviewed before production use.
<img width="2540" height="1377" alt="image" src="https://github.com/user-attachments/assets/ab106b3d-245c-458b-af0c-0a6533efa35f" />


---

Author

**Rishabh Goswami**
Aspiring IT / Systems Administrator
Linux • Python • Automation • Cloud • Security
