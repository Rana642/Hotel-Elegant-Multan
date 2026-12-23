# Work Log - Hotel Elegant Executive Suites

## 2026-12-21 (Google Ads: audit aur conversion fix)
- **Audit:** account 6223250696 ka balance 19 Nov se khatam (22,000/22,000), campaigns SUSPENDED. Aug ki 232 "conversions" zyada tar Maps Directions thin. Website booking form se aaj tak 0 conversion. "Bookings", "Planning to Travel", "Already in Multan" se ~9,440 PKR bina conversion ke kharch hue.
- **Live change (Shoaib ne card par manzoor kiya):** "Booking Started" ko secondary kiya (ab ginti mein nahi), "Hotel Booking Purchase" ko primary banaya.
- **Pending:** balance add (Shoaib); booking form tag test; Maps campaign ka dry run (Shoaib ne 3no hotels mein Maps + Search pattern manga); campaign-level goals UI se.
- **Client ke liye matlab:** Google ab sirf asal booking ko ginega, form kholne ko nahi.

## 2026-12-21 (Google Ads: Maps campaign bani)
- **Kya kiya (Shoaib ne card par 700 PKR/din manzoor kiya):** "Elegant | Search | Near Me (Maps) | Dec-26" (id 24651922278) banayi. Budget 700 PKR/din, Maximize clicks, sirf Google Search, location Multan (presence), English + Urdu. Ad group "Hotel Near Me": 9 keywords (Shiza ki Maps campaign jaise + "hotel in gulgasht"), 14 negatives. Ek RSA, final URL /lp/book. Status ENABLED; balance aane tak suspended rahegi.
- **Ad copy:** price, "pay at hotel", 25% offer aur review count jaan boojh kar nahi daale (Elegant rules: deals full advance; price/offer live check ke baad).
- **Pending:** Non-brand ads mein "Pay at Hotel on Arrival", "Book 7+ Days, Save 25%", "Rooms From Rs 6,000 + Tax" aur "631 Reviews" Elegant rules ke khilaf ho sakte hain; review karna hai. Campaign goal (Directions + Maps calls) UI se set karna hai.

## 2026-12-21 (Google Ads: ad lines + 2-campaign pattern)
- **Ads (Shoaib ne manzoor kiya):** Non-brand ki 2 RSAs se "Rooms From Rs 6,000 + Tax" (retired) aur "Pay at Hotel on Arrival" hataye; "631 Reviews" -> "Rated 4.6 on Google"; "Free Cancellation" add. Maps ad headlines Shiza se alag kiye.
- **Pattern:** Brand campaign PAUSE. Non-brand mein "hotel elegant multan", "elegant suites multan" add. ON: Non-brand (1,700) + Near Me (Maps) (700).
- **Pending:** website /reservations abhi purane rates dikha rahi hai (6,400 / 8,000), KB 2026-12-03 rates (6,500) se match nahi.

## 2026-12-21 (Google Ads: guest types coverage, Shoaib ne manzoor kiya)
- Non-brand: UAE + Saudi + UK add (Pakistan pehle se). Naya group 'Brand - Hotel Elegant' (4 keywords + RSA); brand keywords hotel-in-multan se yahan move. Planning ads mein 'Book Before You Travel' aur 'Deals paid in advance with free cancellation and 100% refund'. Maps ad mein 'Room Ready Tonight'.
- **Note:** "hotel room tonight" / "hotel for tonight" keywords Google ne Clickbait policy par reject kiye; add nahi hue.

## 2026-12-21 (Google Ads: campaign-level conversion goals, API se)
- ABS fix (partialFailure hataya, Portfolio PR #1) Hostinger par deploy hua, phir goals API se lagaye.
- Maps campaign 24651922278: Get directions ON, Calls ON; Purchase, Begin checkout, Lead form, Website contact off. Non-brand 24327909001: Begin checkout off.
- **Note:** "Contact (Google hosted)" goal Google ne Search campaign mein biddable nahi hone diya, is liye Maps campaign directions + calls par bid karti hai.
- **Client ke liye matlab:** Maps campaign ab sirf Maps directions aur calls ke liye optimise hoti hai, Search campaign website booking, WhatsApp aur calls ke liye.


## 2026-12-22 (Google Ads: Search campaign city targeting, Shoaib ne manzoor kiya)
- Search campaign 24327909001: Pakistan, UAE, Saudi, UK hataye. 14 shehar lagaye: Multan; main Karachi, Lahore, Islamabad, Rawalpindi, Faisalabad; test Rahim Yar Khan, Bahawalpur, Khanewal, DG Khan, Vehari; global Dubai, Jeddah, Doha. Targeting PRESENCE_OR_INTEREST -> PRESENCE.
- Wajah: city demand data (KB city-demand-2026-12-22, Meta data) + Google 30-din location report (Doha 4 clicks / 3 leads, Vehari clicks, Multan sab se zyada leads). Gujranwala, Sialkot, UK nikale.
- **Pending:** 2 hafte baad shehar-wise result dekh kar test cities rakhein ya hatayein.
- **Client ke liye matlab:** budget sirf un shehron par lagega jahan se log Multan ke hotel dhoondte hain.


## 2026-12-23 (Google Ads: call button, Shoaib ne manzoor kiya)
- 0317 3330998 ka call button (KB NAP/GBP number) Non-brand aur Maps campaign dono par laga diya.
- Note: account mein purana paused call asset ghalat number 0317 3330996 ke saath pada hai (sirf Elegant). Isay kabhi on na karein.
- **Client ke liye matlab:** guest ab ad se seedha hotel ko call kar sakta hai.
