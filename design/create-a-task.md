---
sidebarTitle: "Create a task"
title: "Create a task"
---

Start from the task, never from the screen. A task says what is to be finished, who takes part,
the steps in order and what each step hands back. Once that is written and checked, the screen
is one view per step, and each view already knows what it must show and collect.

**Ask one question first: does it hand something back when the person is done?**

| | Example | Write it as |
| --- | --- | --- |
| **Yes**: it has a finish line | Book a visit, apply, pay, renew, block a card | A task, on this page |
| **No**: it only shows | A comparison, a map, a price card, a summary | A component filled with data ([Components](/design/components)) |

For a task with a finish line, work in this order. Each part is checked before the next is
started.

| # | Part | You write | Checked by |
| --- | --- | --- | --- |
| 1 | **The task** | Who takes part, the answers, the steps. No drawing | `unoverse lint` |
| 2 | **The records** | What the task reads and what it makes | The list, read against the steps |
| 3 | **The views** | One view per step | **studio**, step by step |
| 4 | **Load it** | Nothing more. The task is loaded and it runs | One real run |

What a task is, and what every task gets from MCP, is on [Tasks](/design/tasks). This page is
how to write one.

## 1. Write the task

Answer four questions in plain words before any file:

| Question | Becomes |
| --- | --- |
| What finishes it? | The last step, and the answers the task hands back |
| Who takes part? | `participants` |
| What are the steps, in order? | `states`, and the steps inside |
| What does each step hand back? | `outputs`, and `asks` on each step |

**One task, one thing.** A task that books a visit books a visit. Paying for it, or changing
it, is its own task, started after this one.

Then write the envelope. This one books a visit: the customer says what it is for and the day,
a free time is found, and they confirm it.

```yaml templates/book-visit/book-visit.yaml
unoverse: "1.0"
type: template
name: book-visit

# THE ANSWERS, declared once. Every step shares them and asks only its own.
outputs:
  reason:    { type: string, minLength: 1, description: What the visit is for, in the customer's own words. }
  day:       { type: string, description: The day the customer wants, as YYYY-MM-DD. }
  slot:      { type: string, description: The free time found on that day, as the customer reads it. Handed back by the service. }
  confirmed: { type: boolean, description: Book this time. }

# WHAT A STEP SHOWS that the person did not type on it. Same names as the answers, so what is held fills them.
props:
  reason: { type: string, input: true, description: What the visit is for., preview: A yearly check }
  day:    { type: string, input: true, description: The day asked for., preview: "2027-01-14" }
  slot:   { type: string, input: true, description: The free time found., preview: "Thursday 14 January, 10:30" }

# THE STEPS, in order. Each says who it is for and what it hands back.
states:
  visit:
    layout: layouts/visit
    states:
      details:
        for: person
        title: Choose a day
        description: Start with the day that suits you.
        callToAction: Find a time
        layout: layouts/step-details
        asks: [reason, day]
      find:
        for: service                  # another system answers: the calls in findtime.yaml
        title: Finding you a time
        description: This takes a moment.
        layout: layouts/step-find
        asks: [slot]
      confirm:
        for: person
        title: Book this time?
        description: Nothing is booked until you say yes.
        layout: layouts/step-confirm
        asks: [confirmed]
        otherwise: details      # a no empties the answers from details on, and starts there again
```

The words a task uses:

