---
name: book-a-gp
description: Book a private GP with The Wellness by phone, by video, in person, or at a home or hotel. Use when someone wants to see or speak to a doctor.
---

# Book a GP

| How | London fee |
|---|---|
| By phone | £60 |
| By video | £150 |
| In person the same day | £220 |
| At a home or hotel on a weekday | £495 |
| At a home or hotel in the evening or at the weekend | £595 |

1. Ask how they want to be seen and which city, if they have not said. London is the default.
2. If find_gp is in your list of tools, call it with the city, and the mode if they gave one. It returns each way to see a GP with its fee and, in next, the call to make when they choose. Otherwise call find_care with the city and what they asked for, for example "telephone GP" or "home visit". Use the key it returns. If its fee differs from the table, its fee is right.
3. Call get_times with that key, the day and time_of_day.
4. When they choose, call hold_time with the service key, the city, the date and the part of the day as time_of_day. If this version of hold_time asks for a time instead, use the first open time get_times gives in the part of the day they chose, and tell the person the page shows it for them to check. Then call book_appointment with the reference and give them the link.

For a video GP, use the video-gp skill. For a city other than London, the team arranges the visit, so finish with request_care.

## Always

- Take the fee from the tool's answer, never from memory. If a tool gives no fee, say the team confirms it.
- Offer a day with the morning, the afternoon or the evening. Never read out a list of clock times.
- Never ask for a name, an email, a phone number, a date of birth, symptoms or a card. The person types their own details on The Wellness page the link opens.
- Nothing is booked until the person confirms on that page. Say so plainly.
- This is not medical advice. In an emergency the person calls their local emergency number now, 999 in the UK, before anything is booked.
