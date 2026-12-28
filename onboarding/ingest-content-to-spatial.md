---
sidebarTitle: "4. Ingest Content to Spatial"
title: "Ingest Content to Spatial"
---

**spatial** is where your Agents find what they need. In this challenge you ingest your own content, build the map, and give an Agent search over it.

**spatial** has two parts:

| Part | Job |
| --- | --- |
| **Content Engine** | Ingests your content, reads each item, extracts what it means, and embeds it |
| **Spatial map** | Places every item in a 3D world where related things sit near each other |

You ingest through the Content Engine, then train the map. After that, both you and your Agents search the same space.

<Tip>
**Every canvas has its own spatial.** The content you ingest, the map you train, and the searches you run all belong to this workflow. A different canvas is a different world, with its own content and its own map.

It also lives only in this universe. If you run more than one (a UAT and a production, say),
each ingests its own content and builds its own map. Nothing is copied between them.
</Tip>

## Before you begin

The platform is running (`unoverse start`) and **canvas** is open at http://localhost:3001. You have a content source to ingest; the connector table below lists what each source needs.

## Build your space

<Steps>
<Step title="Open Spatial">

In **canvas**, click the **spatial** button in the header. The 3D space opens; it's empty until you ingest. Its two neighbors matter in this challenge too: the database icon opens the **Content Library**, and the magnifier opens **Search**.

![The Spatial button and its neighbors: Content Library, Spatial, Search](../images/onboarding/spatialButton.png)

</Step>
<Step title="Fill the organisation document">

Before you ingest anything, the Content Engine needs to know who you are. That is the
`organisation` document in your project's identity: what the business does, and the words
it uses for its products and its customers. Fill it and publish the project.

Every extraction reads that document first, so every item you ingest is read as yours, not
as generic text. [Identity](/design/identity) covers the four documents and how your agent
fills them from your own website.

</Step>
<Step title="Choose a data source">

Click **Import**, then **Choose Data Source**.

![Choosing a connector in Spatial](../images/onboarding/apify.png)

Each connector brings content in from a different place, and the list keeps growing:

| Connector | Brings in | Needs |
| --- | --- | --- |
| **Apify** | Datasets, runs, or actors from Apify | An Apify credential |
| **Apify Chunk** | The same, semantically chunked for search | An Apify credential |
| **Cloudinary** | Images from your Cloudinary library | A Cloudinary credential |
| **Google Sheets** | Rows from a public spreadsheet | Nothing: the sheet shared so anyone with the link can view it; paste its link |

Add the credential first in **canvas** under **Credentials**, the same flow as [Create Your First Agent](/onboarding/create-your-first-agent).

</Step>
<Step title="Import">

Select your connector, fill in its source fields, and run the import. Watch the item count climb as the Content Engine ingests. Each item is read, understood, and embedded on the way in.

</Step>
<Step title="Train Spatial">

Open the **Train** tab and click **Apply Clustering**. Settings are auto-tuned to your data size, so there is nothing to configure.

Training builds the map: every item gets a 3D position, and related items land near each other. The panel reports each stage as it runs; expect a few minutes.

![Training in progress: the map takes shape as clusters form](../images/onboarding/train.png)

