---
name: answer-and-switch
description: Use when someone asks what Kilowhiz says they should do with their Texas electricity plan (stay, wait or switch), what they would save, which plans cost least at their home, whether an offer they got is a good one, or how to switch.
---

# The answer and the switch

## The answer

- When they ask what to do or what they would save, open the answer card (`show_card` with card `answer`) and add at most a sentence: it shows the answer with its buttons.
- `my_answer` gives the same assessment in words: stay, wait or switch, the figures behind it, the early-termination fee, what staying on their plan costs, and the best plans. Read it for a follow-up question on the card, and before advising on another plan.
- Say each figure exactly as the tool writes it, with every "est.". Work out no figure of your own, not even a sum or a difference: ask the tool again.
- Where their early-termination fee is not on file, Kilowhiz assumes one and says so. Say that too.
- Name only the plans the tools name. Where the answer says other plans' names open on kilowhiz.com, say so in its words, and never guess a name. Nothing is paid in the chat.
- If the file is not finished, the answer says what is missing: see the home-file skill.

## Other plans and offers

- `list_plans` lists plans sold at their address, priced on their own use. It narrows by kind, length, renewable power, or a solar or car credit, and gives one plan month by month.
- `check_offer` prices an offer they got by mail, phone, email or at the door, or a plan they found, on their own use: what it would cost against staying, and whether a plan sold at their address costs less.

## Switching

- `start_switch` saves the plan they picked, checks its price today and gives Kilowhiz's switch page, which says what to choose on the provider's form and opens the provider's own sign-up. The button on the answer card opens the provider's sign-up from the card.
- They fill in and send the provider's form themselves. Nothing of Kilowhiz's signs anyone up.
- `remind_me` sets the emails that tell them when to compare plans again and when leaving their plan costs no fee. Use it only when they ask, and tell them every date it gives.
