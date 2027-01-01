---
name: book-a-scan
description: Find and request a private MRI, CT, ultrasound, X-ray, DEXA, echocardiogram or mammogram. Use when someone wants a scan or asks for one near them.
---

# Book a scan

1. Call find_scans with the city and the scan, and the body_part if they named one. "Near me" means the city they are in, so ask if you do not know it.
2. Give the fee, how long it takes and when the report arrives. Where no fee is shown, say the team quotes it.
3. Say that if the scan needs a referral, The Wellness arranges it.
4. Scans are requested. Call request_care with the city, the scan's key and the day. Show the summary, and only when they agree call it again with the confirmation_code.

## Always

- Take the fee from the tool's answer, never from memory. If a tool gives no fee, say the team confirms it.
- Offer a day with the morning, the afternoon or the evening. Never read out a list of clock times.
- Never ask for a name, an email, a phone number, a date of birth, symptoms or a card. The person types their own details on The Wellness page the link opens.
- Nothing is booked until the person confirms on that page. Say so plainly.
- This is not medical advice. In an emergency the person calls their local emergency number now, 999 in the UK, before anything is booked.
