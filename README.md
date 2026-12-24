# aws-ec2-nginx-website-deployment
# AWS EC2 Static Website Deployment with Nginx and HTTPS

## Project Overview

This project demonstrates how I deployed a static website on an AWS EC2 Ubuntu instance using Nginx. I also configured a DuckDNS subdomain and enabled secure HTTPS access using Certbot and Let's Encrypt.

## Technologies Used

- Amazon EC2
- Ubuntu Linux
- Nginx
- SSH
- AWS Security Groups
- DuckDNS
- DNS
- Certbot
- Let's Encrypt
- HTTP and HTTPS

## Architecture

```text
Website Visitor
      |
      v
DuckDNS Domain
      |
      v
EC2 Public IP
      |
      v
AWS Security Group
      |
      v
Nginx Web Server
      |
      v
Static Website
```

## Implementation Steps

1. Launched an Ubuntu EC2 instance on AWS.
2. Configured inbound security group rules for SSH, HTTP and HTTPS.
3. Connected to the EC2 instance remotely using SSH.
4. Installed and configured Nginx.
5. Created a static HTML website.
6. Tested the website through a web browser.
7. Created a DuckDNS subdomain and pointed it to the EC2 public IP address.
8. Verified DNS resolution using `nslookup`.
9. Installed Certbot and its Nginx plugin.
10. Obtained and installed an SSL/TLS certificate from Let's Encrypt.
11. Tested the website using HTTPS.
12. Verified automatic certificate renewal using a Certbot dry run.

## What I Learned

- Launching and configuring EC2 instances.
- Connecting to Linux servers using SSH.
- Installing and managing Nginx.
- Configuring AWS Security Groups.
- Understanding DNS resolution.
- Configuring HTTPS using SSL/TLS certificates.
- Troubleshooting basic website deployment issues.

## Security Considerations

- Restricted SSH access to my own IP address.
- Allowed only the necessary inbound traffic.
- Avoided uploading private SSH keys or AWS credentials to GitHub.

## Project Status

Completed — static website successfully deployed and tested using HTTPS.
