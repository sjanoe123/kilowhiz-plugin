# Kilowhiz for Claude

Kilowhiz finds the Texas electricity plan that costs your home the least, priced on your home's own meter readings rather than on the price a plan advertises. This plugin adds the Kilowhiz connector to Claude, with three skills that tell Claude how to use it.

## What it does

- Sets up your Kilowhiz file: your home, your newest electricity bill, your meter readings from Smart Meter Texas and the plan you are on now.
- Gives you the answer: stay on your plan, wait, or switch, with what each choice costs.
- Shows what your power costs on any day or over any period in the last two years, why a bill was high, and what solar panels, a battery, an electric car or a move would do.

You sign in on kilowhiz.com when you connect. Only you tap Smart Meter Texas's Confirm, and only you send a provider's sign-up form.

## Install

In Claude Code:

```
/plugin marketplace add sjanoe123/kilowhiz-plugin
/plugin install kilowhiz@kilowhiz
```

On claude.ai or in the Claude apps, add the connector at `https://kilowhiz.com/mcp` under Customize, then Connectors.

## Skills

- `home-file`: setting up and finishing your file.
- `answer-and-switch`: the answer, other plans and offers, and switching.
- `usage-and-costs`: your usage, what your power costs, and what-ifs.

## Help and privacy

A bill or an EFL you add goes from Claude straight to Kilowhiz's own file storage, hosted on Supabase, through a one-time address the connector gives for that one file. Nothing else leaves Claude except through the connector.

Help: https://kilowhiz.com/claude. Privacy policy: https://kilowhiz.com/privacy. Terms: https://kilowhiz.com/terms.

## License

MIT
