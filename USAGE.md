# GTM Suite — Usage Guide

Two plugins, one marketplace. Works in **Claude Cowork** and the Claude Code CLI.

## Install (run once, in Cowork)

```
/plugin marketplace add /Users/andre/.claude/cowork-marketplaces/gtm-suite
/plugin install hormozi-skills@gtm-suite
/plugin install coldiq-gtm-skills@gtm-suite
```

Then `/plugin` → **Installed** tab to confirm. If they don't show immediately, run `/reload-plugins` or restart the app.

To remove later: `/plugin uninstall <name>@gtm-suite`. To update after editing files here: `/reload-plugins`.

---

## How to use
Just describe your task in plain language — the matching skill auto-activates from its description. Or type `/` to pick one explicitly. Master skills (Clay, Cold Email, etc.) are orchestrators: ask a broad question and they route to the right sub-skill.

---

## hormozi-skills — offer building
Build and sharpen offers (based on $100M Offers / $100M Leads).

- **Full flow:** ask for the **hormozi-orchestrator** agent → interviews you and produces a complete offer system (market → offer → pricing → pitch → landing page).
- **Single skills:** `hormozi-offer` (build a Grand Slam Offer), `audit-offer` (find weak points), `hormozi-pitch`, `hormozi-hooks`, `landing-page-copy`, `pricing-strategy`, `offer-angles`, `bonus-stack`, `objection-destroyer`, `value-perception`, `value-accelerator`, `effort-reduction`, `productize`, `business-model`, `dfy-dwy-diy`, `market-research`, `idea-to-product`, `create-plugin`.

Examples:
- "Build a Grand Slam Offer for my B2B onboarding service"
- "Audit my current offer — it's not converting"
- "Write Hormozi-style hooks for a LinkedIn ad"

---

## coldiq-gtm-skills — outbound / GTM
7 master orchestrators + 34 standalone references.

**Masters (ask broadly, they route):**
- **clay** — enrichment, waterfalls, Claygent, scoring, table setup
- **cold-email** — sequences, deliverability, warmup, SPF/DKIM/DMARC, copy
- **linkedin-ads** — funnel setup, targeting, bidding, creative, measurement
- **linkedin-content** — hooks, formats, posting strategy, engagement
- **list-building** — ICP, sourcing, finding contacts, validation, ABM
- **n8n** — workflow automation, CRM sync, webhooks, self-hosting
- **signal-sourcer** — buying signals, intent data, RB2B/Trigify/Common Room

**Handy standalone skills:** `cold-email-templates-34`, `email-writing-frameworks`, `josh-braun-copywriting`, `gtm-plays-11`, `personalization-6-buckets`, `buying-signals-6`, `clay-enrichment-9step`, `lead-sources-guide`, `cold-call-scripts`, `sdr-master-prompts`, the `bridgebound-*` trigger libraries, and more.

Examples:
- "Set up a Clay email waterfall for 90%+ coverage"
- "Write a 4-touch cold email sequence for VPs of Sales"
- "Which buying signals should I prioritize for outbound?"
- "Build a 3-layer LinkedIn Ads funnel"

---

## Notes
- These plugins are **self-contained here** — they don't auto-update from GitHub. To refresh, re-clone the upstream repos into the plugin `skills/` folders and run `/reload-plugins`.
- Your existing marketing-skills (cold-email, pricing-strategy, etc.) are untouched. Plugin skills are namespaced, so there are no name clashes.

Upstream sources:
- Hormozi: https://github.com/alexsmedile/hormozi-skills
- ColdIQ: https://github.com/sachacoldiq/ColdIQ-s-GTM-Skills
