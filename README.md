# 🕵️ Web Security Notes Burp Suite HTTP Interception Lab

A hands-on web security lab using Burp Suite to intercept, analyze, and modify live HTTP traffic. This documents the setup, methodology, key findings, and what each discovery means from a security perspective.

---

## 🛠 Tools Used

- **Burp Suite Community Edition**
- **Firefox** — manually configured as the proxy client
- OS: Windows

---

## 🎯 Objective

Understand how HTTP traffic flows between a browser and a server by sitting in the middle as a proxy. Observe real requests, identify sensitive data in transit, and demonstrate how request manipulation works.

---

## ⚙️ Setup Manual Proxy Configuration

No extensions used. Firefox was configured manually:

```
Settings → Network Settings → Manual Proxy Configuration
HTTP Proxy: 127.0.0.1
Port: 8080
```

Burp Suite was set to listen on `127.0.0.1:8080`. All Firefox traffic now routes through Burp before reaching the internet.

**Why this matters:** This is exactly how a Man-in-the-Middle (MitM) attack works positioning yourself between the client and server to read or modify traffic in transit.

---

## 🔍 Key Findings

### 1. Live Session Cookies Visible in Plain Text

When browsing to Google, the intercepted requests showed full session cookies in the request headers:

```
Cookie: CONSENT=...; SID=...; HSID=...; SSID=...; APISID=...
```

**What this means:**
Session cookies are how websites know you're logged in. If an attacker intercepts these on an unencrypted connection (HTTP, not HTTPS), they can copy the cookie and hijack your session entirely — no password needed. This is called **session hijacking**.

**Real-world implication:** Always use HTTPS. HTTP sites expose cookies in plain text to anyone on the same network running a proxy or packet sniffer.

---

### 2. Autocomplete Fires a Separate Request for Every Keystroke

Typing in the Google search bar triggered a new HTTP request for every single letter:

```
GET /complete/search?q=y
GET /complete/search?q=yo
GET /complete/search?q=you
GET /complete/search?q=your
```

**What this means:**
Google's autocomplete doesn't wait for you to finish typing — it sends your partial input to their servers in real time. From a privacy standpoint, Google receives every character you type before you even hit search. From a security standpoint, this is a reminder that what happens "in the browser" is rarely just local.

---

### 3. User-Agent Spoofing — Device Identity Manipulation

The original request header identified the browser as:

```
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:...) Gecko/... Firefox/...
```

This was intercepted in Burp and modified to:

```
User-Agent: Mozilla/5.0 (iPhone; CPU iPhone OS 15_0 like Mac OS X) AppleWebKit/... Mobile/... Safari/...
```

**Result:** Google served the full mobile version of the site — same Windows machine, same Firefox browser, different identity.

**What this means:**
Servers trust the User-Agent header completely. There is no verification. This technique is used in web scraping, bypassing device restrictions, and testing how web applications behave across different clients. It also demonstrates that any header a browser sends can be forged.

---

## 📚 What I Learned

- How to configure Burp Suite as a proxy without extensions
- What HTTP requests and headers actually look like under the hood
- Why session cookies are sensitive and how they can be stolen
- How real-time autocomplete exposes user input before submission
- How servers identify clients via User-Agent — and how easily it can be spoofed
- The foundational mechanics behind MitM attacks

---

## 🔗 Related Projects

- [Home Network Scan](../home-network-scan) — Nmap reconnaissance on a live network
- [Metasploitable Lab](../metasploitable-lab) — Full penetration test with exploitation and hash cracking

---

*All testing was performed on my own browser and network for educational purposes only.*
