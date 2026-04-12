# AWS EC2 Full-Stack Deployment Documentation

## Tech Stack
- Node.js (API)
- Next.js 16 (Main Website)
- React 18 (Dashboard)
- Nginx
- PM2
- GitHub Actions

---

## Part 1: Server Provisioning & Configuration

### 1. Create an Instance Key Pair (Login)
- Go to AWS EC2 → Launch Instance
- Choose Ubuntu (22.04/24.04 LTS)
- Create key pair and download `.pem`

### 2. Allocate Elastic IP
- Allocate Elastic IP
- Associate with instance

### 3. Security Group Rules
- SSH (22)
- HTTP (80)
- HTTPS (443)
- Optional: 3000, 3001, 5000

### 4. Install Dependencies
```bash
sudo apt update && sudo apt upgrade -y

# Node (fnm)
curl -fsSL https://fnm.vercel.app/install | bash
source ~/.bashrc
fnm install 24
fnm default 24

# PM2
npm install -g pm2

# Nginx
sudo apt install nginx -y
```

---

## Part 2: CI/CD & SSH Setup

### 5. Generate SSH Key
```bash
ssh-keygen -t rsa -b 4096 -C "your_email@gmail.com"
```

### 6. Add Public Key to Server
```bash
echo "YOUR_PUBLIC_KEY" >> ~/.ssh/authorized_keys
```

### 7. Add Private Key to GitHub Secrets
- EC2_SSH_PRIVATE_KEY
- EC2_HOST
- EC2_USER

### 8. Set Permissions
```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

### 9. GitHub Actions Workflow
- Node API:
```bash
pm2 start dist/server.js --name "api"
```

- Next.js:
```bash
PORT=3000 pm2 start npm --name "frontend" -- start
```

- React:
```bash
pm2 start serve --name "dashboard" -- -s dist -l 3001
```

```bash
pm2 save
```

---

## Part 3: Domains & SSL

### 10. DNS Records
- app.domain.com
- dashboard.domain.com
- api.domain.com

### 11. Nginx Config
```nginx
server {
    listen 80;
    server_name app.domain.com;
    location / {
        proxy_pass http://localhost:3000;
    }
}

server {
    listen 80;
    server_name dashboard.domain.com;
    location / {
        proxy_pass http://localhost:3001;
    }
}

server {
    listen 80;
    server_name api.domain.com;
    location / {
        proxy_pass http://localhost:5000;
    }
}
```

```bash
sudo nginx -t
sudo systemctl restart nginx
```

---

## 12. Install SSL
```bash
sudo apt install certbot python3-certbot-nginx -y
```

### 13. Enable HTTPS
```bash
sudo certbot --nginx -d app.domain.com -d dashboard.domain.com -d api.domain.com
```

---

## 14. Fix Large File Uploads (413 Request Entity Too Large)

In a production environment (AWS EC2 + Nginx + Node.js), strict default security limits prevent massive file uploads to protect against DDoS attacks. You need to increase the size limit in both your Nginx configuration and your Express application to allow larger uploads (e.g., 100MB).

**Step 1: Tell Nginx to allow larger files (The Gatekeeper)** By default, Nginx rejects any upload larger than 1MB. Open your Nginx configuration file:

```bash
sudo nano /etc/nginx/sites-available/default
```
Step 2: Find the server block that handles your API (api.devshimul.com) and add the client_max_body_size directive:

```bash
server {
    listen 80; # (or 443 if you have SSL set up)
    server_name api.devshimul.com;

    # ADD THIS LINE: Allow uploads up to 100 Megabytes
    client_max_body_size 100M;

    location / {
        proxy_pass http://localhost:5000;
        # ... your other proxy settings ...
    }
}
```

Test and restart Nginx to apply the changes:
```bash
sudo nginx -t
sudo systemctl restart nginx
```
---
## ✅ Done
Your full-stack deployment is now production-ready with CI/CD, Nginx routing, and SSL.
