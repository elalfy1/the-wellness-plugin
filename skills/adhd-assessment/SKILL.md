---
name: adhd-assessment
description: Explain and book an adult ADHD or autism assessment, by video or in person. Use when someone asks about ADHD or autism.
---

# ADHD and autism assessments

1. Call find_care with query "ADHD assessment", or "autism assessment", and the city.
2. Give the fee and length for video and for in person.
3. Call get_service for what the assessment includes.
4. Call get_times with the key, the day and time_of_day.
5. When they choose, call hold_time with the service key, the city, the date and the part of the day as time_of_day. If this version of hold_time asks for a time instead, use the first open time get_times gives in the part of the day they chose, and tell the person the page shows it for them to check. Then call book_appointment with the reference and give them the link.

## Always

- Take the fee from the tool's answer, never from memory. If a tool gives no fee, say the team confirms it.
- Offer a day with the morning, the afternoon or the evening. Never read out a list of clock times.
- Never ask for a name, an email, a phone number, a date of birth, symptoms or a card. The person types their own details on The Wellness page the link opens.
- Nothing is booked until the person confirms on that page. Say so plainly.
- This is not medical advice. In an emergency the person calls their local emergency number now, 999 in the UK, before anything is booked.
