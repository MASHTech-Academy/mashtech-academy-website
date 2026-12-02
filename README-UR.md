# MASHTech Academy Website & Certificate Portal

## Is package mein kya tayyar hai
- Existing MASHTech Academy website ka updated responsive version.
- Home Page par NAVTTC registration statement.
- Academy ki asal uploaded tasaveer, logo aur IT Lab image.
- Student certificate lookup: CNIC -> registered mobile par OTP -> certificate front image -> PDF download.
- Admin login, student record add/delete, certificate front image aur downloadable PDF upload.
- Rate limiting, password hashing, private file storage, session-based authorization.

## Zaroori setup (live OTP ke liye)
1. Node.js 20+ server par project upload karein.
2. `npm install` chalayein.
3. `.env.example` ko `.env` banayein aur strong `SESSION_SECRET`, admin password aur Twilio Verify credentials fill karein.
4. Twilio Verify service create karein aur uska Service SID, Account SID, Auth Token set karein. Pakistan mein SMS delivery/route aur sender configuration provider account par depend karegi; pehle real mobile par test karein.
5. `npm start` chalayein. HTTPS domain ke peechay deploy karein. `storage/` folder private aur persistent rehna chahiye; public web root mein na rakhein.
6. `/admin.html` par login karein, phir har student ka CNIC, Pakistani mobile number, course, certificate number, front image (JPG/PNG) aur official certificate PDF upload karein.

## Student ka flow
- Student sirf CNIC enter karta hai. CNIC record milne par OTP us record ke registered mobile par jata hai.
- Sahi OTP ke baad certificate front image show hoti hai aur original PDF download hoti hai.
- Is package mein certificate authenticity NAVTTC ke system se automatic API integration ke zariye confirm nahi hoti. Ye Academy ke Admin dwara upload kiye gaye record se match karta hai. NAVTTC ka authorized integration/API milne par alag se connect kiya ja sakta hai.

## Abhi live karne se pehle
- Hosting/domain aur SMS provider credentials dena/configure karna zaroori hai.
- Actual student records aur original certificate PDFs Admin Panel mein upload karne honge.
- Admin password badlein, HTTPS enable karein aur regular database/uploads backups rakhein.
- Demo/local test ke liye SMS credentials ke baghair OTP nahi bheja jayega; system intentionally fail-closed hai.
