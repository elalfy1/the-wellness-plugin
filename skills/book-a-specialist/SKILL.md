---
name: book-a-specialist
description: Find a consultant by specialty, condition, name, city or language, and book. Use for a cardiologist, dermatologist, gynaecologist, psychiatrist or any other specialist.
---

# Book a specialist

1. Call find_specialists with what they gave you: specialty, condition, name, city, language or highest fee.
2. Show up to three. For each give the specialty, the languages, the fee and the link to check their registration.
3. Call get_times with the specialist's slug, the city and time_of_day.
4. When they choose, call hold_time with the service key, the city, the date and the part of the day as time_of_day. If this version of hold_time asks for a time instead, use the first open time get_times gives in the part of the day they chose, and tell the person the page shows it for them to check. Then call book_appointment with the reference and give them the link.
5. If nobody fits and the answer has closest, show those and say what set_aside names, for example the language. Ask before going on with one.
6. If there is nobody at all, call request_care with the city and a few words on the kind of specialist, never on symptoms.

## Always

- Take the fee from the tool's answer, never from memory. If a tool gives no fee, say the team confirms it.
- Offer a day with the morning, the afternoon or the evening. Never read out a list of clock times.
- Never ask for a name, an email, a phone number, a date of birth, symptoms or a card. The person types their own details on The Wellness page the link opens.
- Nothing is booked until the person confirms on that page. Say so plainly.
- This is not medical advice. In an emergency the person calls their local emergency number now, 999 in the UK, before anything is booked.
