# Server from scratch

Take a blank Ubuntu machine to a running, firewalled web server with a
non-root user. Tested on Ubuntu 24.04 in a Multipass VM.

![My page, served from the new server](docs/Screenshot%202026-11-29%20130040.png)

## What you will end up with
- An nginx web server serving a custom page
- A limited user (`webadmin`) that owns the website files and cannot use sudo
- A firewall that allows only SSH (22) and web (80) traffic

## Before you start
- A fresh Ubuntu machine and a login with sudo rights
- About 15 minutes

## 1. Update the system
```bash
sudo apt update
sudo apt upgrade -y
```
Why: installs security fixes before anything is exposed.

## 2. Create the limited user
```bash
sudo adduser abdullah
```
Don't add it to the `sudo` group. Check it:
```bash
id abdullah
```
Expected: no `sudo` in the groups list.

## 3. Install and start nginx
```bash
sudo apt install -y nginx
sudo systemctl enable --now nginx
systemctl status nginx
```
Expected: `active (running)`.

## 4. Publish your own page
```bash
sudo chown -R abdullah:abdullah /var/www/html
sudo -u abdullah tee /var/www/html/index.html < index.html
curl localhost
```
Why: the limited user owns the web folder, so it can update the site
without sudo. Expected: your HTML.

## 5. Turn on the firewall
Allow SSH **before** enabling, or you can lock yourself out.
```bash
sudo ufw allow 22
sudo ufw allow 80
sudo ufw enable
sudo ufw status
```
Expected output:

Status: active

To                         Action      From
--                         ------      ----
22                         ALLOW       Anywhere                  
80                         ALLOW       Anywhere                  
22 (v6)                    ALLOW       Anywhere (v6)             
80 (v6)                    ALLOW       Anywhere (v6)    
