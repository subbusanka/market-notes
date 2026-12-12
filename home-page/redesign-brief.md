# Home page redesign brief

For the agent that redesigns the Antara home page (https://antara-works.com, repo Antara-Works/home). Starting point: [home-mockup-3.html](home-mockup-3.html) in this folder.

## Task
Produce one self-contained mockup HTML file that looks like a refined enterprise product site. Keep the content below. Change the design. Do not change the live site or any repo until the owner approves the mockup.

## Why the page exists
- Antara is a new, unincorporated venture in stealth. It has no customers, no funding and no legal entity.
- The page is the public face the AWS Activate Founders application will be judged against. The application asks what is being built, and a bare placeholder site weakens it. The page must show a credible, real, clearly described product direction.
- Anthropic's startup program comes later, after incorporation. The page will be looked at again then.
- The owner keeps the root email, AWS Builder ID and website on one domain, antara-works.com.
- How reviewers read the site is unconfirmed, so the page should read as legitimate to a person and to an automated check: clear category, real contact route, no overclaiming.
- Stealth means describing outcomes and principles. The page must not reveal how Antara is built.

## What is wrong with the current mockup
The content is right. The look is wrong: it reads as childish, like a high-school page. Large plain card blocks, weak type hierarchy, generic spacing.

Aim for a restrained, confident look in the spirit of Databricks, Snowflake or Google Cloud product pages: a tight type scale, generous whitespace, thin dividers, few boxes, no emoji or playful elements. Add one real visual, a clean diagram of the four-step path in or just under the hero. No component names, no screenshots, no architecture detail.

## Colors (decided, keep)
Nav and hero #0B1B34, accent #3D5AFE, tint #E6EBFF, page #F3F5F9, card #FFFFFF, text #0F1B2D, muted #55657A, divider #DCE2EC, inactive nav text #9FB0CC. Plain white wordmark "Antara". No light and dark toggle. Everything on the left is left-aligned, starting with the wordmark.

## Content (decided, keep the wording)
1. **Hero.** "Agent-ready data services. Your team's expertise, institutionalized." Sub: "Antara connects to your data sources, discovers how the data fits together, and generates pipelines and APIs for agents. Agents propose, you approve." Button: Request early access. The headline is marked to refine later.
2. **The problem.** "Without institutionalized knowledge of what data means, sprawl sets in, the source of truth is lost, and every new pipeline multiplies the problem." Three supporting points: tribal knowledge sprawls; the source of truth is lost; every pipeline multiplies it.
3. **How it works**, four steps in industry terms: Data source integration. Automated data discovery and profiling. Ontology and semantic-layer governance. Pipeline generation and agent-ready APIs.
4. **Principles**, under the line "Agents propose, you approve. Your data, your environment, your record.":
   - Your data stays yours: runs in your own environment and only reads your sources.
   - Meaning is approved, not guessed: you approve each claim about what your data means, with a reason on record.
   - Every answer shows its footing: grounded or exploratory. This is a direction, not built yet.
   - Every change is on record: it is all in Git.
5. **Who builds it.** "Built by an engineer whose career spans data integration leaders like Informatica and data scale at LinkedIn, and who now builds AI and Kubernetes infrastructure." Sizing to revisit.
6. **Request early access** form: work email, a "what brings you here" dropdown (Early access, Partnership, Investor, Other), optional note, and the line "We use your email only to reply." The mockup form need not send anything. In the build it emails the owner and has a spam guard.
7. **Footer.** © 2026 Antara Works, Privacy, Terms, Sign in (to https://portal.antara-works.com).

## Rules
- Use industry terminology, not casual wording. The owner rejected flat, generic phrasing such as "slow to onboard data" and bare verbs.
- Name no tools or stack. Say nothing about how Antara is built. Name no former employers other than Informatica and LinkedIn.
- Do not say "Inc.", give an address or location, or claim customers, funding or traction.
- Do not say "data as a service": it sounds hosted. Say "agent-ready data services".
- Do not frame the reader's team as weak. Frame Antara as leverage for their expertise.
- The own-environment claim must be checked against competitors' deployment pages before the page goes live.
- Privacy and Terms are dead links until real pages are written. Terms need a lawyer's look.
- No secrets, account IDs or phone numbers anywhere.

## Read first
- This repo's digests/2026-12-11-agentic-data-engineering.md and companies/walt/ for how a competitor presents itself.
- inspiration/stealth-landing-page-blueprint.md for the five-block pattern, used as inspiration only.
- Antara-Works/portal, docs/color-scheme.md for the palette.

## Done means
One mockup file that looks clearly more refined than the attached one, checked by screenshot at desktop and phone width, plus a short list of what changed and any content you were unsure of. Report in one short sentence.
