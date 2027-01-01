---
name: book-a-blood-test
description: Find and book a private blood test, by panel or by marker, at the clinic or at home. Use for cholesterol, thyroid, hormones, vitamin D, HbA1c or a full health panel.
---

# Book a blood test

1. Call find_blood_tests with the city and the marker or panel they named. Pass at_home true if they want to stay at home.
2. Show no more than three panels. For each give the fee, how many markers it measures, and when results arrive.
3. If they ask what is in a panel, call get_service with its key.
4. Call get_times with the key, the day and time_of_day.
5. When they choose, call hold_time with the service key, the city, the date and the part of the day as time_of_day. If this version of hold_time asks for a time instead, use the first open time get_times gives in the part of the day they chose, and tell the person the page shows it for them to check. Then call book_appointment with the reference and give them the link.

Every result is read by a doctor. Do not interpret a result here. Offer a GP instead.

## Always

- Take the fee from the tool's answer, never from memory. If a tool gives no fee, say the team confirms it.
- Offer a day with the morning, the afternoon or the evening. Never read out a list of clock times.
- Never ask for a name, an email, a phone number, a date of birth, symptoms or a card. The person types their own details on The Wellness page the link opens.
- Nothing is booked until the person confirms on that page. Say so plainly.
- This is not medical advice. In an emergency the person calls their local emergency number now, 999 in the UK, before anything is booked.
