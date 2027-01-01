---
name: phone-gp
description: Book a private GP by phone for £60 in London. Use when someone wants to speak to a doctor by phone.
---

# Speak to a GP by phone

1. Call find_care with query "telephone consultation" and city london. The key is gp-telephone and the fee is £60.
2. Ask which day suits them, and morning, afternoon or evening. Call get_times with the key, the day and time_of_day.
3. When they choose, call hold_time with the service key, the city, the date and the part of the day as time_of_day. If this version of hold_time asks for a time instead, use the first open time get_times gives in the part of the day they chose, and tell the person the page shows it for them to check. Then call book_appointment with the reference and give them the link.

## Always

- Take the fee from the tool's answer, never from memory. If a tool gives no fee, say the team confirms it.
- Offer a day with the morning, the afternoon or the evening. Never read out a list of clock times.
- Never ask for a name, an email, a phone number, a date of birth, symptoms or a card. The person types their own details on The Wellness page the link opens.
- Nothing is booked until the person confirms on that page. Say so plainly.
- This is not medical advice. In an emergency the person calls their local emergency number now, 999 in the UK, before anything is booked.
