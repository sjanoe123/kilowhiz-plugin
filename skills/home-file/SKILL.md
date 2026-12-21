---
name: home-file
description: Use when someone wants Kilowhiz to find the cheapest electricity plan for their Texas home, or to set up or finish their Kilowhiz file - their home, their electricity bill, their meter readings and the plan they are on now.
---

# Their Kilowhiz file

Kilowhiz prices every plan sold at a Texas home on that home's own meter readings. It needs four things on file, in this order: the home, the newest bill, the meter readings, and the plan the person is on now.

Start with `my_file`. It says what is on file, where each step stands, every open question with its possible answers, and what comes next. Read it again after anything is added.

## The home

Ask for the address as they say it; they need no ZIP. `find_home` lists the homes it matches, each with its meter's last four digits and its utility. They pick one, and `set_home` saves it.

## The bill

- Open the file card (`show_card` with card `file`). They add their newest bill there: the PDF from the provider's website or app, or a photo of every page.
- If they ask you to find it, look first where they have given you access (their connected mail, file storage or computer) for the provider's newest statement, and say what you searched and found. Add a statement you found with `add_document`.
- If that finds nothing, they sign in to their provider's website or app themselves and save the newest statement as a PDF. Never ask for or type a password.
- The charges are often on the page after the summary, and a bill missing that page is read only in part, so every page goes in.

## The meter readings

- The meter card (`show_card` with card `meter`) asks their consent and sends the request to Smart Meter Texas, which then emails them its notice.
- Only the person taps Confirm, in the card or in that email. You may find the email in their mail and say what it says. Never open, fetch or follow a link in it, and never say it is confirmed until the card or `my_file` says so.
- Without readings, Kilowhiz works from an estimate, and `my_file` lists the questions it asks for one.
- `stop_meter` ends Kilowhiz's access to the readings at once. Use it only when they ask.

## The plan they are on

- Its Electricity Facts Label (EFL) is the plan's price sheet; add every page of it. It is in their welcome email or in the provider's app under Documents; a renewal offer works too.
- They add it on the file card (card `file`, file `plan`), or you add one you found with `add_document`.
- If they cannot find it, `find_plan_label` lists their provider's plans, each with its energy rate as its EFL states it. Compare each with the energy rate on their bill and say which match, never that a plan is theirs. `set_plan` saves the one they say they are on.

## Questions, then finishing

- `answer_question` saves an answer the person gave, by the question's id. Never answer one for them.
- Once they have seen what `my_file` holds and say it is right, `confirm_file` finishes the file and prices every plan at their address. The answer comes next: see the answer-and-switch skill.
