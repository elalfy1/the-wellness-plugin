---
name: video-gp
description: Arrange a private GP by video for £150. Use when someone wants a video visit with a doctor, for example tomorrow morning.
---

# See a GP by video

1. Ask which day suits them, and morning, afternoon or evening, if they have not said. "Tomorrow morning" is enough to go on.
2. If find_gp is in your list of tools, call it with mode video and make the call in next. Otherwise call find_care with query "GP" and mode video. If it returns a GP by video, use its key with get_times and hold_time.
3. If it does not, call request_care with the city, service "video GP" and the date. Pass time_of_day when the tool takes it. Show the person the summary it returns. Only when they agree, call it again with the confirmation_code.
4. Tell them what the answer says happens next. A video GP is £150.

## Always

- Take the fee from the tool's answer, never from memory. If a tool gives no fee, say the team confirms it.
- Offer a day with the morning, the afternoon or the evening. Never read out a list of clock times.
- Never ask for a name, an email, a phone number, a date of birth, symptoms or a card. The person types their own details on The Wellness page the link opens.
- Nothing is booked until the person confirms on that page. Say so plainly.
- This is not medical advice. In an emergency the person calls their local emergency number now, 999 in the UK, before anything is booked.
