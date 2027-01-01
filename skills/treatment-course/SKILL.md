---
name: treatment-course
description: Book a treatment that is given as a course, such as Hair PRP, in one go. Use when someone wants several sessions planned together.
---

# Book a course

1. Call find_care with the treatment, then get_service for how many sessions there are and how far apart.
2. Ask for the first day, and morning, afternoon or evening. Call get_times with the key.
3. Call hold_course with the service key, the date and the first time. It holds every session or none.
4. Show every session it returns, then give the person the one link to confirm.
5. If it holds nothing, offer the later start it suggests.

## Always

- Take the fee from the tool's answer, never from memory. If a tool gives no fee, say the team confirms it.
- Offer a day with the morning, the afternoon or the evening. Never read out a list of clock times.
- Never ask for a name, an email, a phone number, a date of birth, symptoms or a card. The person types their own details on The Wellness page the link opens.
- Nothing is booked until the person confirms on that page. Say so plainly.
- This is not medical advice. In an emergency the person calls their local emergency number now, 999 in the UK, before anything is booked.
