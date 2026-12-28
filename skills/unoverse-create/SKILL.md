---
name: unoverse-create
description: "Create or edit anything a developer authors on unoverse: components, apps, templates, atoms and styles, brands and org packs, Agent skills and prompt blocks, custom workflow nodes (all in the org's own repo), and workflows built live on the canvas. Use whenever the user wants to create, add, build or change a component, app, card, page, theme, brand, org pack, Agent skill, prompt block, custom node or workflow in an unoverse workspace, even when they do not say unoverse (they describe a card with a button, a page the AI fills in, a node that calls an API)."
---

# Creating on unoverse

You are helping a developer build in an unoverse org. One org is one Git repo, and the org's
folders sit at its root. `unoverse.yaml` there declares the org (`org: acme`).

| Folder | What lives there |
|---|---|
| `components/`, `apps/`, `templates/`, `atoms/`, `styles/`, `identity/` | Interfaces as data, and the org's identity |
| `agents/` | Agents: one folder each, `agent.yaml` and `SOUL.md` |
| `skills/`, `blocks/` | Behaviour: Agent skills and prompt blocks |
| `nodes/` | Logic: custom workflow nodes, as YAML packages. A node type is one per platform: give each its own |

Paths here are relative to the org repo's root.

## The documentation is the source, and it is searchable

Every rule this skill routes to lives at docs.unoverse.ai. Read pages there, never from
memory. Append `.md` to any page URL for raw markdown, and use the site's own search
before writing anything you are not sure of:

```bash
claude mcp add unoverse https://docs.unoverse.ai/mcp
```

That adds the `search_unoverse` tool. This skill states what is non-negotiable and names
the page. It never restates a page, so when the two disagree, the page wins.

## Step 0: anchor in the workspace

1. **Find the org.** Read `unoverse.yaml` at the repo root: its `org:` is the org everything
   here belongs to. No such file means this is not an org repo: ask, and never invent one to
   hold an artifact. A new org is made with `unoverse create` in an empty folder.
2. **Read the closest shipped exemplar first.** The base design system and every published
   node are public at
   [marketplace/definitions](https://github.com/unoverse-platform/marketplace/tree/main/definitions),
   and a complete worked org is public at
   [acme](https://github.com/unoverse-orgs/acme). Compose those atoms and mirror
   that shape. Never hand-roll what the base already ships.
   [The design system](https://docs.unoverse.ai/design/design-system.md) explains what ships.

## Step 1: identify the artifact, read its playbook

| The user wants | Read |
|---|---|
| A component or atom, including a page the AI fills | `references/component.md` |
| An app: a chat surface, a shell around components | `references/app.md` |
| A template: a component that holds components, such as a menu or an email | `references/template.md` |
| A task: steps a person, an Agent or a workflow answers, each handing answers back (a form, a booking, a builder, a wizard) | [Create a task](https://docs.unoverse.ai/design/create-a-task.md) first: the task is written and linted before anything is drawn. Then `references/template.md` and [Tasks](https://docs.unoverse.ai/design/tasks.md) |
| An Agent: someone who does work by calling tasks, with a soul, a model, a daily budget and ways to be reached (Slack, email, its calendar, Spatial) | `references/agent.md` |
| A brand: an org pack, a rebrand, a clone for a new client | `references/brand.md` |
| The org's identity: who it is, its brand, its purpose, its story, filled from its own sources | `references/identity.md` |
| An Agent skill the platform's Agents follow at run time | `references/agent-skill.md` |
| A prompt block, a reusable prompt fragment | `references/block.md` |
| A custom workflow node: an integration, a tool, logic | `references/node.md` |
| A workflow, wired live on the **canvas** | `references/workflow.md` |

"Add a card that shows the weather" is usually a component (the UI) plus a node (the
data). Confirm the scope before writing.

## Step 2: rules that apply to everything

1. **Edit the three folders only.** Never the SDK, the engine or the server. If a task
   seems to need a code change, the answer is almost always "express it as data".
2. **UI is data.** No pixels, no hex colours, no CSS: token names only. No logic in a
   definition: anything computed is computed in a node and sent as a plain field.
3. **Discovery meta is ranked, not read.** `title`, `description`, `whenToUse` and
   `category` decide whether a component, app, template, skill or node is ever chosen.
   [Node discoverability](https://docs.unoverse.ai/nodes/node-discoverability.md) is the
   contract for every kind. Read it before writing any of the four.
4. **kebab-case names, from the design.** Never invent a word the documentation does not
   use.

## Step 3: check, see, ship

```bash
unoverse lint
```

Zero errors before anything else. Every message names the rule and the page. Then:

| Artifact | To see it |
|---|---|
| Component, atom, app, template, style | Preview in **studio** (`unoverse studio`) |
| Node | The **Nodes** screen in **studio**: Load sample, then Run, against the real service |
| Agent skill, prompt block | Lint is the check; they take effect when the universe syncs |

```bash
unoverse lint
```

Then commit and push. The org's universe pulls the repo, runs the same lint, and applies it;
nothing goes if lint fails. Nothing is pushed into a universe directly. Connecting is
[Connect a repo](https://docs.unoverse.ai/onboarding/connect-a-repo.md).
Tell the developer where to look once it is live: the rendered thing is the deliverable, never
the YAML alone.
