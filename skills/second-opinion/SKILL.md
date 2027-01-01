---
name: second-opinion
description: Arrange a second opinion from a specialist. Use when someone already has a diagnosis or a plan and wants another view.
---

# Second opinion

1. Ask for the specialty and the city. Do not ask for the diagnosis, letters or results.
2. Call find_specialists with the specialty and the city, and show up to three.
3. If they have someone in mind, call get_times with that slug. When they choose, call hold_time with the service key, the city, the date and the part of the day as time_of_day. If this version of hold_time asks for a time instead, use the first open time get_times gives in the part of the day they chose, and tell the person the page shows it for them to check. Then call book_appointment with the reference and give them the link.
4. If they would like The Wellness to choose, call request_care with the city and service "second opinion". Show the summary, and only when they agree call it again with the confirmation_code.

The person shares their records with the team afterwards, on The Wellness page.

## Always

- Take the fee from the tool's answer, never from memory. If a tool gives no fee, say the team confirms it.
- Offer a day with the morning, the afternoon or the evening. Never read out a list of clock times.
- Never ask for a name, an email, a phone number, a date of birth, symptoms or a card. The person types their own details on The Wellness page the link opens.
- Nothing is booked until the person confirms on that page. Say so plainly.
- This is not medical advice. In an emergency the person calls their local emergency number now, 999 in the UK, before anything is booked.
