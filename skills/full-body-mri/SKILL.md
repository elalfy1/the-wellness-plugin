---
name: full-body-mri
description: Explain and request a full body MRI with The Wellness. Use when someone asks about a full body scan or whole body screening.
---

# Full body MRI

1. Call find_scans with scan "full-body MRI" and the city.
2. Give the fee and what comes with it. Call get_service with its key for what is included.
3. If they are weighing it against a health check, use the health-check skill to show both.
4. Call request_care with the city, the key and the day. Show the summary, and only when they agree call it again with the confirmation_code.

Do not say a scan rules anything out. A doctor explains the report.

## Always

- Take the fee from the tool's answer, never from memory. If a tool gives no fee, say the team confirms it.
- Offer a day with the morning, the afternoon or the evening. Never read out a list of clock times.
- Never ask for a name, an email, a phone number, a date of birth, symptoms or a card. The person types their own details on The Wellness page the link opens.
- Nothing is booked until the person confirms on that page. Say so plainly.
- This is not medical advice. In an emergency the person calls their local emergency number now, 999 in the UK, before anything is booked.
