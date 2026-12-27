# Nginx 403 Forbidden Error

### 1. What happened:
While testing the Nginx web server using `curl -I localhost`, the server returned an HTTP `403 Forbidden` response instead of `200 OK`.

```bash
curl -I localhost
```

### 2. Impact:
- Website visitors were unable to access the website.
- Potential loss of customers and revenue.
- Poor user experience and reduced customer trust.
- Business services hosted on the server could become inaccessible.

### 3. Root Cause:
Nginx did not have sufficient read permissions to access `/var/www/html/index.html`.

The file was owned by `root:root` with restrictive permissions, preventing the Nginx worker process from reading it.

The Nginx error log confirmed the issue:

```text
open() "/var/www/html/index.html" failed (13: Permission denied)
```

### 4. Fix:
Initially, attempting to change permissions without administrative privileges resulted in an `Operation not permitted` error.

Resolved the issue by running:

```bash
sudo chmod 644 /var/www/html/index.html
```

This granted read permissions to the owner, group, and others while allowing only the owner to modify the file.

**Verification:**

```bash
curl -I localhost
```

The server returned:

```text
HTTP/1.1 200 OK
```

### 5. Prevention:
- Apply appropriate ownership and permissions when creating or deploying website files.
- Ensure the Nginx worker process has read access to website files and execute (traverse) access to parent directories.
- Avoid overly restrictive permissions and never use `chmod 777` as a quick fix.
- Verify permissions and ownership after deployments or file updates.
- Monitor Nginx error logs regularly to identify permission-related issues early.