| Word | Says |
| --- | --- |
| `participants` | Who takes part, each a name and what it is: `person`, an Agent by its address (`unoverse://agents/<org>/<name>`),  |
| `outputs` | Every answer the task holds, declared once. Give each a `type`, an `enum` when the options are fixed, and a `description`: that is what a person, a host's form or a model answers |
| `required` | On an answer: `required: false` makes it optional. Left out, the answer is required ([Required and optional answers](#required-and-optional-answers)) |
| `options` | On an answer: the task's own list it is picked from, by the list's name in `outputs`, for choices found while the task runs (the free times, the matching products). The list is `type: array`, each thing an `id` and a `label`; the answer is `type: string` and holds the `id` of the one picked |
| `for` | The one participant a step is for. A task with one person and no one else may write `for: person` and declare no participants. `for: service` is a step another system answers ([A step that calls a service](#a-step-that-calls-a-service)) |
| `title` | Optional. What the person is doing, read at the top of the step. Left out, the step's own name stands in its place |
| `description` | Optional. One short sentence under the title |
| `callToAction` | Optional. The words on the step's button, for a step a person answers. Left out, the button says "Continue" |
| `asks` | The answers this step hands back, by their names in `outputs` |
| `otherwise` | The earlier step to go back to when this step's yes-or-no answer is a no. The answers from that step up to this one are emptied; everything before is kept |
| `skill` | For an Agent's step: the skill it follows, `skill: skills/<name>` ([Tasks: a step carries its skill](/design/tasks#a-step-carries-its-skill)) |

**A choice found while the task runs.** A fixed choice is an `enum`. A choice among things the
service or an Agent finds is `options`: it hands back the list, and the next step picks from it.

```yaml
outputs:
  times: { type: array,  description: "The free times: each an id and a label." }
  slot:  { type: string, options: times, description: The time picked. }
```

The screen draws one row for each thing in the list, and a press picks it. A voice, a host's own
form and a model are given the same choices, because the step is handed out through MCP with them
as its allowed answers; an answer that is none of them is not taken.

The answer holds the `id`. Wherever a later screen prints the answer, it prints the label: the
words travel with the choices in MCP's own form, so nothing extra is written in the task.

**A starting value from the person's profile.** An answer can start from a fact the org keeps
about the person. Name the fact as the answer's `default`:

```yaml
outputs:
  ownerEmail:
    type: string
    title: Email
    default: "{{profile.email}}"
    description: Where the confirmation is sent.
```

The step opens with the person's own value in the box. They change it or leave it, and only what
they submit becomes the task's answer. Nothing is copied into the task before that, and a task gets
only the facts it names.

| Rule | Why |
|---|---|
| One fact, the whole value: `"{{profile.<fact>}}"` | The lint refuses a sentence built around it |
| `name`, `email`, `role`, `company` are Signal's record of the person | The org's own record of them, the same one its Agent knows them by |
| Any other fact is a key in the org's profile list | A fact the list does not hold leaves the box empty |
| Only the signed-in person's own | The person the platform signed in for this task, never one a caller names. A guest gets an empty box and types |
| An answer that is words | A yes or no is only ever the person's, so it is never proposed |
| A fact in the org's list is saved back when the task finishes | What the person submitted becomes the fact's value, so the next task starts from it. Nothing is saved from a task that is not finished |
| Who the person is is never written | `name`, `email`, `role` and `company` are only read. A task cannot change Signal's record of a person |

It travels as MCP's own starting value for a field (`default`), so a screen, a voice or an Agent
showing the step all start from the same value.

### Required and optional answers

Every answer is required. To make one optional, say so on the answer:

```yaml
outputs:
  plate:  { type: string, description: The car's plate. }                    # required
  notes:  { type: string, required: false, description: Anything to add. }   # optional
```

Nothing else is written. It is the same for every kind of answer, on every task:

| | Required (the default) | `required: false` |
| --- | --- | --- |
| On the screen | A `*` beside the answer's name: a text box, a number, a drop-down, and the name over a set of chips. The step's button is dimmed and cannot be pressed until every required answer on the step is given | No mark, and the button does not wait for it |
| The task | Does not pass the step while the answer is empty: it asks the same step again | Passes the step with the answer left empty |
| A voice, a host's own form, a model | The answer is in the step's `required` list, MCP's own | It is left out of that list |

It travels in MCP's own form: the step's question lists its required answers
(`requestedSchema.required`), so whatever shows the step knows which ones it needs.

**A short choice is chips.** An answer with an `enum` of up to eight options is drawn with every
option on the screen, each a chip to press, the chosen one ticked. A longer set is a drop-down.

**What a step shows sits on one card.** A step an Agent answers shows each answer as
it is found, its name small and the answer large, all on one card, with a loading ghost where an
answer has not arrived.

**A yes or no shows what it agrees to.** A step drawn for you that asks one yes or no shows, on the
same card over its two buttons, the answers a no would empty: those of the steps from the one named in `otherwise`
up to it, or of the step before it when there is no `otherwise`. The yes button says the step's
`callToAction`.

**The words a person reads.** Write a `title` and a `description` on every step a person sees, and
a `callToAction` on every step a person answers. They are optional, and a task without them still
runs, but a step's name is written for the task (`details`) and a person reads the title.

| | Rule | Good | Not |
|---|---|---|---|
| `title` | What this one step is for, in the person's words. Never the task's own title again: that names the whole job and is already shown over the task, so a step that repeats it says nothing. Six words at most, no full stop | Choose a day | Book your visit (the task's name); Which details do you have? |
| `description` | One short sentence, twelve words at most: what to do now, or what they get. Never how the task works | Start with the day that suits you. | Your answers decide which times the next step shows. |
| `callToAction` | A verb and what happens. Three words at most | Find a time | Continue |

For all three: write to the person as "you", never as "we" (no "we", "we're", "we'll", "our"); each step's words make sense with no other step in
mind; name the thing itself, never the task's own word for it ("see what's left" tells a customer
nothing: left of what?). Write them once, when you write the task: they are saved in the step and
shown as written. The title and description are drawn by the design system's `heading` component,
and its two fields carry this same brief: read them there before you write. `unoverse lint`
refuses a title, description or button over its length, and a title that ends in a full stop.

**A template or a component.** A task with more than one part to its screen is a template. A
task that only asks a person and hands
the answers back to whoever opened it may be a component
([Components: a component that asks](/design/components#a-component-that-asks)).

**Never rebuild what MCP gives.** Saving, picking up later, "Step 2 of 3", cancel, expiry and
the pause for a person's answer come with every task. None of them is a step
([Tasks: what every task gets from MCP](/design/tasks#what-every-task-gets-from-mcp)).

Check it before drawing anything:

```bash
unoverse lint
```

The lint refuses:

- a step for someone the task does not name
- an answer in `asks` that `outputs` does not declare
- an `otherwise` that is not an earlier step, or a step with one that asks no yes-or-no answer
- a skill the org does not have

## 2. Name the records

List what the task reads and what it makes, each as a kind of record: here, the free times it
reads and the visit it makes. Read the list against the steps:

- Every answer a person is not asked for has a source: a record, a service or an Agent.
- Nothing about one product, place or person is written into the task. It arrives as data, in a
  prop.

A kind of record the org does not have yet goes in the org's `objects/` folder first. Each
view is then drawn against real fields.

## 3. Draw one view per step

**A step with no `layout` is drawn for you.** The design system's rules write its view from what
the task already says: the step's `title` and `description` at the top, one field for each answer
by its kind (a text box, a number, a choice, a yes or no as two buttons), and a button that says
the step's `callToAction`. A step an Agent answers shows each answer as it is found,
and a loading placeholder until then. So start with no layouts, look at the task in **studio**,
and write a layout only for a step the rules do not draw the way it needs.

A layout you write shows what the step needs and collects only the answers the step asks for.

<CodeGroup>

```yaml layouts/visit.yaml
# THE SHELL every step draws in: one Switch on the step, one case per step.
type: Box
style: { direction: column, gap: "4", width: full, padding: "5" }
children:
  - type: Switch
    on: state
    cases:
      details: { $include: layouts/step-details }
      find:    { $include: layouts/step-find }
      confirm: { $include: layouts/step-confirm }
      default: { $include: layouts/step-details }
```

```yaml layouts/step-details.yaml
# DETAILS (for: person). Writes `reason` and `day`, then hands them back.
type: Box
style: { direction: column, gap: "4", width: full }
children:
  - type: Ref
    ref: form-text
    props: { value: reason }
    with: { label: What is the visit for?, placeholder: "For example: a yearly check" }
  - type: Ref
    ref: form-date
    props: { value: day }
    with: { label: Which day? }
  - type: Ref
    ref: button
    with: { label: Find a time }
    action: { type: submit }
```

```yaml layouts/step-find.yaml
# FIND (for: service). Nobody is asked: the task's own calls hand back `slot`.
type: Text
value: Finding a free time on that day.
style: { font: body.md, color: text.secondary }
```

```yaml layouts/step-confirm.yaml
# CONFIRM (for: person). Shows what is held, and writes `confirmed`: yes books, no goes back.
type: Box
style: { direction: column, gap: "4", width: full }
children:
  - type: Ref
    ref: detail-row
    props: { value: reason }
    with: { label: Visit }
  - type: Ref
    ref: detail-row
    props: { value: slot }
    with: { label: Time }
    style: { borderBottom: none }
  - type: Ref
    ref: button
    with: { label: Book this time }
    action:
      type: setValue
      values: [ { key: confirmed, value: true } ]
      then: { type: submit }
  - type: Ref
    ref: outline-button
    with: { label: Choose another day }
    action:
      type: setValue
      values: [ { key: confirmed, value: false } ]
      then: { type: submit }
```

</CodeGroup>

The rules for a view:

| Rule | Why |
| --- | --- |
| A field writes an answer by its name: `props: { value: <answer> }` on a form atom | The step asks for what its layout writes |
| A person's step ends in a button whose action is, or ends in, `type: submit` | The submit hands the step's answers back, and the task hands out the next step |
| A view need not move the step | Once a step's answers are held the task hands out the next one, so the screen, a voice and an Agent agree where it is |
| A step for a service or an Agent has no button | Nobody presses anything: the service or the Agent answers |
| What a step shows but did not collect is a prop of the same name, with a `preview` | **studio** draws every step finished, and the held answer fills it at run time |
| Use the design system's parts | The form atoms, the buttons and the rows already exist ([Design system](/design/design-system)) |

Open the task in **studio** and walk every step at several widths.

## 4. Load it

**A task is loaded, and it runs. That is all.** Nothing is built around a task to make it work:
no lane, no gates, no nodes that answer its steps. Every step is the task's own: a person's step
reaches the person as a form, and an Agent's step is handed to the Agent, which follows the step's
skill and hands the answers back.

The manifest carries the discovery meta, so the task can be found:

```yaml templates/book-visit/manifest.yaml
title: Book a visit
description: Books one visit. The customer says what it is for and the day, a free time is found, and they confirm it.
whenToUse: >-
  Book a visit. I need an appointment, can I come in on Thursday, find me a time, book me in.
  It books one visit at one time.
category: Input
version: 0.1.0
```

**Its icon and its image.** Two more lines, both optional, give the task its own picture:

```yaml templates/book-visit/manifest.yaml
icon: calendar
image: assets/book-visit.jpg
```

| Line | You write | Checked by the lint |
|---|---|---|
| `icon` | One name from the design system's icons ([Styles and tokens](/design/styles-and-tokens)) | A name the design system does not hold is refused |
| `image` | One picture: the org's own file, `assets/<file>`, or an `https` link | Anything else is refused |

A task that is put down with its ✕ stands in the conversation as one row: its image, or its icon
when it has no image, then its title. Pressing the row opens the task again where it was. A task
with neither line wears the default icon of the template rules (`step_frame.closedIcon`). How the
row looks is those rules', never the task's.

`whenToUse` is what an Agent finds the task by. Three rules, in order
([Node discoverability](/nodes/node-discoverability)):

1. Open with the request, three or four ways, short and in the first person.
2. Then one property, stated as what the task is: "It books one visit at one time."
3. Nothing else. No steps and no list of what it is not for: every job named in the text pulls
   messages about that job towards the task.

| Loaded by | How |
| --- | --- |
| An Agent | It calls the task by its address, as an MCP tool ([Tasks: how it is loaded](/design/tasks#how-it-is-loaded)) |
| A canvas | One node, the Task Runner, set to the task's address. Nothing else is wired to it for the task's sake ([Tasks: run by a node](/design/tasks#run-by-a-node)) |
| A page | A mark where the task goes ([Tasks: loaded by a page](/design/tasks#loaded-by-a-page)) |

**Never write the steps a second time.** Nothing outside the task names its steps, works out
which step it is on, keeps its answers or decides when it is finished. A gate that reads the step,
or a box that answers one, is a copy of the task, and the two will disagree.

## A step that calls a service

A step that needs another system (look up a record, find free times, make a booking) is
`for: service`. Nobody is asked: not the person, and not an Agent. The task runs the step's calls
itself, keeps the answers the step asks for, and goes on to the next step.

```yaml
find:
  for: service
  title: "Finding free times"
  asks: [times, centre]
```

The calls are a file in the task's own folder, named in its `manifest.yaml` for that step
([Lifecycle hooks: your own calls](/design/lifecycle-hooks#your-own-calls)):

<CodeGroup>

```yaml manifest.yaml
lifecycle:
  - { phase: onEnterView, layouts: [ find ], handler: findTimes }
```

```yaml findtimes.yaml
# SAMPLE: no booking service is connected yet.
calls: []

returns: >-
  return {
    centre: 'Example centre',
    times: [ { id: 'demo-1', label: 'Tuesday 5 January, 09:00' } ]
  }
```

</CodeGroup>

**Start with a sample, then swap in the real call.** `calls: []` with fixed values in `returns`
is a stand-in that needs no service. When the service exists, write the call in `calls`, with its
host in `allowedHosts` and its key named in `credentials`; the key is entered once on the canvas
and never written in a file. The step, its screen and its answers stay as they are.

`returns` hands back the step's answers by their names in `outputs`. Anything else it returns is
left out. A step whose calls hand back nothing is not passed: the task says its service did not
answer.

| The step needs | Write |
| --- | --- |
| Another system: a lookup, a booking, a payment | `for: service` |
| Judgement: reading, writing, deciding what to say | `for: agent`, with a `skill` |
| The person's own answer | `for: person` |

An Agent is never given a step only to read out fixed values or to make one plain call.

The task is done when one real run goes from the first step to the last and hands back its
answers. Open what it handed back and read it.

**The band over a task is the org's own.** The design system draws no header on a task. An org
that wants one (its logo, the task's title in its colour) makes it as a component of its own and
names it once in its own rules, `rules/template.yaml`:

```yaml
step_header: { component: task-band, title: title }
```

Every task of that org drawn for you then stands under it, and the band is handed the task's own
`title`. `title` here names the prop of the component that takes it.

## One state, and it is the task's

A task has one state: the answers it holds and the step it is on, kept in its run. Nothing else
keeps a copy. A screen, a voice and an Agent all read that state and change it the
same way, through MCP: an answer goes in with `tasks/update`, and whoever follows the task
(`subscriptions/listen`) is sent the whole task again when it changes (`notifications/tasks`). So a
time picked by voice shows on the screen at once, and a press on the screen is heard by the voice.
A view you write, and a view drawn for you, only draw that state. Never hold an answer anywhere
else to make two places agree. [Tasks: one state](/design/tasks#one-state) has the whole of it.

## Done means

- `unoverse lint` passes with no warning on the task
- Every step says who it is for and what it asks
- Every answer has a type and a description, and a source
- Every step a person sees has a `title` and a `description`
- Every step is drawn in **studio**, by the rules or by its own layout
- The task was loaded with nothing built around it, and one real run finished

## Related

- [Tasks](/design/tasks): what a task is, how it is loaded, its one state, what MCP gives it.
- [Templates](/design/templates) and [Components](/design/components): the files a task is written in.
- [State](/design/state): states, steps and where each is drawn.
- [Validate and ship](/design/validate-and-ship): lint, **studio**, and how work reaches a universe.
