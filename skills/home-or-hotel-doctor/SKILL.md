---
name: home-or-hotel-doctor
description: Send a private doctor to a home, hotel or office. London is £495 on weekdays and £595 in the evening and at weekends. Use for a home visit, a hotel doctor or a guest who is unwell.
---

# A doctor at a home or hotel

1. Ask the city, the day, and morning, afternoon or evening.
2. In London, call get_service with gp-home-visit. The visit is £495 on a weekday, and £595 in the evening or at the weekend. Say which one applies to the time they chose.
3. Call get_times with gp-home-visit, mode home, the day and time_of_day.
4. When they choose, call hold_time with the service key, the city, the date and the part of the day as time_of_day. If this version of hold_time asks for a time instead, use the first open time get_times gives in the part of the day they chose, and tell the person the page shows it for them to check. Then call book_appointment with the reference and give them the link.
5. In any other city, call find_care with "doctor at your home or hotel" and that city, give its fee, then request_care.

The address goes on The Wellness page, not in the conversation.

## Always

- Take the fee from the tool's answer, never from memory. If a tool gives no fee, say the team confirms it.
- Offer a day with the morning, the afternoon or the evening. Never read out a list of clock times.
- Never ask for a name, an email, a phone number, a date of birth, symptoms or a card. The person types their own details on The Wellness page the link opens.
- Nothing is booked until the person confirms on that page. Say so plainly.
- This is not medical advice. In an emergency the person calls their local emergency number now, 999 in the UK, before anything is booked.
