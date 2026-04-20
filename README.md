# SSH Failed Login Monitor

This project is a Python-based security automation script that analyzes Linux authentication logs and detects repeated failed SSH login attempts. It is designed to help identify suspicious activity by counting failed logins by IP address and flagging addresses that cross a defined threshold.

## Features
- Parses Linux auth logs
- Detects failed SSH login attempts
- Counts attempts by IP address
- Flags suspicious IPs based on a threshold
- Exports results to CSV

## Usage
```bash
python ssh_failed_login_monitor.py --log /var/log/auth.log --threshold 5
