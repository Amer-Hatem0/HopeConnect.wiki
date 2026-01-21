
````md
# 🚀 Manual Deployment Guide (React + Vite via SSH)

This document describes the full manual deployment process from scratch.

---

## 1. Connect to the Server
```bash
ssh system@46.253.93.79
````

---

## 2. SSH Key Setup for GitHub (One-Time Only)

### Generate SSH Key on the Server

```bash
ssh-keygen -t ed25519 -C "system@traccaedge"
```

* Press Enter to accept default path
* Press Enter twice (no passphrase)

### Copy Public Key

```bash
cat ~/.ssh/id_ed25519.pub
```

### Add Key to GitHub

GitHub → Profile → Settings → SSH and GPG keys → New SSH key

* Title: traccaedge-server
* Paste the public key and save

### Test Connection

```bash
ssh -T git@github.com
```

Expected:

```
Hi <username>! You've successfully authenticated, but GitHub does not provide shell access.
```

---

## 3. Project Setup on Server

### Navigate to Project Directory

```bash
cd /var/www/html/gpspro_react_web/src
```

### Ensure Git Remote Uses SSH

```bash
git remote -v
```

If HTTPS, change it:

```bash
git remote set-url origin git@github.com:zonesys/gpspro_react_web-AutoMirsal.git
```

### Pull Latest Changes

```bash
git pull origin main
```

---

## 4. Install Dependencies

```bash
npm install
```

---

## 5. Build the Project

```bash
npm run build
```

This generates the `dist/` directory.

---

## 6. Deploy Build Files

### If server points directly to `dist`

No action required.

### If server points to another directory

```bash
cp -r dist/* /var/www/html/gpspro_react_web/
```

---

## 7. Restart Web Server (If Needed)

### Apache

```bash
sudo systemctl restart apache2
```

### Nginx

```bash
sudo systemctl restart nginx
```

---

## Daily Deployment Routine

Use this after any update:

```bash
ssh system@46.253.93.79
cd /var/www/html/gpspro_react_web/src
git pull origin main
npm install
npm run build
```

---

## Notes

* SSH key setup is done once only
* No GitHub username or password required
* Any code change requires a new build
* For routing issues, ensure `.htaccess` or Nginx `try_files` is configured


