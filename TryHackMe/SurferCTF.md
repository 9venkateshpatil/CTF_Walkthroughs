# Surfer

## Room Info

The target opened to a login page for a web app called **24X7 Systems+**. At first glance, there was not much to see, so I started with the usual enumeration.

---

## Initial Recon

### Nmap Scan

```bash
nmap -sV -sC -p- 10.49.131.72 -oN nmap.txt
```

The scan showed only two open ports:

- **22** — SSH
- **80** — Apache web server

One thing that immediately stood out was that `robots.txt` had a hidden entry:

```text
/backup/chat.txt
```

That looked worth checking.

---

## Directory Enumeration

Since there were only two exposed services, I ran Gobuster to see whether the web server had anything useful hiding behind normal paths.

```bash
gobuster dir -u http://10.49.131.72/ -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -x php,html,bak,txt
```

Gobuster revealed several useful paths:

- `/index.php`
- `/login.php`
- `/assets`
- `/backup`
- `/internal`
- `/verify.php`
- `/changelog.txt`
- `/Readme.txt`

`changelog.txt` did not really help, so I checked the `robots.txt` clue next.

### Reading `chat.txt`

Inside `/backup/chat.txt`, there was an internal conversation between Admin and Kate.

The important part was Kate telling the admin not to keep using the username as the password.

That was the kind of clue that usually means, “try the obvious thing first.”

So I attempted to log in as:

```text
Username: admin
Password: admin
```

and it worked.

---

## The Dashboard

After logging in, I landed on a business dashboard with charts that were not very relevant.

While scrolling further, I found something interesting:

```text
/internal/admin.php
```

I tried opening it directly, but the page responded with:

```text
This page can only be accessed locally.
```

So it was clearly restricted to localhost access.

---

## The Export to PDF Feature

Another interesting feature was the **Export to PDF** button.

When I clicked it, the response showed:

```text
Report generated for http://127.0.0.1/server-info.php
```

That told me the report generator was already making requests to localhost.

At that point, it was pretty clear that I needed to manipulate the URL and point it toward the internal admin page.

So I opened **Burp Suite** and started intercepting the request.

---

## Burp Suite Manipulation

I logged in as admin in Burp’s browser, captured the Export request, and sent it to Repeater.

Inside the request, there was a URL parameter that controlled which page would be fetched for the PDF.

My first try was to change it to the target host directly:

```text
http://10.49.131.72/internal/admin.php
```

That gave a `200 OK` response, but the page still said:

```text
This page can only be accessed locally.
```

So the application was still blocking access because the request was not truly coming from localhost.

That meant I needed to use `127.0.0.1`.

I changed the parameter to:

```text
http://127.0.0.1/internal/admin.php
```

This time it worked.

---

## Flag

The response now showed the internal admin page and the flag.

```text
flag{6255c55660e292cf0116c053c9937810}
```

---

## What Made This Room Interesting

This room was a nice chain of small clues:

- `robots.txt` pointed to a hidden backup file.
- `chat.txt` leaked a weak password habit.
- Logging in exposed an internal admin page.
- The PDF export feature revealed a localhost request.
- Burp Suite let me change the request target.
- Using `127.0.0.1` instead of the public IP finally bypassed the restriction.

It felt less like one giant exploit and more like following the breadcrumbs until the local-only page became reachable.
