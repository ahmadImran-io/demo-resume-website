# Assignment 02: Deployment Guide

Do these steps yourself, with your own accounts. Screenshots must come from your own work.

## 0. Personalize the resume
Open `index.html` and replace every `YOUR-STUDENT-ID`, `YOUR-USERNAME`, `YOUR-PROFILE` and `your.email@example.com`. Open `index.html` in your browser and check it looks right.

## Part B: Push to GitHub
1. On github.com click **New repository**, name it `resume-website`, keep it **Public**, create it.
2. In the folder containing the three files:
```bash
git init
git add index.html style.css script.js
git commit -m "Add resume website"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/resume-website.git
git push -u origin main
```
(If asked for a password, use a Personal Access Token.)

## Part D: GitHub Pages
1. Repo, **Settings**, **Pages**.
2. Source: **Deploy from a branch**, Branch: `main`, folder `/ (root)`, **Save**.
3. Wait 1 to 2 minutes. Link will be `https://YOUR-USERNAME.github.io/resume-website/`
4. Open it and take 3+ screenshots (top, middle, bottom) with the full address bar visible.

## Part C: EC2 with Apache (15 marks, do this carefully)
1. AWS Console, **EC2**, **Launch instance**.
   - Name: `resume-server`
   - AMI: **Amazon Linux 2023** (commands below use `dnf`; for Ubuntu see the note)
   - Type: `t2.micro` / `t3.micro` (free tier)
   - Key pair: create new, download the `.pem` file
   - Network settings: allow **SSH (22)** and **HTTP (80)** from anywhere (0.0.0.0/0)
2. Wait until state is **Running**, copy the **Public IPv4 address**.
3. Connect: EC2 console, **Connect**, **EC2 Instance Connect**, **Connect** (or SSH: `ssh -i key.pem ec2-user@PUBLIC-IP`).
4. Install and start Apache:
```bash
sudo dnf update -y
sudo dnf install -y httpd git
sudo systemctl start httpd
sudo systemctl enable httpd
sudo systemctl status httpd
```
5. Deploy your code:
```bash
cd /tmp
git clone https://github.com/YOUR-USERNAME/resume-website.git
sudo rm -rf /var/www/html/*
sudo cp -r /tmp/resume-website/* /var/www/html/
sudo chmod -R 755 /var/www/html
sudo systemctl restart httpd
```
6. Open `http://PUBLIC-IP` in your browser (use **http**, not https). Take 3+ screenshots (top, middle, bottom) with the full address bar visible.

**Ubuntu note:** use `sudo apt update && sudo apt install -y apache2 git`, user is `ubuntu`, service is `apache2`.

**Troubleshooting:** page not loading means check the security group has port 80 open and the URL starts with `http://`. Default Apache page showing means the files are not in `/var/www/html/` (check with `ls /var/www/html`).

**Important:** the IP changes if you stop/start the instance. Keep it running until the assignment is graded.

## PDF checklist (single PDF)
- [ ] Name and Student ID on page 1
- [ ] Heading "GitHub Repository" with clickable link
- [ ] Heading "GitHub Pages" with clickable link
- [ ] Heading "EC2 Public IP" with clickable link (`http://PUBLIC-IP`)
- [ ] 3+ GitHub Pages screenshots, address bar visible
- [ ] 3+ EC2 screenshots, address bar visible
- [ ] Your name and Student ID visible in the resume screenshots
- [ ] Test every link before exporting (Word/Google Docs to PDF keeps links clickable)
