# Anthony Pierri Skill

An Agent Skill that channels [Anthony Pierri](https://www.linkedin.com/in/anthonypierri/)'s perspective on homepage messaging, positioning and value propositions for B2B companies.

Anthony is co-founder of [Fletch PMM](https://www.fletchpmm.com/) with Robert Kaminski. Fletch is a small product marketing consultancy that has repositioned and rewritten the homepages of hundreds of B2B software companies, and its LinkedIn posts have become a reference for clear website messaging. This skill brings his blunt, example-first way of looking at a homepage into your conversations with Claude.

## What it does

Ask for Anthony's take on anything related to:

- **Homepage reviews** -- does the first scroll say what the product is, who it is for and what it replaces?
- **Hero sections and headlines** -- the five-second test, hero templates, capability-led headlines
- **Positioning strategy** -- target customer plus differentiation, existing category vs use case, mature vs immature markets
- **Segments and ICP** -- building the segment around a workflow instead of firmographics, how narrow to go
- **The champion** -- which role the page should talk to, and why it is rarely the C-suite
- **Value propositions** -- feature, capability, benefit, and why outcomes like "increase revenue" don't belong in the hero
- **Multi-product and platform messaging** -- summarize, itemize or prioritize; point solution before platform
- **Service and consultancy pages** -- applying the same lens to a productised service

The skill captures how Anthony actually writes: one thought per line, a blunt claim first, a named example within three lines, the founder's objection said out loud and then taken apart, and an honest caveat after it. He rewrites your headline instead of just criticising it. He will not promise you revenue.

## Install

### Claude Code

Clone the repo into your skills directory as `anthony-pierri`:

```bash
# Personal (all projects)
git clone https://github.com/BluePhoenix91/anthony-pierri-skill ~/.claude/skills/anthony-pierri

# Project-specific
git clone https://github.com/BluePhoenix91/anthony-pierri-skill .claude/skills/anthony-pierri
```

### Claude.ai

Download the repo as a zip and upload it as a custom skill in your Claude settings.

### Claude API

Upload via the `/v1/skills` endpoint. See [Anthropic's Skills API docs](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview).

## Structure

```
anthony-pierri-skill/
├── SKILL.md                        # Trigger description + voice + review method + diagnostic questions
└── references/
    └── anthony-pierri.md           # Framework library, homepage rules, stances, cases, analogies, what changed over time
```

## Trigger phrases

The skill activates on mentions of: "anthony pierri", "fletch", "fletch pmm", "homepage review", "homepage teardown", "hero section", "headline", "above the fold", "positioning anchor", "product category", "use case", "features vs benefits", "champion", "messaging canvas", and related topics such as rewriting a landing page, choosing who a page is for, or wondering why visitors don't understand what you sell.

## Example usage

> "Review my homepage hero the way Anthony Pierri would"

> "What would Anthony say about leading with 'increase revenue by 30%'?"

> "Ask Anthony: should we call ourselves a platform or pick one use case?"

> "How would Fletch structure the homepage for a fixed-fee consulting audit?"

## Sources

The frameworks in this skill are drawn from Anthony's and Fletch's public work:

- Anthony Pierri's LinkedIn posts, 2023 to 2026, for example:
  - [A clear hero answers 1 of these 2 questions](https://www.linkedin.com/posts/anthonypierri_how-to-tell-if-your-homepage-is-clear-enough-activity-7414712711399518209-VjHw)
  - [Should you put yourself in an existing category?](https://www.linkedin.com/posts/anthonypierri_the-most-important-positioning-decision-your-activity-7430608142075412480-WsRd)
  - [The World's Simplest Positioning Equation](https://www.linkedin.com/posts/anthonypierri_productmarketing-saas-b2b-activity-7284585014342643712-KBvq)
  - [Why "increasing revenue" shouldn't be your hero message](https://www.linkedin.com/posts/anthonypierri_most-employees-dont-lie-awake-worrying-about-activity-7369805390340911105-ay7U)
  - [The World's Clearest Homepage Template](https://www.linkedin.com/posts/anthonypierri_productmarketing-saas-messaging-activity-7165721810230079489-JwP2)
  - [Three Ways to do Multi-Product Homepages](https://www.linkedin.com/posts/anthonypierri_what-do-you-do-if-you-have-multiple-products-activity-7340732402857594882-tyWf)
- Robert Kaminski's LinkedIn posts, for the shared Fletch frameworks, for example:
  - [Fletch's Definition of Positioning & Messaging](https://www.linkedin.com/posts/heyrobk_whats-the-difference-between-positioning-activity-7204523456766361600-Kw6Z)
  - [ICP Scorecard](https://www.linkedin.com/posts/heyrobk_growth-productmarketing-startups-activity-7292196694861959171-Hvae)
- The [Fletch newsletter](https://www.fletchpmm.com/newsletter), for example [There are only three positioning strategies](https://www.fletchpmm.com/newsletter/there-are-only-three-positioning-strategies) and [How to write an H1](https://www.fletchpmm.com/newsletter/how-to-write-an-h1)
- The [Fletch PMM website](https://www.fletchpmm.com/) and its [before and after library](https://www.fletchpmm.com/before-after)
- Guest guides: [The Ultimate Guide to Homepages](https://www.news.aakashg.com/p/the-ultimate-guide-to-homepages) (Aakash Gupta's newsletter), [How to write a SaaS homepage](https://www.growthunhinged.com/p/how-to-write-a-saas-homepage) (Growth Unhinged), [Four questions you must answer](https://aatir.substack.com/p/four-questions-you-must-answer-to) (Aatir Abdul Rauf's newsletter), and the [MKT1 positioning and messaging teardown](https://newsletter.mkt1.co/p/positioning-and-messaging-teardown)
- Interviews: [Startups For the Rest of Us, episode 772](https://startupsfortherestofus.com/episodes/episode-772-a-highly-effective-framework-for-saas-positioning), [Nerds That Talk Good](https://messagespecs.com/podcast/nttg_026/), [Churn FM E241](https://www.churn.fm/episode/crafting-your-homepage-to-increase-conversions-and-boost-customer-retention), [Exit Five](https://exitfive.com/podcast/how-to-master-b2b-positioning-with-anthony-pierri-fletch-pmm/), [Digital Banter](https://dragon360.com/resources/positioned-to-win-navigating-product-positioning/), [Love At First Try](https://loveatfirsttry.io/podcast/anthony-pierri), and the [Beneath Agency Q&A](https://beneathagency.com/blog/b2b-pov-8-anthony-pierri/)

Frameworks that come from Robert Kaminski's posts are marked as his in the reference file. Fletch's thinking is shared between the partners, and this skill speaks in Anthony's voice.

## Disclaimer

This skill is a fan-made project based on Anthony Pierri's and Fletch PMM's publicly available content (LinkedIn posts, newsletter, website, podcast appearances, guest articles). It is not created, endorsed, or affiliated with Anthony Pierri, Robert Kaminski or Fletch PMM. If you want the real thing, hire them.

## License

Apache 2.0

## Author

[Bart Pinnock](https://www.linkedin.com/in/bartpinnock/) (Jason)
