# /design-md — Install a Brand Design System

Fetches a DESIGN.md from the awesome-design-md collection and saves it to the project root so Claude uses it when generating UI.

## Usage
```
/design-md <brand>
```

## Available Brands
airbnb, airtable, apple, bmw, cal, claude, clay, clickhouse, cohere, coinbase,
composio, cursor, elevenlabs, expo, ferrari, figma, framer, hashicorp, ibm,
intercom, kraken, lamborghini, linear.app, lovable, minimax, mintlify, miro,
mistral.ai, mongodb, notion, nvidia, ollama, opencode.ai, pinterest, posthog,
raycast, renault, replicate, resend, revolut, runwayml, sanity, semrush, sentry,
spacex, spotify, stripe, supabase, superhuman, tesla, together.ai, uber, vercel,
voltagent, warp, webflow, wise, x.ai, zapier

## Steps

1. Read `$ARGUMENTS` as the brand slug (e.g. `stripe`, `notion`, `apple`).
   - If no argument provided, list the available brands above and ask the user to pick one.
   - Normalize to lowercase and trim whitespace.

2. Fetch the DESIGN.md from:
   `https://raw.githubusercontent.com/VoltAgent/awesome-design-md/main/design-md/{brand}/DESIGN.md`

   Use the WebFetch tool with prompt: "Return the full raw content of this file unchanged."

3. If the fetch returns a 404 or empty content, tell the user the brand slug was not found and list the available brands.

4. Write the fetched content to `DESIGN.md` in the project root (overwrite if one already exists — warn the user first if a DESIGN.md is already present).

5. Confirm to the user:
   - Which brand was installed
   - That `DESIGN.md` is now at the project root
   - That Claude will automatically reference it during all UI generation tasks in this session

6. Read the newly saved `DESIGN.md` into context so it is immediately active for the current session.

## Behavior After Install

Once a DESIGN.md is installed, apply its design tokens, color palette, typography, and component rules to every piece of UI you generate in this project — unless the user explicitly overrides a specific rule.

Reference the DESIGN.md as the primary design authority, above any generic defaults.
