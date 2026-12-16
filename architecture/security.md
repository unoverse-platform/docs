---
sidebarTitle: "Security Posture"
title: "Security Posture"
mode: "wide"
---

This page is written for the security review, not for the brochure. Every control below is
one you can find in the code. The last section lists what is still open, and what to do about
each item until it closes.

## Who owns what

| | Owned by |
| --- | --- |
| The cloud account and the cluster a universe runs in | You |
| The identity provider and its user directory | You |
| The data, and every credential in it | You |
| The platform images and the chart that installs them | Us |

There is no hosted control plane in the middle. A universe does not call home, and nothing
about running it depends on our availability.

## Authentication

**Authentication is always on in production.** A universe refuses to start if sign-in is
switched off while it runs as production, or if sign-in is on but no identity provider is
configured. Switching it off exists for a developer's own machine only.

Any OpenID Connect provider works. Every service checks the same access token itself, against
your provider's published keys, checking both issuer and audience. A request without a valid
token is refused before anything runs.

Because the check is in the application, no proxy is load bearing for security. A
misconfigured load balancer is an availability problem, not an authentication bypass.

Letting anonymous visitors reach a workflow is possible, and the decision is made per
trigger. Those callers arrive with a guest identity that carries no roles, so they fail every
role requirement.

<Frame caption="Public entry is a toggle on the trigger, off by default. A guest's runs spend your AI and API budget, so the toggle names that before you turn it on.">
  <img src="/images/architecture/auth-access.png" alt="A trigger's configuration panel in canvas, showing the Public Entry toggle" />
</Frame>

## Authorization

**Two levels.** A person holds **roles**. A role grants **permissions**. The platform checks
permissions.

| | | |
| --- | --- | --- |
| **Role** | who somebody is | `admin`, `author` |
| **Permission** | what they may do, always `noun:verb` | `workflow:author`, `credentials:manage` |

An author builds. They open **canvas**, create and change workflows, test nodes, and install
items from the marketplace. An admin does all of that and holds the secrets as well: the
credential store, and other people's memory.

The difference between the two roles is exactly that. An author can build anything and cannot
read an API key. An end user holds neither role: they sign in, chat, and run the workflows
open to them. Grant roles in your identity provider and the platform follows them.

**Every route declares what it needs, in one table.** One function reads the table before any
handler runs. A route with no row in the table is refused, and a test refuses the release until
somebody adds the row. Access cannot be left undecided by accident.

**A refusal says nothing.** A refused request gets the same answer as a route that does not
exist, so a caller learns neither that the route is there nor what to try next.

**Identity comes from the token, never from the request.** The server takes the person from the
verified token, not from anything the client sends. A caller cannot run as somebody else, write
into their memory, or subscribe to their conversation.

**Every node states who may run it.** A node can demand a signed-in caller, or a specific
claim. The person building the workflow can demand more on top. Neither can loosen the other,
and a node that declares nothing is treated as requiring sign-in.

<Frame caption="Per step, on the canvas. The claim is yours to name: the platform never invents finance:approve, and your identity provider decides who carries it.">
  <img src="/images/architecture/auth-RBAC.png" alt="A node's Require sign-in toggle and Require role field in canvas" />
</Frame>

[Who Can Run It](/nodes/who-can-run-it) is the developer-facing version of this.

## Credentials

**A secret is write-only.** You type it once. Nothing reads it back, including the screen you
typed it into. Editing a credential shows dots and leaves the stored value untouched unless you
type a new one.

Credential values are encrypted at rest, per field. Every field is encrypted unless its type
declares it not secret, so a new credential type cannot leak a key by omission.

**A key belongs to one org.** A run uses only the keys its own org holds, or keys another org
has linked to it on purpose. There is no fall-back to a shared pool. A key exists once and is
never copied: changing it changes it everywhere it is linked.

Values are decrypted only inside the engine, at the moment a node runs, and handed to that node
alone. A node receives only the credentials it declared, so two nodes in one workflow cannot
read each other's keys.

