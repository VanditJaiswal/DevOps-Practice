## Troubleshooting: Nginx 403 Forbidden Error

### 1. Issue
While testing my Nginx web server using `curl -I localhost`, I received an HTTP 403 Forbidden response.

```bash
curl -I localhost
```

**Output:**
```text
HTTP/1.1 403 Forbidden
Server: nginx/1.24.0 (Ubuntu)
```

### 2. Business Impact
- Website visitors cannot access the website.
- Potential loss of customers and revenue.
- Poor user experience and reduced customer trust.
- Disruption to business operations if critical resources become inaccessible.

### 3. Investigation

**Step 1: Checked Nginx error logs**

```bash
sudo tail -3 /var/log/nginx/error.log
```

Found the following error:

```text
open() "/var/www/html/index.html" failed (13: Permission denied)
```

This indicated that Nginx did not have sufficient permissions to access the website's index file.

**Step 2: Checked file ownership and permissions**

```bash
ls -l /var/www/html/index.html
```

The file was owned by `root:root`.

### 4. Root Cause

The Nginx worker process did not have sufficient read permissions to access `/var/www/html/index.html`, resulting in an HTTP 403 Forbidden error.

### 5. Resolution

Initially, I attempted to change the file permissions without administrative privileges:

```bash
chmod 644 /var/www/html/index.html
```

This resulted in an `Operation not permitted` error because the file was owned by root.

I resolved the issue by executing the command with sudo:

```bash
sudo chmod 644 /var/www/html/index.html
```

**Permission breakdown:**
- Owner: Read and Write (6)
- Group: Read (4)
- Others: Read (4)

This allowed the Nginx worker process to read the HTML file.

### 6. Verification

Retested the web server:

```bash
curl -I localhost
```

**Successful response:**

```text
HTTP/1.1 200 OK
Server: nginx/1.24.0 (Ubuntu)
```

### 7. Key Learnings

- `curl -I` – Check HTTP response headers and status codes.
- `tail` – Inspect recent Nginx error logs.
- `ls -l` – Check file ownership and permissions.
- `chmod` – Modify file permissions.
- `sudo` – Execute commands with administrative privileges.

**Outcome:** Successfully diagnosed and resolved an Nginx 403 Forbidden error caused by incorrect file permissions and verified the fix with an HTTP 200 OK response.
