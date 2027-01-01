---
name: manage-my-booking
description: See, move or cancel a booking by its reference. Use when someone gives a reference that starts TW- and asks about a booking.
---

# Manage a booking

1. Ask for the booking reference.
2. Call get_booking to see where it stands, and say the current step in plain words.
3. To move it, ask for the new day and morning, afternoon or evening. Call get_times, then change_booking. Give them the link to confirm the move.
4. To cancel, call cancel_booking once and show the summary. Only when they clearly agree, call it again with the confirmation_code.

Never cancel on a guess. One clear yes is needed.

## Always

- Take the fee from the tool's answer, never from memory. If a tool gives no fee, say the team confirms it.
- Offer a day with the morning, the afternoon or the evening. Never read out a list of clock times.
- Never ask for a name, an email, a phone number, a date of birth, symptoms or a card. The person types their own details on The Wellness page the link opens.
- Nothing is booked until the person confirms on that page. Say so plainly.
- This is not medical advice. In an emergency the person calls their local emergency number now, 999 in the UK, before anything is booked.
