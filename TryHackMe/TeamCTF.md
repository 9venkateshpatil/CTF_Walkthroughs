# Team

**Beginner Friendly Boot2Root Machine**

## Goal

Find:

- `user.txt`
- `root.txt`

---

## My Attempt

First, I added the target IP to the `/etc/hosts` file with the hostname:

```text
lol.lol
```

### Checking HTTP Response Headers

I wanted to get a quick idea of what was running on the web server, so I checked the HTTP response headers.

```bash
curl -I http://lol.lol
```

Output:

```http
HTTP/1.1 200 OK
Date: Fri, 19 Jun 2026 13:57:36 GMT
Server: Apache/2.4.41 (Ubuntu)
Last-Modified: Sat, 16 Jan 2021 14:11:21 GMT
ETag: "2c66-5b90510390674"
Accept-Ranges: bytes
Content-Length: 11366
Vary: Accept-Encoding
Content-Type: text/html
```

From this, it looked like an Apache server running on Ubuntu.

I checked the page source and also spent some time looking through the browser developer tools, but unfortunately there was nothing interesting on the main website.

---

## Nmap Enumeration

Next, I moved on to a full Nmap scan to see what services were exposed.

```bash
nmap -sV -sC -O -p- 10.49.143.37 -oN nmap.txt
```

Output:

```text
PORT   STATE SERVICE VERSION
21/tcp open  ftp     vsftpd 3.0.5
22/tcp open  ssh     OpenSSH 8.2p1 Ubuntu 4ubuntu0.13
80/tcp open  http    Apache httpd 2.4.41 ((Ubuntu))
```

A few things immediately stood out:

- FTP was running on port 21.
- SSH was available on port 22.
- Apache was running on port 80.

The website itself appeared to be the default Apache page:

```text
Apache2 Ubuntu Default Page: It works!
```

The OS detection wasn't completely reliable because Nmap couldn't find both open and closed ports, but it was pretty clear that this was a Linux machine.

---

## FTP Investigation

Since FTP was open, I thought it might be the easiest way in.

I tried a couple of things:

- Anonymous FTP login
- Password guessing
- Basic brute-force attempts

Unfortunately, none of them worked.

At this point I felt a little stuck because FTP looked promising, but I couldn't get any access through it.

---

## Current Status

This was as far as I managed to get on my own before getting stuck.

### Things I Confirmed

- Apache is running on Ubuntu.
- FTP is exposed.
- SSH is exposed.
- No useful information was found in the page source.
- Anonymous FTP login does not work.
- My initial FTP password guessing attempts were unsuccessful.

The next step will probably involve deeper web enumeration or finding another way to obtain credentials before attempting SSH or FTP access.