<Tip>
The map is built with the UMAP algorithm. For further reading, see the [umap-learn documentation](https://umap-learn.readthedocs.io/) and [On Out-of-sample Embedding in UMAP (arXiv, 2026)](https://arxiv.org/html/2606.04451v1).
</Tip>

</Step>
<Step title="Explore">

- Points are colored by cluster, and clusters are themes in your content.
- Hover a point to see what it is.
- Double-click a point to open the content behind it: what the Content Engine extracted, the related items it connects to, and the questions it can answer.

![Double-clicking a point opens its content detail](../images/onboarding/spatialContent.png)

</Step>
<Step title="Search it">

Open **Search** in the header. **spatial** has exactly two searches, and the toggle switches between them. They answer different questions:

<CardGroup cols={2}>
<Card title="Intent" icon="crosshair">
*"Tell me about X."*

Specific and goal-based. The user names what they want, and Intent finds exactly that, ranked by meaning. Works as soon as content is ingested.
</Card>
<Card title="Discovery" icon="compass">
*"You may also be interested in..."*

Interest-based. Discovery surfaces similar and related items around a topic: options the user does not yet know exist. Cross-sell and upsell live here. Needs the trained map.
</Card>
</CardGroup>

One query shows the difference. Imagine a travel brand searching *family holidays in Mauritius*:

- **Intent** returns the Mauritius items, ranked by match.
- **Discovery** stands you in the family-getaway region of the map and lights up what lives there: the kids-club resorts, the waterpark day, the Seychelles alternative, the family excursion, the flight. The things the user didn't ask for but wants.

A ranked list can never give you that neighborhood. The map can, and it is why **spatial** exists.

This pair is the heart of **spatial**. Precision when the user names what they want; exploration when the user names a topic and the Agent should see what surrounds it. Agents in unoverse make great use of both: seeing the neighborhood, not just the match, is what lets an Agent make the optimal decision for the user.

Keep queries short: name the thing or the topic. Try both modes on the same query and compare what comes back. The stats under the results show how far each search reached and what it scanned.

</Step>
</Steps>

## How Agents use Spatial

Agents get access to the same two key search options, **Intent** and **Discovery**, and choose between them dynamically based on the goal and the task at hand.

<span className="node-chip">Spatial Search</span> is an MCP service node: it doesn't sit in the data flow. Connect it to any agent node with a service edge, and the Agent gains **spatial** as a set of tools:

| Tool | What the Agent gets |
| --- | --- |
| `findIntent` | The precision search: exactly what the user named |
| `discoverRelated` | The neighborhood: related items and options around a topic |
| `readSkill` | A skill's instructions in full. Mandatory when a result is a skill, because skills carry behaviour that overrides the Agent's own |
| `readSkillFile` | A document a skill points at |

The two searches return lean rows, and the three read tools fetch the detail behind one. That
is what keeps context small: the Agent sees everything, and pulls only what it needs.

**And it searches in batch.** One call can carry up to eight queries at once. Planning a family trip means the hotel, the dinner, the activities, and the flight; the Agent searches all of them in a single round trip, and every result comes back tagged with the query it answers. One call, all the material for an optimal answer.

To wire it up, drag <span className="node-chip">Spatial Search</span> onto your canvas and connect it to your agent node; the edge labels itself **Consumes MCP**. Double-click the node to open its settings.

![Spatial Search connected to an agent node, with its settings open](../images/onboarding/spatialSettings.png)

The settings control what the Agent can see: which content types to include, how many results to return, and the similarity floor. Results reach the Agent as lean references, so context stays small; the Agent pulls an item's full content only when it matters.

## Try it end to end

Close the loop with your own site and your Challenge 2 Agent:

1. **Ingest your website.** Use the Apify connector with a site crawl of your pages, read through your organisation document.
2. **Train Spatial**, then check a few points: does the extraction read like your business?
3. **Wire it into your Agent.** Open your [Create Your First Agent](/onboarding/create-your-first-agent) workflow and connect <span className="node-chip">Spatial Search</span> to <span className="node-chip">OpenAI Stream</span>.
4. **Update the prompts.** Tell the model in the System Prompt to search your content and answer from what it finds, not from general knowledge.
5. **Test the results.** Ask a question your website answers, step through, and watch the reply ground itself in your own content. Then ask a broader question and watch Discovery bring in the neighborhood.

## Next steps

<Card title="Create a component" icon="palette" href="/onboarding/create-a-component" horizontal>
Design the interfaces your Agents speak through.
</Card>

<Card title="Deployment" icon="server" href="/onboarding/deployment" horizontal>
Take your platform to a production server.
</Card>
