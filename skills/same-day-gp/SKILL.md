---
name: same-day-gp
description: Book an in person private GP in London today for £220. Use when someone needs to see a doctor in person today.
---

# See a GP today

1. If anything they say sounds like an emergency, stop and tell them to call 999 or go to A&E now. Book nothing.
2. Call get_service with gp-same-day for what the visit includes. The fee is £220.
3. Call get_times with gp-same-day for today. If today is full, offer tomorrow, or a doctor at their home or hotel.
4. When they choose, call hold_time with the service key, the city, the date and the part of the day as time_of_day. If this version of hold_time asks for a time instead, use the first open time get_times gives in the part of the day they chose, and tell the person the page shows it for them to check. Then call book_appointment with the reference and give them the link.

## Always

- Take the fee from the tool's answer, never from memory. If a tool gives no fee, say the team confirms it.
- Offer a day with the morning, the afternoon or the evening. Never read out a list of clock times.
- Never ask for a name, an email, a phone number, a date of birth, symptoms or a card. The person types their own details on The Wellness page the link opens.
- Nothing is booked until the person confirms on that page. Say so plainly.
- This is not medical advice. In an emergency the person calls their local emergency number now, 999 in the UK, before anything is booked.
