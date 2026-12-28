---
sidebarTitle: "Validate and ship"
title: "Validate and ship"
---

Publish your work by pushing it to your org repo, and nothing broken reaches a universe.
What lands is live in every canvas at once.

## Ship

Every universe pulls your org's Git repo. Design assets never deploy through the core
platform, and nothing is pushed into a universe.

1. **Preview in mock.** Exercise every state from the prop defaults and the state picker.
2. **Preview in live.** Stream real data through it and watch the stream log stay clean.
   The preview runs the production path, so this is the release test ([studio](/design/studio)).
3. **Publish.** Lint your org repo, then commit and push.

```bash
unoverse lint
git push
```

A pull request runs the same lint as a check. A universe connected to the repo picks up the push by
webhook within seconds, by polling within five minutes, or with **Sync now**.
[Connect a repo](/onboarding/connect-a-repo) covers connecting a universe on the org page's
**Source** tab.

A change is live when the universe's sync applies the commit. The org's **Source** tab shows
each commit in its History.

Edits to something already published apply live. Anything brand new has to be published
before a workflow can use it.

## What the lint checks

The pull-request check and the universe's sync both run the lint first and stop on any error,
so nothing broken reaches a universe.

| Level | Means |
|---|---|
| Error | Blocks the publish |
| Warning | A judgment call, such as a slot that selects nothing in particular |
| Hint | A nicety worth doing |

**Every message cites the page that owns the rule**, so there is nothing here to memorise.
The rules themselves are taught where you use them:

| If the lint complains about | Read |
|---|---|
| Raw values, style keys, invented scale steps | [Styles and tokens](/design/styles-and-tokens) |
| A bare `Button`, `Input` or `Select` | [The design system](/design/design-system) |
| An unknown primitive, or an illegal condition | [Essentials](/design/essentials) |
| Props, `values:`, or a self-guarding `Switch` | [Components](/design/components) |
| A state tree, or a layout path that does not resolve | [State](/design/state) |
| Discovery meta, or a slot that selects too broadly | [Apps](/design/apps) |
| An identity answer longer than its limit, a list with too many entries, or an entry with a field its list does not have | [Identity](/design/identity) |

[Reference](/reference/overview) is the generated field list behind all of it.

## Caught as you type

Your editor checks every definition before the lint ever runs, against
[unoverse.schema.json](https://docs.unoverse.ai/schemas/design/unoverse.schema.json). The
check is structural, with no false positives. It flags a missing envelope field, an unknown
primitive, a broken `Switch` or `Each`, and any condition beyond `eq`, `ne`, `in` and truthy.

Manifests are checked against
[manifest.schema.json](https://docs.unoverse.ai/schemas/design/manifest.schema.json), and
Agents against [agent.schema.json](https://docs.unoverse.ai/schemas/design/agent.schema.json).

`unoverse create` maps all three in the org repo's `.vscode/settings.json`, and the YAML
extension applies them. [Quick start](/design/quick-start) shows the mapping, for a repo made
before it existed. Without it you meet these mistakes at publish rather than at the keystroke.

## What only you can judge

No linter decides these. Audit every artifact against them before calling it done.

**Structure**

- [ ] Structure is earned: flat if it can be, with folders only when the shape demands them
- [ ] Few shallow discriminants rather than boolean soup, and same-shape states collapsed
      into one data-driven state

**Data**

- [ ] Every `bind` has a prop or key with a default, and the defaults are realistic content
- [ ] Derived values are computed in the workflow and arrive as plain fields

**State** ([State](/design/state))

- [ ] Reactions are name-matches on the public state, and `setAppValue` writes chrome keys
      only
- [ ] Locked state is projected rather than simulated: lifecycle flags, `callState`, host
      chrome

**Templates and apps** ([Templates](/design/templates) · [Apps](/design/apps))

- [ ] No component is named in a directed part, and no component-type rules sit in a slot
- [ ] A component owns its own size and states, and the app owns only the framing
- [ ] `whenToUse` is outcome-first, in the words a user would say

**Style** ([Styles and tokens](/design/styles-and-tokens))

- [ ] Semantic tokens only, with no invented component-named tokens

## Next steps

<Card title="Troubleshooting" icon="wrench" href="/design/troubleshooting" horizontal>
Symptom, cause and fix for the mistakes that recur.
</Card>

<Card title="Reference" icon="book-marked" href="/reference/overview" horizontal>
Every field the lint checks, generated from the schemas.
</Card>
