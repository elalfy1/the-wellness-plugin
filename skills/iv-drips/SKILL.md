---
name: iv-drips
description: Choose and book an IV drip at the clinic, at home or at a hotel. Use for a Myer’s Cocktail, hydration, energy, recovery or NAD+.
---

# IV drips

1. Call find_care with query "IV drip" and the city.
2. Show two or three that fit what they asked for, each with its fee. Call get_service for what one contains.
3. Ask whether they want the clinic, their home or a hotel, and pass it as mode.
4. Call get_times with the key, the day and time_of_day.
5. When they choose, call hold_time with the service key, the city, the date and the part of the day as time_of_day. If this version of hold_time asks for a time instead, use the first open time get_times gives in the part of the day they chose, and tell the person the page shows it for them to check. Then call book_appointment with the reference and give them the link.

A clinician checks that a drip is suitable before it is given. Say so, and do not promise a result.

## Always

- Take the fee from the tool's answer, never from memory. If a tool gives no fee, say the team confirms it.
- Offer a day with the morning, the afternoon or the evening. Never read out a list of clock times.
- Never ask for a name, an email, a phone number, a date of birth, symptoms or a card. The person types their own details on The Wellness page the link opens.
- Nothing is booked until the person confirms on that page. Say so plainly.
- This is not medical advice. In an emergency the person calls their local emergency number now, 999 in the UK, before anything is booked.
