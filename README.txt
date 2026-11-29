PLAYERFOLIO v2  (koi npm package nahi chahiye)

Files:
  server.js         -> website ka dimaag (login, admin, upload)
  views.js          -> saare pages ka design/HTML
  public/style.css  -> Black + Orange + Grey design
  package.json      -> sirf start command

PC par chalana (test ke liye):
  1. Is folder mein cmd kholo
  2. Likho:  npm start
  3. Browser:  http://localhost:3000
  Login: admin / ChangeMe123!   (turant badalna)

Render par (live):
  Environment variables:
    ADMIN_USER   = admin
    ADMIN_PASS   = apna strong password
    DATA_DIR     = /data        (agar Persistent Disk lagayi hai)
  Build Command: npm install      Start Command: npm start

Purane version se upgrade karne par:
  - Players ka data (naam, photo, stats) bacha rehta hai.
  - Admin ka password ADMIN_PASS se dobara set hota hai.
  - Players ke purane password kaam nahi karenge. Admin panel se har player ka
    "New password" daalke "Set" dabao.

--- Naya (v2.1) ---
* Video: player ya admin YouTube link aur/ya video file (MP4/WebM/MOV, max 30 MB) daal sakta hai.
* Admin panel: search, Active/Deactivated filter, har player ka card, profile complete %, Password/Delete.
* Upgrade: purani files par overwrite karo (server.js, views.js, package.json, README.txt, public). Database wahi rahega.

--- Admin password kho gaya? ---
Render: Environment mein ADMIN_PASS = naya password (8+ akshar) aur RESET_ADMIN = 1 daalo, Save karo, site dobara chalne do.
Login ho jaye to RESET_ADMIN hata do (warna har restart par password wahi set hoga).
PC par:  set ADMIN_PASS=NayaPassword123   phir   set RESET_ADMIN=1   phir   npm start


=== v2.2 NAYA: Logo, Password bhool gaye, Help chat ===
1) LOGO: public/logo.png (bada, home page + login ke baad animation) aur public/favicon.png (browser icon).
   Logo badalna ho to isi naam se PNG (transparent background) replace karo.
2) LOGIN ANIMATION: login karte hi bada logo 3D mein ghoomke upar header mein baith jata hai.
3) PASSWORD BHOOL GAYE: login page par "Password bhool gaye?" -> player username likhta hai ->
   Admin Panel ke upar "Password reset requests" mein dikhta hai -> admin naya password deta hai
   aur player ko WhatsApp/call par bata deta hai. Player login ke baad Dashboard > "Password badlo" se khud badal sakta hai.
   (Email OTP baad mein: Resend/Brevo account + RESEND_API_KEY chahiye.)
4) HELP CHAT: Header mein "Help". Koi bhi sandesh likhta hai, use ek private chat link milta hai.
   Admin Panel mein "Help chat" mein sandesh dikhta hai, admin wahin jawab type karta hai
   (zarurat ho to id/password bhi). Aapka phone number kisi ko nahi dikhta.
