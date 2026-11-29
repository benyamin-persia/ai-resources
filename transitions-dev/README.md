# Transitions.dev — UI Motion Library, Skill & Agent

Shared by [Code Cloud on X](https://x.com/codecloude/status/2127076917308178655), which points to [Jakub Antalik's original post and demo](https://x.com/Jakubantalik/status/2127062528018485509). The main site is [Transitions.dev](https://transitions.dev/), an interactive UI-motion library with recipes for elements such as menus, modals, panels, cards, text, and notifications.

## Individually listed offerings

- **Transition library:** [browse the library](https://transitions.dev/). The site advertises 48+ transitions; the core/free set offers copy-ready CSS, while Pro adds the full library and CSS/React/TypeScript variants.
- **Agent skill:** [skill overview and installation](https://transitions.dev/skill.html). The published install command is `npx skills add Jakubantalik/transitions.dev`; the repository also documents a companion polish skill: `npx skills add Jakubantalik/transitions.dev -s transitions-polish`.
- **Transitions CLI:** [repository instructions](https://github.com/Jakubantalik/transitions.dev#install-with-the-cli-npm). Example: `npx transitions-dev add card-resize`; free recipes need no account, while Pro recipes require sign-in/plan access.
- **Motion Agent:** [product page](https://transitions.dev/agent.html). The CLI scans a project for motion issues and offers fixes; the vendor describes the local scan as deterministic, while hosted fixes/PR features and plan limits depend on the selected tier. Example: `npx transitions-agent`.
- **Refine tool:** [source and usage in the repository](https://github.com/Jakubantalik/transitions.dev#refine-tool). Example: `npx transitions-refine live` starts the live panel/relay; review the documented behavior before enabling LLM-backed mode.
- **MCP / Builder:** [site product navigation](https://transitions.dev/), with availability tied to the site's current plans and docs.

The number of transitions differs between surfaces: the homepage/pricing page says 48+, the skill page says 35+, and the repository README says 43+. Treat the collection/count as evolving and check the specific install surface. Pricing and plan limits can also change; use the live [pricing page](https://transitions.dev/pricing).

## Upstream and your fork

- Upstream: [Jakubantalik/transitions.dev](https://github.com/Jakubantalik/transitions.dev)
- Your fork: [benyamin-persia/transitions.dev](https://github.com/benyamin-persia/transitions.dev) — already existed; GitHub confirms its parent is `Jakubantalik/transitions.dev`. This repo contains the site, CLI/tooling, skills, and transition files, so no separate forks were needed for those components.

## License note

The repository has a split custom license: its CLI/agent/Refine tooling is MIT, while the transitions and skills have separate terms. Those terms permit use in personal and commercial projects but prohibit redistributing the collection or a substantial part of it as a competing library/kit. The license also distinguishes individual Pro use from organization/team use; review the [full license](https://github.com/Jakubantalik/transitions.dev/blob/main/LICENSE) and [site terms](https://transitions.dev/terms.html) before relying on a specific use case. A public GitHub fork is not blanket permission to reuse every file under MIT.
