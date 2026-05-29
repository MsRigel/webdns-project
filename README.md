# Web Server & DNS Server Project

## Overview
This project sets up a fully functional webserver and dns server on RHEL using APACHE

##Tech Stack

- OS: RHEL (Redhat Enterprise Linux)
- WEb Server: Apache (httpd)
- DNS Server: dnsmasq
- Firewall: firewalld

##Project Structure
- configs/ -> All Configuration files
- website/ -> Website Template files

##Setup Steps

### DNS server

1) Install dnsmasq
    dnf install dnsmasq -y

2) Configure /etc/dnsmasq.conf
    domain=mysite.local
    address=/www.mysite.local/192.168.0.101
    interface=lo
    listen-address=127.0.0.1,192.168.0.101
    bindinterfaces
    server=192.168.0.1

3) Configure NetworkManager to not to overwrite resolv.conf
   /etc/NetworkManager/NetworkManager.conf  -> dns=none

### Web server (Apaache)
1) Install Apache
   dnf install httpd -y

2) Configure Virtual host
   /etc/httpd/conf.d/mysite.conf

3) Copy the website files to /var/www/html/
   cp -r /path/to/template/ /var/www/html/
   
4) Set correct permissions
   chown -R apache:apache /var/www/html/
   chown -R 755 /var/www/html/
   chown -R -t httpd_sys_content_t /var/www/html/

## Firewall Setup (firewalld)

### Open Required Ports
1) Allow HTTP (port 80)
   firewall-cmd --permanent --add-service=http

2) Allow HTTPS (port 443)
   firewall-cmd --permanent --add-service=https

3) Allow DNS (port 53)
   firewall-cmd --permanent --add-service=dns

4) Reload firewall to apply changes
   firewall-cmd --reload

5) Verify firewall rules
   firewall-cmd --list-all

### Expected Output
services: cockpit dhcpv6-client dns http https ssh

## Troubleshooting

### DNS not resolving
- Check dnsmasq is running: systemctl status dnsmasq
- Check resolv.conf: cat /etc/resolv.conf
- Test DNS directly: dig www.mysite.local @127.0.0.1

### Website not loading
- Check Apache is running: systemctl status httpd
- Check SELinux: chcon -R -t httpd_sys_content_t /var/www/html/
- Test with curl: curl http://192.168.0.101

### DNS overwritten by NetworkManager
- Set dns=none in /etc/NetworkManager/NetworkManager.conf
- Lock resolv.conf: chattr +i /etc/resolv.conf