The store is admin-only. Reading and writing it needs `credentials:manage`, which the author
role does not grant. Nothing an author writes contains a value: the definition names the
credential, and the value lives only in the database.

## What a node is allowed to do

A node is YAML read by the platform, not code the platform runs on its behalf. Two controls
bound it.

**Declared hosts.** Every host a node may call is declared in its package. The list is deny by
default and HTTPS only, and it is checked again at run time after the address has been built.
A node may narrow its package's hosts, never widen them, and a credential is never sent to a
wildcard host.

**Sandboxed expressions.** A node's template expressions run in a sandbox, and the caller's
access token is kept out of them.

## How work reaches a universe

**No code is installed at run time.** Nothing is fetched from npm or anywhere else while a
universe runs. Code ships inside the release's images.

**Nothing is pushed into a universe.** An org's work arrives only by the universe pulling the
org's own Git repository with a read-only key, checking the commit, and applying it as that
org's own. Every sync is recorded.

**Installing names, it never uploads.** An install picks an entry already in the marketplace's
catalogue. The caller cannot supply a definition of their own.

**A node an org made stays in that org.** It is offered only on that org's canvases, and a save
that would put it on another org's canvas is refused.

## Network posture

**One public listener.** The only port reachable from outside is the token-checked public
listener, behind your ingress or load balancer. Every route on it is in the table above.

**Internal listeners are shut to everything but the platform.** The engine and the internal
runtime answer without sign-in, so the network is their lock. The chart ships a network policy
that admits only the platform's own services to them. Your cluster's network plugin must
enforce network policies for this to hold.

**Encrypted everywhere.** Browsers reach a universe over HTTPS only. Calls the platform makes
are certificate-checked, and that check is never switched off for the process.

Outbound, a universe needs the container registry, your identity provider and your AI
providers. [Networking](/architecture/networking) explains what breaks if one is blocked.

## Secrets

Every deployment has its own secrets: the database and Redis passwords, the service keys, and
the credential encryption key. None is shared between deployments, none is in Git, and none is
known to us. The chart only names a secret; your vault or your operators provide its values.

The credential encryption key has no fallback. A universe refuses to start without a real key,
so a deployment cannot silently run on a published one.

Secrets are entered per environment and never copied from one to another, as described in
[Environments](/architecture/environments).

## Auditability

**Who changed what is recorded.** Every change made through a route that needs a management
permission, and every refused request, is written to an audit trail: who, what, when, and from
where. Successful reads are not recorded yet, and neither is an end user's ordinary use.

**Agent activity is recorded**, including the content behind each decision, so behaviour can be
reconstructed after the fact rather than inferred.

Logs go to whatever you already run, whether that is Splunk, ELK or Datadog.

## Still open

These are known gaps, not controls. Each says what to do until it closes.

| Gap | Until it closes |
| --- | --- |
| **Rate limits cover only some routes.** Sign-in, the MCP door and the live stream are not limited. Agents have a daily spend budget; a workflow run by a person does not. | Rate-limit at your ingress or WAF, and set spend limits with each AI provider, which hold even if the platform does not. |
| **Marketplace items are not signed.** An install trusts the marketplace's catalogue, and a node's content hash is not yet checked when it loads. | Point a universe only at the marketplace you trust, over HTTPS, and review new items before installing them. |
| **Orgs inside one universe are not walled from each other.** A universe is built to serve one customer. | Run one universe per customer. Do not put two customers in one. |
| **Internal listeners rely on the network alone.** A service key on them is planned. | Run a network plugin that enforces network policies, and keep other workloads out of the universe's namespace. |
| **Any website may call the API.** The browser's cross-site check is open. | Every call still needs a valid token, so this does not admit anyone. Restrict origins at your ingress if your policy requires it. |
| **One connection carries its token in the query string.** | Keep load balancer access logs switched off, as the entry point requirements say. |

---

**Next**: [Environments and Promotion](/architecture/environments)
