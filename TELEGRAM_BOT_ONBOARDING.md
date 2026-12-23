# Telegram Bot Onboarding — New Users

Purpose: new submitters answer three quick questions and one question for the next show. Copy is written at about an 8th-grade reading level.

## Assumptions

- Scale is **-5 to 5** for sleep, stress, and pain.
- **Sleep:** -5 = very poor, 0 = okay, 5 = excellent.
- **Stress:** -5 = very calm, 0 = neutral, 5 = very stressed.
- **Pain:** -5 = no pain, 0 = mild, 5 = severe. (Confirm this direction.)
- “New” means first time submitting through this bot.
- If the submitter is a child, a parent or guardian must submit and consent.

## Bot flow

1. `/start`
   - “Welcome. This is a new way to share a coloring page.”
   - “Please answer 3 quick questions. There are no right answers.”

2. Sleep
   - “How is your sleep?”
   - Buttons: -5, -4, -3, -2, -1, 0, 1, 2, 3, 4, 5
   - Labels: -5 very poor · 0 okay · 5 excellent

3. Stress
   - “How stressed are you?”
   - Buttons: -5 to 5
   - Labels: -5 very calm · 0 neutral · 5 very stressed

4. Pain
   - “How much pain are you in?”
   - Buttons: -5 to 5
   - Labels: -5 no pain · 0 mild · 5 severe

5. Show question
   - “What question do you have for the next show?”
   - “Keep it short. We may read it on air.”

6. Consent
   - “Please confirm:
     - You are 18 or older, or a parent/guardian is submitting for a child.
     - You agree to use your answers and art on the show and related materials.”
   - Buttons: **Yes, I agree** / **No, do not use it**

7. If No
   - “Thanks. We will not use your art or answers.”

8. If Yes
   - “Thanks. We’ll use this to plan the next show.”
   - “You can change your mind by contacting [support contact].”

## Data to store

- Answers: sleep, stress, pain
- Show question
- Consent text/version, timestamp, channel
- Artwork/file only after consent
- Optional name/handle only if the user gives it and agrees

Do not store art before consent is complete. Keep names/faces optional. Do not use facial expressions or photos to infer emotion or happiness.

## Reading-level notes

- Short sentences.
- Common words.
- One question per screen.
- Explain any scale label clearly.
- Avoid jargon like “psychological,” “biometric,” or “engagement.”

## Open questions

- Should pain be 0–10 instead of -5 to 5?
- Should new users also answer an optional “what do you want to see next?” question?
- What is the support contact for changing consent?
