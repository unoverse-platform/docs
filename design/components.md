---
sidebarTitle: "Components"
title: "Components"
---

A component presents one thing: a card showing a product, a form, a chart. A template
holds components, and both are streamed into an app, which opens the place each one's
external state names.

Folders, manifests and the toolchain work the same way for every artifact, and
[Essentials](/design/essentials) covers them. This page is what makes a component a
component.

## The anatomy

A complete component in four files: a product card that shows as a compact tile, and
opens into a full page.

<CodeGroup>

```yaml product-card.yaml
unoverse: "1.0"
type: component
name: product-card
category: Commerce
props:
  title:
    type: string
    input: true
    description: The product's name.
    default: Trail Runner
  price:
    type: string
    input: true
    description: The price, as the shop prints it.
    default: £89
  description:
    type: string
    input: true
    description: What the product is, in one or two sentences.
    default: Lightweight, and ready for any terrain.
  primaryImage:
    type: string
    input: true
    description: The product's main photo.
    default: /samples/shoe.jpg
states:
  grid:
    layout: layouts/grid
  page:
    layout: layouts/page
```

```yaml layouts/grid.yaml
# The whole tile is the control that opens the page.
type: Button
action:
  type: setValue
  values:
    - key: state
      value: page
style:
  width: full
  direction: column
  background: surface.base
  border: subtle
  radius: lg
  overflow: hidden
  cursor: pointer
  textAlign: start
children:
  - type: Image
    bind:
      src: primaryImage
      alt: title
    style:
      width: full
      height: "50"
      fit: cover
  - type: Box
    style:
      direction: column
      gap: "2"
      padding: "5"
    children:
      - type: Text
        bind:
          value: title
        style:
          font: headline.sm
          color: text.primary
      - type: Text
        bind:
          value: price
        style:
          font: title
          color: text.primary
```

```yaml layouts/page.yaml
type: Box
style:
  direction: column
  gap: "4"
  padding: "6"
  background: surface.base
children:
  - type: Button
    action:
      type: setValue
      values:
        - key: state
          value: grid
    style:
      align: start
      cursor: pointer
    children:
      - type: Text
        value: Back
        style:
          font: button
          color: action.primary
  - type: Image
    bind:
      src: primaryImage
      alt: title
    style:
      width: full
      radius: lg
  - type: Text
    bind:
      value: title
    style:
      font: headline.lg
      color: text.primary
  - type: Text
    bind:
      value: description
    style:
      font: body.md
      color: text.secondary
```

```yaml manifest.yaml
title: Product card
category: Commerce
description: A product with its image, price and description.
whenToUse: Show one product, or a set the guest is browsing.
```

</CodeGroup>

Four things in those files carry the whole model:

- **The envelope declares the faces.** `grid` and `page` are the two states this card can
  be in. The first declared is where it arrives.
- **Every state names its layout.** `layout: layouts/grid` is a path, so nothing is
  assumed from the state's name.
- **The card opens itself.** The tile is a `Button` whose action writes `state: page` into
  the card's own data, and the page writes it back. Each state may name its `place:`,
  so the card moves from the rail to the main panel and back.
- **Prop defaults are the preview.** **studio** draws the card from them before any
  workflow exists, so write realistic content.

A component that draws one thing needs none of this. One file with a `root:` tree, no
states and no manifest, is a complete component.

**Two tiers.** Your components live in `components/` at the root of your org repo and
belong to that org alone. Two orgs may each have a component of the same name, because the
org is part of what an item is. The design system's are shared by every org. Yours may reference a design-system
component, never the reverse, and may never take a design-system name. Both are lint
errors.

## Where each thing lives

Everything a component shows has exactly one home, and the lint rejects anything in the
wrong one:

| What it is | Where it goes |
|---|---|
| Static content: copy, option lists, images | Hardcoded in the layout |
| Starting values of keys the component writes, such as `step` | The `values:` block, scalars only |
| Data a workflow streams in, or a model fills | `props`, marked `input: true` |
| A value the component owns, never filled from outside | `props`, marked `input: false` |
| A body: a document the model composes | A prop typed `unoverse-markdown`, marked `input: true` |

Declare in `props` every field the outside can fill, and mark each one `input: true`: those
are the fields on the component's tool. A prop marked `input: false` keeps its default and is
never on the tool. A
prop typed `unoverse-markdown` is a body: the platform compiles the document's typed
components onto that field, from the atoms in the markdown category, so the prop's
description is the whole instruction for the body. Any prop can take the type,
whatever fills it. Bind it to a Markdown primitive by name. An
array, an object or a URL in `values:` is the tell for a mistake. That is content to
hardcode, or data to declare as a prop. Anything computed is computed in the workflow and
arrives as a plain field.

