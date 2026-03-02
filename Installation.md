# Installation Guide

## 1) Requirements

- Java JDK installed
- Maven (if building from source)
- yt-dlp installed

---

## 2) Install yt-dlp

Download yt-dlp from:
https://github.com/yt-dlp/yt-dlp

Place `yt-dlp.exe` in:

C:\Program Files\yt-dlp\

or configure its path in:
Edit → Preferences

![Animation](https://github.com/user-attachments/assets/321a1b04-59b5-4e76-9f61-841f0f461b78)

---

## 3) Run the application

If using Maven:

mvn clean install
mvn exec:java

Or run the generated JAR file.

---

## 4) First Launch

When starting the app:
- Login using valid credentials
- If a token exists, auto-login will occur