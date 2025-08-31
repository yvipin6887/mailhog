# 📧 MailHog Setup

This folder runs a standalone **MailHog** instance for local email testing.  
MailHog captures emails sent from your application, so you can preview them in a web interface without sending real emails.

---

## 🛠️ 1. Create Docker Network
If you don’t already have a Docker network, create one (so your app and MailHog can communicate):

```bash
docker network create dev-network
```

---

## 🚀 2. Start MailHog
Run the following command to start MailHog in the background:

```bash
docker-compose up -d
```

---

## 🛑 3. Stop MailHog
To stop and remove the MailHog container:

```bash
docker-compose down
```

---

## 🌐 Access MailHog
- Web UI: [http://localhost:8025](http://localhost:8025)  
- SMTP server: `localhost:1025`

---

## 📜 Logs (Optional)
To view MailHog logs in real time:

```bash
docker-compose logs -f mailhog
```
