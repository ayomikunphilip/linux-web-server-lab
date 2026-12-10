# 🚀 Self-Hosted Portfolio on AWS EC2 with Nginx

> My portfolio website, deployed by hand on an Ubuntu server: provisioned, secured, served, deliberately broken and fixed again.

![AWS](https://img.shields.io/badge/AWS-EC2-FF9900?logo=amazonwebservices&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-Linux-E95420?logo=ubuntu&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-1.28-009639?logo=nginx&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-CSS3-E34F26?logo=html5&logoColor=white)

![Portfolio running on an EC2 public IP](evidence/live-site.png)

## 🎯 Why I built this

Managed hosting can put a static site online in a few clicks, but it hides how the web actually works. I wanted to understand every layer between a visitor's browser and a file on a Linux disk, so I built that path myself.

## 🏗️ Architecture

```mermaid
flowchart LR
    visitor(["🌍 Visitor's browser"])
    dev(["💻 My laptop<br/>WSL + VS Code"])

    subgraph aws["☁️ AWS"]
        sg{{"🛡️ Security Group<br/>inbound 22 and 80"}}
        subgraph ec2["🐧 Ubuntu EC2 instance"]
            sshd["🔑 SSH server"]
            staging[/"📥 Upload directory<br/>in /home/ubuntu"/]
            nginx["⚙️ Nginx<br/>listening on :80"]
            root[("📁 /var/www/html<br/>root:root · 755 / 644")]
            logs[("📜 Access and error logs<br/>/var/log/nginx")]
        end
    end

    visitor -- "HTTP :80" --> sg
    dev -- "SSH / SCP :22" --> sg
    sg --> nginx
    sg --> sshd
    sshd --> staging
    staging -- "sudo cp" --> root
    nginx -- "reads" --> root
    nginx -- "writes" --> logs
```

**Two separate paths:** visitors only reach Nginx over HTTP, while I manage the server over key-based SSH. Files land in an upload directory first and are then promoted to the web root.

## 🧰 Tech stack

| Layer | Technology |
| --- | --- |
| ☁️ Compute | AWS EC2 |
| 🐧 Operating system | Ubuntu Linux |
| ⚙️ Web server | Nginx 1.28 |
| 🔐 Access and transfer | SSH, SCP |
| 🎨 Frontend | Static HTML and CSS |

## ✨ What's in place

- ✅ Nginx enabled to start automatically at boot
- ✅ Web files owned by `root`, so the web server can read but not modify them
- ✅ Directories set to `755` and files to `644`
- ✅ Configuration validated with `nginx -t`
- ✅ Failure scenarios reproduced, diagnosed and fixed

<details>
<summary>📸 <b>See the evidence</b></summary>

### Active Nginx configuration
![Nginx default server block](evidence/nginx-config.png)

### Config test, listening port and service state
![Nginx verification commands](evidence/nginx-verification.png)

### Ownership and permissions
![Permissions on the web root](evidence/permissions.png)

</details>

## 🔥 Breaking it on purpose

| Experiment | Result | What was going on | Fix |
| --- | --- | --- | --- |
| `chmod 000 index.html` | `403 Forbidden` | Nginx had no read access (`13: Permission denied` in the error log) | `chmod 644` |
| Renamed `index.html`, requested `/` | `200 OK` 🤔 | Nginx fell back to its default welcome page | Restored the file |
| Renamed `index.html`, requested `/index.html` | `404 Not Found` | The requested file did not exist | Restored the file |

![403 Forbidden response](evidence/403-forbidden.png)

## 🌱 What I learned

- **A `200 OK` can lie.** The status was healthy while the wrong page was being served. Now I check the content, not only the code.
- **`sudo cp -a` preserves ownership.** My web root ended up owned by `ubuntu`, even though I copied with `sudo`. Inspecting before changing caught it.
- **Directory and file permissions differ.** Execute on a directory means "may enter"; a static file only needs to be read.
- **Public servers get noticed fast.** My access log showed automated crawlers probing paths like `/login` within hours.
- **Logs answer "why".** Access logs show requests, error logs show failures, and `journalctl` shows service events.

## 🔁 Reproduce it yourself

### Prerequisites

- An AWS account (check current EC2 pricing and free tier terms)
- An Ubuntu EC2 instance and its `.pem` key
- A security group allowing **SSH (22) from your IP only** and **HTTP (80) from anywhere**
- A terminal with `ssh`, `scp` and `git`

In the commands below, replace `KEY.pem` and `SERVER_IP` with your own values.

### 1️⃣ Get the code

On your computer:

```bash
git clone <this-repository-url> portfolio-project
cd portfolio-project
chmod 400 /path/to/KEY.pem
```

Edit `index.html` with your own name, title and contact details.

### 2️⃣ Prepare the server

```bash
ssh -i /path/to/KEY.pem ubuntu@SERVER_IP

# now on the server
sudo apt update && sudo apt upgrade -y
sudo apt install -y nginx
sudo systemctl enable --now nginx
curl -I http://localhost          # expect 200 OK
mkdir -p ~/portfolio-upload
exit
```

### 3️⃣ Upload your site

From the project folder on your computer:

```bash
scp -i /path/to/KEY.pem index.html ubuntu@SERVER_IP:~/portfolio-upload/
```

### 4️⃣ Deploy and secure

```bash
ssh -i /path/to/KEY.pem ubuntu@SERVER_IP

# now on the server
sudo cp ~/portfolio-upload/index.html /var/www/html/
sudo chown -R root:root /var/www/html
sudo find /var/www/html -type d -exec chmod 755 {} \;
sudo find /var/www/html -type f -exec chmod 644 {} \;
```

### 5️⃣ Verify

```bash
sudo nginx -t
systemctl is-active nginx
sudo ss -tlnp | grep nginx
```

Then open `http://SERVER_IP` in your browser. 🎉

### 🩺 Troubleshooting

| Symptom | Check |
| --- | --- |
| Browser times out | Security group allows port 80, and the URL starts with `http://` |
| `403 Forbidden` | `ls -l /var/www/html` for permissions |
| Welcome page instead of your site | `index.html` sits directly in `/var/www/html` |
| Anything else | `sudo tail -n 30 /var/log/nginx/error.log` |

> 💸 **Clean up:** terminate the instance when you're done to avoid charges.

## 🗺️ Next steps

- [ ] Add a domain name and HTTPS
- [ ] Attach an Elastic IP for a stable address
- [ ] Provision the infrastructure with Terraform
- [ ] Automate deployment with GitHub Actions

## 👋 Let's connect

**Ajayi Ayomikun** · DevOps and Cloud Engineer<br>
🔗 [LinkedIn](https://www.linkedin.com/in/ayomikunphilip)

⭐ If this helped you, consider starring the repository.