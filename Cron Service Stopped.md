# Incident: Cron Service Stopped

**What happened:**

The cron service was deliberately stopped to simulate a server issue where scheduled jobs cannot execute.

**Impact:**

Scheduled tasks would not execute while the cron daemon was inactive.

**Root cause:**

The cron service was inactive (`inactive (dead)`).

**Fix:**

1. Checked service status using `systemctl status cron`.
2. Verified automatic startup using `systemctl is-enabled cron`.
3. Stopped the service using `sudo systemctl stop cron`.
4. Confirmed the service was inactive.
5. Restarted the service using `sudo systemctl start cron`.
6. Verified successful recovery using `systemctl status cron`.
7. Inspected service logs using `journalctl -u cron`.

**Prevent:**

- Ensure cron is enabled at boot.
- Monitor cron service availability.
- Investigate unexpected service failures.
- Review cron logs regularly.
- 
