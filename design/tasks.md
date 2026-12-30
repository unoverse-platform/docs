---
sidebarTitle: "Tasks"
title: "Tasks"
---

Everything is a task: a form someone fills, a deck they go through, a micro-app with steps, a
workflow, a pipeline. A component, a template, an app, a workflow's Task Start or a pipeline IS
the task. There is no separate task file: each keeps its own manifest (or, for a workflow, its
Task Start) as the single home of what it is for. Every task is an MCP task
(`docs/mcp/MCP_TASKS.md`).

**The switch makes it a task.** Every asset with a manifest carries an Available switch on
its own lane in Studio. Switched on, it is offered to every canvas in the org and lands on
the map in the `task` category. Nothing is written twice: the task reads its title,
description and selection text from the asset's own manifest.

**A task is named by one URI**, everywhere: on the map, in the task table, in every hand-off,
on MCP. `unoverse://tasks/unoverse/about-you` is the about-you task, whatever it is built from;
written short, `unoverse/about-you`. The URI is an address, not a file: it points at the asset
that is the task (`docs/mcp/MCP_TASKS.md` § 2a, ruled 2026-10-10).

## Every task has the same shape

A presentation, an application form and a chooser are built the same way. Four things make
a task, whatever it is for:

| Part | What it is | Where it lives |
|---|---|---|
| **Steps** | The state tree: external states, with the steps nested inside them as internal state | `<name>.yaml`, `states:` |
| **Props** | What is on each step. `input: true` means an Agent or a workflow fills it; `input: false` means it is drawn from its `default` | On the component, or on the parts a template holds |
| **Input** | The workflow or pipeline that works it | The meta: `binding: { workflow, trigger }` or `binding: { pipeline }` on a template or an app manifest (a component's manifest names none: a task that a workflow works is a template); for a workflow task, its own Task Start (the Input Trigger: name, input schema, result from) |
| **Output** | What it hands back, when it hands anything back | `outputs:` on the envelope, sent by a button whose action ends in `type: submit` |

Every task also carries the same discovery meta: `title`, `description` and `whenToUse`. It may
carry its own picture too, an `icon` and an `image`, both optional
([Create a task](/design/create-a-task)).

To write one, start from the task and draw it last: [Create a task](/design/create-a-task).

**The skill is the only thing that changes.** An Agent presenting a deck and an Agent taking
a person through a form are handed the same thing: the step on screen and its props. The
presenter's skill says what is on them; the application's skill asks for each `input: true`
prop still empty. Nothing about the task itself says which it is.

**A workflow or a pipeline is a task that runs its own steps.** It is loaded the same ways
and takes the standard input (its Task Start's schema). Its steps are the nodes of its
workflow: nobody else fills or moves them, and it reports its progress node by node on its
card. It finishes as every task does, handing back its output. Its run is its state: it is
not saved to the task table, so it cannot yet be picked up again after a restart
(`docs/mcp/MCP_TASKS.md` step 11).

**"Agent" no longer names a task.** Until 2026-10-10 an Agent file (`agents/*.yaml`) listed a
workflow on the map. That job is Task Start's now, and "Agent" means someone who calls tasks:
a role with instructions, ways to be reached and woken, memory, and the tasks it may call
(PROPOSED, the coming Agents design).

## Where it shows

A task shows wherever it is needed, and it is the same task in each place:

| Where | How it gets there |
|---|---|
| **A web page** | Served in the page's context: the page marks where it goes and unoverse draws it there ([Loaded by a page](#loaded-by-a-page)) |
| **An app** | One of the app's parts |
| **The unoverse experience** (chat, voice, the screen) | Found by a Spatial search and presented by an Agent |

## How it is loaded

| Loaded | From | Starts |
|---|---|---|
| **From Spatial** | An Agent finds it and opens it as an MCP tool | Where the person left it, else its first step |
| **By URI** | A page, or a node's config (`unoverse://templates/<org>/<name>`) | Where the person left it, else its first step |
| **By id** | An attempt already started, read back from the task table | Where it stopped |
| **By address** | A route naming an app and a task, by URI or id (`/<org>/<app>/<task>`); the app opens with the task in it (`docs/mcp/MCP_TASKS.md` § 5c; built in the canvas for an id, not yet for a URI) | As by URI or by id |

### Loaded by a page

A web page can be the app. The page lays out the screen itself and marks where each task goes;
unoverse draws each one into its mark and joins them to one conversation and one voice. Reach
for it when a page should open with tasks already on it, with no canvas needed just to show
them.

Two things on the page:

```html
<!-- 1. The script, once per page, naming an app that draws nothing: it holds the conversation
        and the voice (`service: voice`) and binds no workflow, such as unoverse/presence. -->
<script async src="https://<your-universe>/embed.js" data-app="acme/presence"></script>

<!-- 2. A mark wherever a task goes. Values the page hands it ride on data-unoverse-input. -->
<div data-unoverse-interface="acme/people-list"></div>
<div data-unoverse-interface="acme/person-profile" data-unoverse-input='{"id":"per_36a8"}'></div>
```

The page never sends calls and never draws the task itself. What the task does as it loads is
the task's own:

| The task should | Give it |
|---|---|
| Read and show its data as it loads (a list, a count, a profile) | A task it carries: an `onStart` hook whose calls fetch the data and fill its props ([Lifecycle hooks](/design/lifecycle-hooks#a-task-the-template-carries)). No workflow |
| Run work that takes time (research, an Agent) as it loads | Its own `binding: { workflow, trigger, autoTrigger: true }`: the page starts that workflow once as it draws the task |
| Wait for the person | Nothing: it shows at its defaults until they act |

A template that holds a component ([Templates](/design/templates#holding-a-component)) gets one
instance per item of its list on the page too, and each opens in its own spot. A task on the
page follows its task state like anywhere else, so a voice or a node moving it moves the page.

The worked example is the unoverse website's presentation page
(`packages/website/src/pages/PresentationPage.tsx`); the design and its rules are
`docs/unoverse/design/sdk/UNOVERSE_HOST_PAGE.md`.

## One state

**While a task is active it has one state**: the step it is on and the values it holds.
Everything connected to it reads and writes that one state: the screen, a voice, a chat, an
LLM, the node running it. A value typed on screen is the value the voice hears; a value the
voice fills shows on screen; a step moved anywhere moves everywhere. Nothing keeps its own
copy.

**A task with a finish line is saved, however it was loaded.** Each attempt at it is one row
in the task table, owned by the person and naming the task's URI. The person is who is
signed in, or the guest the runtime issued; a guest's rows become theirs when they sign in.
Opening a task finds the person's open attempt at that URI, or starts a new one, so a form
half filled on a page carries on in an app, after a reload, or after a dropped call, and a
task finished once can be done again. Every step handed out carries the attempt's id as its
`ref`, and every hand-off and submit sends it back, so a call always names the attempt it
belongs to.

**A task with no finish line is never saved.** A presentation carries its position in each
call, the step marker, and the screen holds it.

| | Role |
|---|---|
| **The saved row** | The truth: one per attempt |
| **The screen** | The view of it, plus whatever is being typed right now |

Each confirmed step saves the screen's state to the row. A change made anywhere else (a
voice, a node, an Agent) is published to the screen. The submit carries the screen's answers
and they win over what was saved, so nothing typed is lost. The submit completes the row, and
a completed row is kept, marked completed, never deleted: a call that names a completed
attempt does nothing, rather than finding no row and starting the task again.

## What can be done to it

Every task offers the same features, however it is worked:

| Feature | Does |
|---|---|
| **Read** | The step it is on, that step's props, and the values so far |
| **Fill** | Sets a field on the step: an `input: true` prop (what an Agent writes, described by the prop) or an answer the task collects (its `outputs`). A filled field is `held`, not locked: the person can still change it, and the last change is saved. An `input: false` prop is fixed content and is never filled |
| **Move** | To the next step or back, never past a step with a required field still empty |
| **Save** | Writes the state to its row |
| **Submit** | Finishes it, only when every required field is filled, handing back its `outputs` |

A field is required unless the task marks it optional (`required` on its `outputs`, and on an
`input: true` prop). Only a required field holds back a step or the submit.

Two different ways reach them, with the same features and the same rules:

| | Loaded as MCP | Run by a node |
|---|---|---|
| **Who works it** | An Agent that found the task in Spatial | Nodes on a canvas: GPT-Live, a ChatGPT node, any LLM node, the page's submit |
| **How** | The Agent calls the task's tools | A node hands values to the Task Runner, which hands back the next step |
| **Step by step** | The Agent reads the step and fills it | The Task Runner hands out one step at a time: its empty fields, what is held, what the task is for |

An LLM may fill many fields in one go, from whatever it can reach: Spatial, the
conversation, memory. What it fills is `held`, not final: the person sees it and may change
it, and only their submit makes it the answer.

Connecting a node is a choice made on the canvas: a task with no voice or LLM wired to it is
worked by typing alone. Either way nothing skips an empty field and nothing finishes a task
short, and every fill is saved to the row and shown on the screen.

## Run by a node

The Task Runner is the node that runs a task in a workflow. It is a `PromiseNode`: each call
is one step of the state machine. It reads the task and its state, applies what arrived,
saves it, publishes where the task now is, and answers. It holds nothing between calls; the
task's row is the memory.

Each call publishes the task's position to the person's screen as app state,
`tasks.<ref>` = `{ step, stepNumber, stepsTotal }`, so whatever shows that task follows it.
The call that finds nothing outstanding fires `done`, and `result` carries what the task
finished with: its `outputs`, or an Agent's result. Wire `result` into the next Task Runner to
start the next task with it.

**Nothing but the task decides when it is finished.** A voice, a chat or the person typing
are only ways of filling it; the task runs without any of them, and none of them can finish
it short.

## A step asks only its own answers

A task declares its `outputs` once, on its envelope, and every step shares them. A step asks
for only the ones its own layout writes (the keys its `setValue` actions set), so a booking
asks for the day on the day step and the time on the time step, never both at once.

**A step can also list its answers itself**, `asks: [files, lint]` on the step, each the name of
one of the task's `outputs`. This is for a step an Agent works, whose answers are the proof of
its work (the files written, a lint result, a picture) and are written by no button. A step asks
for what its layout writes and what it lists; lint refuses a name the task does not declare.

```yaml
outputs:
  files: { type: array, description: Every file written, by its path. }
  lint: { type: string, description: What lint says now. }
states:
  design:
    states:
      build:
        layout: layouts/step-build
        skill: skills/component-build
        asks: [files, lint]
```

The Task Runner hands out the step it is on with those answers as a schema: each one's
`type`, its `enum` (the options) and its `description`. It is the same `requestedSchema` an
MCP ask carries (`input_required`, `elicitation/create`), so a person, a host's own form and a
model all answer the same thing.

**Any model can answer it.** Wire the person's words and the step's schema into a model node:
the Decision node (a choice per answer, with calibrated probabilities), a structured output
node, or any other. Its answers go back to the Task Runner as fills. Swapping the model changes
nothing in the task.

**Every answer is checked against the schema.** A value outside an answer's `enum`, or of the
wrong `type`, is refused and the step is handed out again, so no model can put a task in a
state it does not declare. A checked answer is `held`, as any fill is: it shows on screen at
once, the person can change it, and the step moves on when its answers are held.

**One task, one thing.** Answers that many tasks share, such as extras offered with any
booking, are their own task, wired after it: the first task's `result` starts the next Task
Runner. They are never copied into every task that might offer them.

## A step carries its skill

A step can name the skill its caller follows while working it: `skill: skills/<name>` on the
step, the same way a layout places a part (`ref: components/<name>`): a path inside the task's
own org, never a full address. The skill is written once, in the org's `skills/` folder, in the
Agent Skills format, and any step of any task in the org may name it.

The platform turns it into the skill's one address in the MCP Skills extension
([SEP-2640](https://modelcontextprotocol.io/seps/2640-skills-extension), Final),
`skill://<org>/<name>/SKILL.md`, when it hands the step out.

The step handed out carries it the native ways, nothing of our own. A task's result is the one
thing MCP delivers to the calling model, so the result that hands out the step carries:

| In the result | For |
|---|---|
| **The skill's words**, as text | Every host: text in a result always reaches its model |
| **A `resource_link`** to the skill's address | A host that speaks the Skills extension, which loads the skill its own way (`skills/get`, `resources/read`) and its supporting files only when it reads them |

**Only a step can name a skill.** A task with steps (a template, or a component with states)
hands out the skill of the step it is on. A task that is a Task Start wired straight to its nodes
has no step, so it hands out no skill: the Agent calling it works from what it already has.

Either way it is the same skill at the same address. The skill says how to do the step; the
step's schema says what to hand back, and only the schema is checked. A skill is guidance,
never an answer, and it grants no tools: the step's caller works with the tools it already has.

The connector lists every skill a task can hand out on `skills/list`, so a caller can also
find them ahead of the task.

### A step for the person, a step for the Agent

**Each step says who answers it: `for: person` or `for: agent`** (owner, 2026-11-16: said plainly on
the step, never worked out from something else). MCP leaves who answers to the task, so the task
states it, on the step:

```yaml
states:
  work:
    states:
      spec:
        for: agent
        layout: layouts/step-spec
        skill: skills/spec
        asks: [name, purpose, shows, primaryAction, doneWhen]
      approve-spec:
        for: person
        layout: layouts/step-approve-spec
```

**A task can name who takes part.** When a task has more than one person or Agent, it declares
them once, each a name and what it is, and a step says who it is for by that name:

```yaml
participants:
  applicant: person
  verifier: unoverse://agents/<org>/<name>
states:
  work:
    states:
      details:
        for: applicant
        layout: layouts/step-details
      check:
        for: verifier
        skill: skills/check
        asks: [verified]
```

A participant is `person` or an Agent by its address. Every step is the task's own: nothing is
built around a task to answer one. A step for a named person is the person's
step, and a step for a named Agent is the Agent's: each reaches its reader exactly as below. The
task's step tree carries the participant's name, and an Agent's address. A step that names an
Agent takes answers from that Agent only; another caller is told whose step it is. Lint refuses a step for a
name the task does not declare and an Agent of the org that is not in `agents/`. `for: person`
and `for: agent` are unchanged.

A step for the Agent usually names the skill it follows (below); a step for the person shows its
own screen and needs none. Until every task says `for:`, a step that names a skill is read as the
Agent's and one that names none as the person's. Each reaches its reader the one way MCP has for it (owner,
2026-11-13: native MCP, nothing of our own):

| Step | Reaches | By |
|---|---|---|
| **For the person** (`for: person`) | The person, as a form | `elicitation/create`, on screen or in the host's own form; answered by the screen's submit or `tasks/update` |
| **For the Agent** (`for: agent`) | The Agent's model | The result of its `tools/call`: the step, its `ref`, the schema of what to hand back, and the skill (above) |

The Agent does the step and calls the task again with the `ref` and its answers. They are
checked against the step's schema like any answer; a wrong one hands the same step out again,
and a right one hands out the next. A form cannot reach a model in a host we do not run, and a
tool result is the only thing MCP delivers to it, so this is the whole of it: one call, one
step. The task's status says where it is throughout ("Step 4 of 7: build").

**The task keeps its answers between calls**, when its Task Runner is set to (`Keep answers
between calls`, off by default). A task loaded by its address otherwise keeps nothing, and each
caller sends back every answer held (a voice does, a page does). On, the answers are kept for the
signed-in caller, per conversation: each step handed out carries a `conversationId`, the Agent
passes it back with its answers for that step only, and a new conversation is a new attempt.
The person's approvals are kept by the task the same way, so they never pass through the Agent.

**Wait for the person.** The Task Runner has a switch, `Wait for the person`, off by default. Off,
a step is handed out and the node finishes: something after it in the workflow answers (a voice, a
model, a press on the page). On, a step that is the person's holds the task open
(`input_required`), and the node waits for their answer from whoever called the task, then
carries on with it; a decline stops the task. Turn it on for a task an outside Agent works step
by step, where nothing else in the lane answers. The form the caller's host shows then reads for
the person: the task, the step number and the step's name; one instruction; and what each choice
does. A step that asks only a yes (`type: boolean`) shows no tick box: its accept is the yes, and
its instruction is that answer's own `description`, so write it as one ("Approve this spec to
start the build.").

## What every task gets from MCP

A task is a native MCP task (the tasks extension on MCP 2026-07-28), so each of these comes
with it. Design a task around them; never rebuild one in a step or a skill.

| Native | What it is for | Use it for |
|---|---|---|
| **A handle** | The call answers at once with the task's id | Long work: the caller carries on and checks back |
| **Status and status message** | `working`, `input_required`, `completed`, `failed`, `cancelled`, and a line such as "Step 3 of 7: build" | Showing where it is, to the person and the caller |
| **Pause and ask** | `input_required` with a form (`elicitation/create`), pre-filled from what the task holds; answered on screen or by `tasks/update` | A checkpoint: the person approves a spec, a push |
| **A checked answer** | Each step's answers are checked against its schema; a wrong one is refused and the step handed out again | Proof before the next step: a lint result, a picture, the files |
| **Follow live** | `subscriptions/listen` and `notifications/tasks` send the whole task as it changes | Watching several tasks at once without polling |
| **Cancel** | `tasks/cancel`; its open questions are withdrawn | Stopping work going wrong |
| **Expiry** | `ttlMs` | Abandoned attempts end on their own |
| **Subtasks** | A task starts other tasks: one it waits for (its questions go up to the caller), or several side by side | Bigger work as small tasks: an app built from a template task and a node task |
| **A step's skill** | The Skills extension ([A step carries its skill](#a-step-carries-its-skill)) | How to do each step |

What MCP does not give, on purpose:

- **No asking the caller's model to write** (sampling is deprecated in 2026-07-28). A task that
  needs a model calls its own, an LLM node in its workflow.
- **No list of running tasks.** A caller follows only the tasks it started, by their ids; one
  caller never sees another's.

**The native MCP behind the two kinds of step** (checked against the 2026-07-28 spec, owner,
2026-11-16): the person's step is an `elicitation/create`, which the spec makes for "users"; the
Agent's step is the result of its own `tools/call`, MCP's basic loop. Sampling, MCP's one request
for the caller's model, is deprecated (SEP-2577) and is never used for an Agent's step.

**The same rule however the task is reached** (owner, 2026-11-16). A template task called directly
by its address answers the same way the Task Runner does: the calling Agent's steps come back as
its call's result, and only the person's steps become a form. Built 2026-11-16
(`server/src/mcp/server/taskSteps.ts`; test `server/tests/mcp/task-steps-who-answers.test.ts`).

**While the person answers, the Agent speaks** (2026-12-29). A step for the person opens as a
form, and the Agent that opened the task is told so at once: its call's answer is the task itself,
as MCP reports it, waiting for the person. The Agent says so in its own words ("Your renewal is
open beside the chat"). When the person submits the form, their answers reach the Agent as its
next message, and it goes on with its own step or its closing words. To show those words as they
are written, wire the chat's component to the Agent's `stream` output; `text` arrives only when
the Agent's run ends.

Not built yet either: a task picked up again after a restart (`docs/mcp/MCP_TASKS.md` step 11).

## Its events

A task is a node, and it sends its own events at the moments it saves, however it was run:

| Moment | Saved to the task table | Sent to the journey (Signal) |
|---|---|---|
| **Opened** | the attempt opens | `opened` |
| **Step** | the step and the answers | `step` |
| **Finished** | the attempt completes | `finished` |

Nothing else sends a task's events to the journey. Outside systems (ChatGPT, another host)
hear a task by MCP Events (`io.modelcontextprotocol/events`), read from the task's own
record, the one `notifications/tasks` is read from; no second copy is kept
([MCP Events](https://github.com/modelcontextprotocol/ext-events); owner 2026-11-21).
`analytics` is separate: it only reports to the page's
analytics tool, when declared, and never decides whether an event is written
([Analytics](/design/analytics)).

## The submit

The submit is the standard one, the same as any form's, and it is just the last call:

1. The person presses Enter. The page sends `submit` with the task's URI and every answer.
2. The submit goes to whoever opened the task. An Agent that opened it from Spatial gets the
   answers as its tool call's result. A task with a `binding` has its own workflow called at
   its trigger, with the task's URI and the answers, as the person. A binding may name a
   pipeline instead, `binding: { pipeline: <name> }`: the answers go to the pipeline's Input
   Trigger, `POST /api/pipelines/<org>/<name>/execute` with the app's own org, and the run is
   shown live in an agent-card, as any task that runs its own steps is. The pipeline is a task
   in its own right too: called directly, it is started and followed the same way.
3. The Task Runner in that call lays the answers over the saved row. If nothing is
   outstanding, it completes the row and fires `done` and `result`; if a field is still
   empty, it holds the step back and publishes it, and the page shows what is short.

Nothing waits for the submit. Every call reads and writes the row, so a task is carried
across as many calls, and runs, as it takes. Five rules keep that safe:

| Rule | Why |
|---|---|
| **Only the call that completes the row fires `result`.** The row moves from open to completed once, in the database; any other call sees it completed and does nothing | A double Enter, or Enter while a voice hands off, would otherwise start the next task twice |
| **A completed row is kept, marked completed, and every call names its attempt** | A late call would otherwise find no row and start the task again |
| **Every call loads the task's definition from the URI on its row** | Without the definition a call cannot check the steps or the `outputs`, and would finish a task short |
| **A submit counts only for an attempt the person holds, and calls only that task's own `binding`**, under their sign-in or guest id | Otherwise a forged submit could start any workflow as anyone |
| **What runs once per task hangs off the Task Runner's outputs, never the trigger** | The submit calls the workflow at its trigger again, so anything wired to the trigger runs again |

A voice still on the call hears the task is `done` and ends. One task may span several runs;
the timeline links them through the row.

**A page that leaves stops its runs.** When the last connection of a page's conversation
closes and does not come back within ten seconds, every run on that conversation stops: its
Task Runners, its voice, all of it. The run is marked `failed` with the reason "the page
closed", and nothing fires `done` or `result`, so no next task starts from a page nobody is
on. Ten seconds rides out a reconnect, and the task's saved row keeps what it held.

## Not built yet

The standard above is ruled. These parts of it are not yet true in the code:

- **One name.** Built 2026-10-10: a page, the Task Runner, a saved row and a map row all name a
  task `unoverse://tasks/<org>/<name>`, read and written by one parser (`docs/mcp/MCP_TASKS.md`
  § 2a, steps U1 to U9). A canvas's own Task Start is named with its canvas as well,
  `unoverse://tasks/<org>/<workflow>/<name>` (§ 2b). Not yet checked: a form saved part-way on a
  page and picked up again in a browser.
- **Saved by URI.** A task loaded by URI is not saved today.
- **Analytics decides saving.** The page saves a task, and its submit completes it, only when
  the manifest has an `analytics` action. The finish line (`outputs` and a submit) decides
  both; an analytics event on submit stays optional and changes neither.
- **Attempts.** A row is found by workflow, person and task today, and a finished task
  cannot be started again for the same person. It becomes one row per attempt, found by the
  person's open attempt at the task's URI, and every step carries the attempt's id.
- **Naming the empty answer.** A step's button waits for every required answer
  ([Create a task: required and optional answers](/design/create-a-task#required-and-optional-answers)).
  A step that still comes back short, from a voice or a host's own form, does not yet say which
  answer is missing.
- **Workflow tasks saved.** A workflow's or a pipeline's run is not saved, so it cannot be
  resumed after a restart (`docs/mcp/MCP_TASKS.md` step 11).
- **Its own events.** Today seven places in the conversation code send a task's events, the
  finish only when the manifest declares an `analytics` action, and memory keeps its own task
  rows beside the journey. A task run by the Task Runner on a page sends none, so Signal never
  sees it. All of it moves into the task's node. Built so far (2026-09-28): the Task Runner
  sends `opened` and `finished` itself. Not yet: `step` (it needs the saved attempt to know
  the step changed), and removing the old senders.
- **Guest rows linked on sign-in.** Designed, not checked.
- **The submit calling the binding.** Built for a page's template (2026-09-28): its submit
  calls the template's binding with the answers, and the Task Runner in that call finishes it;
  the wait is gone. Seen live on about-you: typed, no voice, Enter fired `done` and
  `result`. Not built for a task in an app or on the map.
- **A page's task starting itself.** Built for a page's template (2026-10-10): a binding with
  `autoTrigger: true` starts its task once as the page draws it, so a template that only shows
  what its workflow reads fills without a press. Not yet seen live.
- **Completing once.** Completing a row today clears it, and nothing stops two calls both
  firing `result`.
- **The definition on every call.** A Task Runner loaded by id reads the saved answers but not
  the task's definition.
- **Who may submit.** How a guest's submit passes the check for starting a workflow
  (`/api/executions` needs `workflow:author`) is not checked.
- **The trigger rule.** Nothing checks that once-per-task nodes hang off the Task Runner.
- **The voice ending on `done`.** Not built.
- **Props handed out.** A step should carry its empty `input: true` props as fields to fill
  (each with its description), its filled ones as `held` with the value from the row, and
  never an `input: false` prop, which is fixed content. Today the Task Runner hands out only
  empty `outputs` as fields, and passes every prop on the step as `held`, `input: false`
  included, valued with its Studio `preview` or `default`: a mock that looks filled, so an
  `input: true` prop is never asked for.
- **A step's own answers.** Built 2026-11-10: the compiler stamps each step with the
  `outputs` its layout writes (`asks` on the step tree), and the Task Runner hands out only the
  current step's, with `schema`, and drops an answer outside it (`checkedAnswers`). A task
  served without `asks` is walked as before. Built 2026-12-29: an answer picked from a list the
  task holds (`options: <output>`, [Create a task](/design/create-a-task)) is handed out with the
  list's own choices. Not yet: the Decision node's
  answers (keyed by name, with `choice`) are not yet a shape the Task Runner reads.
- **A step's skill.** Built 2026-11-13: `skill: skills/<name>` on a step is carried on the step
  tree, the lint refuses a skill the org does not have, and an org's connection serves the
  skills its tasks name by the Skills extension (the SDK's own `ext/skills`; a guest is served
  none), and a finished task whose result hands out a step answers its caller with that step's
  skill, its words and a link (`skills.ts`, `tasks.ts`). A step for the Agent, built 2026-11-16: a
  task called by its address hands the Agent's step back as its call's result and takes the
  Agent's answers on the next call (`taskSteps.ts`). An answer sent by `tasks/update` reaches a
  Task Runner step that waits for the person, built 2026-11-13 (`docs/mcp/MCP_TASKS.md` § 5a, P2).
  Not yet: a page's press answering with `tasks/update`.
- **A step for one named Agent only.** Built 2026-12-20: a task's `participants`, a step's
  `for: <name>`, the name and the Agent's address on the step tree, the lint, and a step that
  names an Agent taking answers from that Agent only (read from the Agent's own token), and a
  participant that is a rule, whose step the Task Runner never asks the person for. Not yet seen
  live, and not yet: a rule's step answered when an outside caller works the task by its address,
  where nothing starts the workflow (`docs/mcp/MCP_TASKS.md` § 5d).
- **Back on a no.** Built 2026-12-20: a step may say `otherwise: <an earlier step>`. When its
  yes-or-no answer is a no, the answers from that step up to this one are emptied and the task is
  back on that step, with everything before it kept. The lint checks the step named and that a
  yes-or-no answer is listed. Works for a task worked by its address and for one walked by the
  Task Runner. Not yet seen live (`docs/mcp/MCP_TASKS.md` § 5d).
- **Update Task is not saved.** What the Update Task node fills is published to the screen
  but never written to the row.
- **The MCP tools.** Which tools an LLM uses to read, fill, move and submit is not checked.

## Doors

A task opens onto one of three doors:

- **Interface.** A component or a template the customer completes on screen: a chooser, a
  form, a transfer, a page.
- **Workflow.** A workflow on a canvas, fired at its Input Trigger (its Task Start), or an app
  whose binding fires a workflow, a workflow with an interface in front. A pipeline is the same.
- **MCP.** A tool on another system. Reserved.

Every task is a native MCP tool. An interface renders and elicits over MCP. A workflow is a
task-augmented tool: its call creates an MCP task, progress is the task's status, and the
run's result is the tool's result. A task is done only when its door says so.

## Agents

An Agent is not a task: it is who calls tasks. One shape for every Agent, a folder
`agents/<name>/` holding `agent.yaml` and `SOUL.md`: its skills, character, model, daily budget,
ways in (Spatial, Slack, email, its calendar) and the tasks it may call, each by its one URI
(`unoverse://tasks/<org>/<name>`). An Agent lives in Spatial, so a person or another Agent finds
it there and wakes it. How to write one: the `unoverse-create` skill's agent reference; the
design: `docs/architecture/signal/AGENTS.md` in the platform repo.

### The tasks it starts with

An Agent with many tasks does not start a run holding every one. It starts with a short list of
them by name, and loads a task's full definition when the work needs it, by search
([Many tools](/nodes/mcp-services)). A task it uses in almost every run can be there from the
start instead, so it never searches for it. The task says so in the Agent's file, with the model
providers' own word, `defer_loading`:

```yaml
tasks:
  - unoverse://tasks/acme/companies          # found by search when the work needs it
  - uri: unoverse://tasks/acme/take-story    # there from the start of every run
    defer_loading: false
```

A plain URI is found by search. Keep `defer_loading: false` to the 3 to 5 tasks the Agent uses in
almost every run: each one is read on every step of every run, used or not, and lint warns above
five. An Agent's memory and its skill reader are always there from the start; they are not tasks
and need no line. Studio marks each such task "From the start" on the Agent's page.

A marketplace MCP is one line and many tools, so it names the tools it starts with under `configs`,
each by the tool's own name:

```yaml
tasks:
  - uri: unoverse://tasks/marketplace/org-github
    configs:
      read_file: { defer_loading: false }    # there from the start of every run
```

Every other tool of that MCP is found by search as before. `configs` is refused on a task of the
org, which is one tool and takes `defer_loading` itself. These count toward the same five.

## What happens when a workflow task is called

1. A search surfaces the task row. The harness mints it as a tool.
2. The caller calls it. The server creates an MCP task, pushes the face into the
   conversation with the task's name and message, and fires the workflow at its trigger
   with the caller's own identity.
3. As the run moves, the face shows the latest four steps: the one running now and the
   ones just before it. An older step drops off the top as a new one starts, and the count
   (`12 of 40`) keeps the whole run. A step that waits on the person shows as waiting, and
   the person answers in the same conversation.
4. When the run completes, the output node's text lands in the face and returns to the
   caller as the tool's result. The caller carries on with it in the same turn.

Nothing is fire-and-forget. A task that has not completed is a task still running.

## On the execution timeline

A call to a task is drawn as a task, in amber with a door, under the Agent that called it.
An MCP tool stays purple, a skill in force stays cyan. The model chose the task among its
tools like any other, and the row keeps that count; what changes is what the person reading
the timeline sees first: the outcome, not the plumbing.

## Where the switch lives

On the asset's own lane in Studio: Components, Templates, Apps, and the Agents lane for the
Agent files. On a canvas, a switched-on task is installed from the Content Library, exactly
like a skill.

## Related

- [Components](/design/components) and [Templates](/design/templates): interfaces, with
  the selection text on their manifest.
- [Apps](/design/apps): an app keeps its manifest and its binding; switched on, it is an
  Agent with an interface in front.
- [Agent skills](/onboarding/skills): what an Agent follows while doing a task. A skill's
  switch makes it a skill on the map, never a task.
