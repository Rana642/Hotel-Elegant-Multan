# Work log — Hotel Elegant Executive Suites Multan

Har kaam ke baad entry: date, kya kiya, pending, client ke liye matlab. KB copy: marketing_doc `work-log`.

## 2026-12-21 — Booking completions check (GA4, last 30 days)

**Sawal:** GA4 mein ~1,020 `booking_start` lekin "0 completed bookings". Tracking kharab hai ya guest chhor rahe hain?

**Jawab: tracking kaam kar rahi hai.** Elegant par booking complete hone ka event `booking_created` hai (thank-you page), `purchase` nahi. Is liye `purchase` dekhne par 0 aata hai.

Funnel (30 din, users):
- Meta ads → /lp/book: ~4,340 users (4,881 sessions, ~10 sec engagement avg)
- `booking_start` (LP "Check Availability" tap): 546 users / 1,021 taps
- /reservations: 562 users
- `book_now_click` on a room (form khulta hai): 90 users
- `form_start` (form mein type kiya): 6 users
- `booking_created` / thank-you: 5 users, 6 bookings (3, 4, 15 x2, 16, 17 Dec)
- `booking_submitted` (admin ne stay COMPLETED mark ki, server-side): 2

Silver Sand same period: ~12,800 users → 14 `purchase`. Elegant ~4,550 users → 6 bookings. Conversion rate taqreeban barabar (~0.1%).

**Asal leak:** /reservations par 562 mein se sirf 90 room choose karte hain (84% wahin chhor dete hain), aur form khol kar 90 mein se 85 bina likhe chale jaate hain. Advance payment step block nahi karta: 20% offer par live form "BOOK NOW & PAY AT HOTEL" dikhata hai (KB: regular rate pay at hotel — sahi).

**Doosri findings:**
- Live site King Room Rs 8,000 / 6,400 dikha rahi hai; KB source-of-truth (2026-12-03) mein King 8,125 / 6,500 hai aur 6,400 "retired". `knowledge/facts.json` bhi purane rates par hai. Rates ka update website tak nahi pohncha (ya KB aage hai) — Shoaib se confirm.
- `/booking` page ki meta description: "No payment required — confirm via WhatsApp". Regular rate ke liye theek, lekin deal ke liye galat parh sakta hai.
- Google Ads ka GA4-imported conversion `booking_submitted` sirf admin "completed" par chalta hai (30 din mein 2). Fast signal direct gtag conversion se jaata hai.

**Pending:** Shoaib decide karein: (1) rates mismatch, (2) /reservations aur form ka drop kam karne ke liye changes (PR se).

**Client ke liye matlab:** Website se booking aa rahi hai (30 din mein 6), tracking theek hai. Zyada guest call/WhatsApp pasand karte hain; website booking barhane ke liye room page aur form asaan karna hai.

## 2026-12-22 — WhatsApp booking system ka analysis (read-only)

- **Kya kiya:** bot ka code, live endpoints aur 33 din ki chats (9,255 messages, 611 chats) check kiye. Koi message nahi bheja, kuch on nahi kiya. Plan: https://claude.ai/artifact/NQPbP6YEmi3KckSrqnVCPX
- **Nateeja:** bot bana hua hai magar chats mein us ka koi message nahi. On karne se pehle: staff alert, WhatsApp/email confirmation, faltu chats ka filter, Roman Urdu, chat wali bookings dashboard mein, ek rate aur ek advance ka usool.
- **Pending:** advance ka faisla, client ka rates form, reception ka alert number, WhatsApp account par payment card.
- **Client ke liye matlab:** guest ko foran jawab aur saaf confirmation, staff ke paas sirf asli bookings.

## 2026-12-22: Guest questions from the full WhatsApp history (read-only)
- Done: grouped the questions of 2,632 guests (90,663 messages, 20 May to 22 Dec) and compared staff replies with the source of truth and the live website. Nothing sent. Bot answers are a DRAFT in KB marketing_doc `guest-faq-bot`. Analysis: https://claude.ai/artifact/2bsvFu6M31CUNpRpZ87F9V
- Finding: about 1,140 guests asked the rate; 26% got no written rate within 24 hours. Staff answers conflict on 13 topics. Staff's saved replies carry a wrong email (info@elegant-suites.com).
- Pending: hotel's answers to 14 questions; staff to correct the email.
- Client meaning: every guest can get the same correct answer, day or night.
