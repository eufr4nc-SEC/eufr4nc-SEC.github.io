---
layout: post
title: "File Upload Vulnerability: It's Not Just An Image, It Can Be A Shell!"
---

## > whoami
**Researcher in practice:** eufr4nc-sec aka Francis
**Location:** Lagos, Nigeria
**Lab:** Intranet v1.0 - Local Test Environment Only
**Tool Used:** Burp Suite Community Edition
**Category:** Web Vulnerability Research
**Severity:** Critical

> SAME WEBSITE... DIFFERENT FILE TYPE! BIG IMPACT!

---

## 1. Introduction

This is a file upload feature. It looks like it only accepts images.

In my lab, I tested a website called **Intranet v1.0** at:
`http://intranet.local/profile`

On the page it says:
> "Select a new avatar. Our strictly coded client-side validation ensures only secure images are uploaded!"

It shows an **Update Profile** page with an **UPLOAD AVATAR** button.

It looks safe. But it is an illusion.

## 2. The Client-Side Illusion

This is the most important part of this research.

The website uses **Client-Side Validation**. That means the check is only in the browser.

The browser says: "Only .jpg allowed."

But the browser can be bypassed. The browser is not security. The browser belongs to the user, not the server.

**Key Lesson:** Client-side validation is NOT security. Always trust the server, not the browser.

In my test, the file path was:
`/home/kali/Pictures/vacation.jpg`

It looked like a normal vacation picture. But what if it was not?

## 3. Demonstration Using Burp Suite

This is how I demonstrated it as a researcher, in my own lab only.

In a lab site. I used Burp Suite to see what the browser was really sending.

### Step 1: Burp Proxy - See The Real Request

I turned on Burp Proxy. Now my traffic goes like this:

`My Browser -> Burp Suite -> Intranet v1.0 Server`

When I clicked **UPLOAD AVATAR**, Burp paused the request before it reached the server.

Burp showed me the truth:
- The file name the browser sent: `vacation.jpg`
- The file type the browser claimed: `image/jpeg`
- The real file content inside

The browser said "only images allowed" - but Burp showed me that is just a label. The server is the one who must check.

### Step 2: Burp Repeater - Test The Server

I sent that same upload request to **Burp Repeater**.

Repeater lets you send the same request again and again, and ask the server one question:

> "Server, if I change only the file name, do YOU check it, or do you just trust the browser?"

In the lab, I tested what happens if the file name is changed to an executable type like `shell.php`.

The result was clear:
The server returned `200 OK` and saved the file. It did not check on the server side.

That proves the vulnerability: **Client-side validation only. Server-side validation missing.**

I run commands on the lab  to prove it. Proving the server accepts the wrong file type is already the finding.

### Step 3: What The Uploaded File Does

The file I studied was named `shell.php`.

But this is what that type of file DOES, in action:

1. It waits for a command in the URL - like `?cmd=whoami`
2. It takes that command and passes it to the server's system
3. The server runs it like the attacker typed it in the terminal
4. It shows the result back in the browser

So if an attacker could access it, the browser would turn into a terminal.

That is the demonstration. on site. Just a file that turns a browser into a terminal.

**Result:** THIS GIVES THE ATTACKER COMMAND EXECUTION ON THE SERVER!

A small file can open a big door for an attacker.

## 4. The Risk - Why This Is Critical

This is not just an image upload problem. If this works, an attacker can:

- **Gain access to the server**



`$ hack_the_planet --mode ethical`