**Prop names are the data contract.** Source data fills a component by name, with no
mapping layer. A `bind` whose name the source does not carry renders the preview default
instead. That failure is quiet and specific: the title streams in while the image and
tagline stay on their mocks. Rename the prop to match the source field, and never add
glue.

A component fed by your content binds to a fixed set of field names.
[Interface data](/design/interface-data) lists them, and names which of them arrive with
the delivery and which are fetched when a detail state opens.

A component can also fetch its own data at a declared moment, such as a page hydrating
when it opens. [Lifecycle hooks](/design/lifecycle-hooks) is the one code carve-out.

## States

A component with more than one arrangement declares a state tree. External states sit at
the top level, and internal steps nest inside them:

```yaml
states:
  grid:
    layout: layouts/grid
  page:
    layout: layouts/page
    states:                 # its steps; the first is where it starts
      detail:
        layout: layouts/page-detail
      apply:
        layout: layouts/page-apply
```

A step is a state, so it carries no second name. The page's button that moves on writes
`key: state, value: apply`, exactly as the tile writes `key: state, value: page`.

Two decisions are yours. **Which states are external**, since those are all the app
ever sees. And **what to call them**: `grid` for
the compact face and `page` for the full detail face are the standard names, so a card
using them matches any template, in any org, with no mapping.

One question settles the first decision:

> **If the screen must rearrange to show it, make it external. If nothing would move, nest it.**

The same product is a compact tile in `grid` and a full page in `page`. Both move the
screen, so both are external. Stepping from detail to apply inside that page moves nothing,
so it nests.

[State](/design/state) is the full model: what writes a state, how everything else reacts,
and how to model a tree well.

## Describing a field

Describe what a field is on its prop, the same way you would document any parameter. The
prop is the field's whole contract: what it is, whether the outside fills it, and its limits.

```yaml
props:
  headline:
    type: string
    input: true
    description: Name the day in the guest's own words, never a generic label.
    maxLength: 60
    default: A day on the island
```

`input` decides who fills it. `input: true` puts the field on the component's tool, so an
Agent or a workflow writes it. `input: false` keeps it the component's own, drawn from its
`default`. That is the only switch: there is no separate writer role and nothing on the
layout grants it.

Two things come from writing that description well:

- **Any Agent using the component knows what belongs in the field.**
- **unoverse can fill the field for you.** An Agent writes the content from your
  description, drawing on search results rather than inventing anything.

Constraints sit beside the description. Text takes `maxLength`. A list says the count it
should hold, and describes its items the same way:

```yaml
props:
  highlights:
    type: array
    input: true
    description: The three moments this guest will remember.
    minItems: 3
    maxItems: 3
    items:
      title:
        type: string
        description: The moment, in five words or fewer.
```

The platform compiles every prop into the component's tool schema, so there is no prompt
to maintain anywhere. Change a description or a count, and behaviour changes on the next
render.

## How an Agent finds it

Your `manifest.yaml` carries the four fields that decide whether this is ever chosen:
`title`, `description`, `whenToUse` and `category`. The rules are identical for every kind,
they are enforced by the deploy lint, and
[Node discoverability](/nodes/node-discoverability) is the contract.

## A component that asks

A form or wizard that hands answers back to the Agent needs two things, and nothing else:

```yaml
# finder.yaml
outputs:                       # the answers, by name: what the Agent gets back
  subject:
    type: string
    enum: [ law, finance, technology ]
  studyMode:
    type: string
    enum: [ online, in-centre ]
```

```yaml
# the last step's button
action:
  type: setValue
  values:
    - key: studyMode
      value: "{{value}}"
  then:
    type: submit               # hand the answers back
```

The platform does the rest. When an Agent calls the component, it waits; the component's
`submit` sends back exactly the `outputs` keys from its own data, and the Agent carries on with
them. The component then steps aside to its card in the conversation, where the person can
reopen it. A ✕ that should stop the
question writes `type: cancel`, and the Agent hears that the person cancelled.

Steps, tabs and states in between answer nothing. Only `submit` and `cancel` do.

`outputs` is declared once and every step shares it. Each step asks for only the answers its
own layout writes, so give every answer its `type`, an `enum` when it has a fixed set of
options, and a `description`: that is the schema a person, a host's form or a model answers
on that step ([Tasks: a step asks only its own answers](/design/tasks)). This is native
MCP [elicitation](https://modelcontextprotocol.io/specification/latest/client/elicitation), so a
host like ChatGPT shows its own form from the same `outputs`.

## Next steps

<Card title="State" icon="workflow" href="/design/state" horizontal>
The full reaction contract between a component and whatever holds it.
</Card>

<Card title="manifest.yaml" icon="book-marked" href="/reference/manifest" horizontal>
Every field a component can declare, with its type.
</Card>
