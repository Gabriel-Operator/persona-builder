# Studio apps

There are three distinct app sources. The persona template cards documented here use `chatApp.studio.apps`; the platform public catalog holds 100 curated connectable apps, official remote MCP connectors, and listed local and specialist services (tax portals, grocery chains, press wires, music societies...) that the persona features per market through `chatApp.studio.featuredApps`; and **My apps** contains creator-only custom MCP packages. To decide which apps a new persona needs, follow the [app plan](#app-plan-for-a-new-persona). For a custom MCP interface use skill topic `connector-app-builder` with a normal account app-management credential, without changing the persona source or requesting an author/admin token. Portable `chatApp.studio.connectorApps` controls `enabled`, `allowCustom` and optional `allowedAppIds`. Team writers install/configure connector apps; the owner separately activates automatic event-triggered bots.

A Studio app is a small workspace inside every Playbook Studio team. It shows one of
the persona's data layers for that team (Campaigns for Archer, Leads for Lane) and
declares the external apps (connectors) it depends on, such as Instagram or Google
Meet. It is not an installable Persona app (see [persona-apps](persona-apps.md)) and
it is not a second persona.

## Where it is configured

Edit Persona → Experience → **Studio Apps** (a collapsible step after Coach and
Studio). The author switches an app on, optionally renames it, and chooses each
connector as Required, Optional or Not used. A connector whose toolkit is not yet
published for the persona shows **Enable toolkit**, which does what the Connectors
panel does: adds the slug to `composioEnabledToolkitSlugs`, makes Composio a provider
and turns on its chat tools. The same settings are saved in the portable definition:

```json
{
  "chatApp": {
    "studio": {
      "apps": [
        {
          "id": "campaigns",
          "template": "campaigns",
          "label": "Campaigns",
          "connectors": [
            { "toolkit": "instagram", "required": true },
            { "toolkit": "facebook", "required": false }
          ]
        }
      ]
    }
  }
}
```

## Templates

Templates live in the shared model (`STUDIO_APP_TEMPLATES` in `chat-app-model`) so
every persona uses the same ones. A persona uses a template by `id`; it cannot
invent a new UI. Today:

| Template | Shows | Default connectors |
| --- | --- | --- |
| `campaigns` | the persona's `campaign-workspace` | instagram (required), facebook, youtube, tiktok |
| `leads` | the persona's `relationship-workspace` | googlemeet (required), gmail, linkedin, googlecalendar |
| `records` | a table of one of the persona's own lists, limited to what each team made | none (optional only) |
| `workspace-view` | a linked Leads, Campaigns, Analytics, or Inbox prospecting page, scoped to the open team | none; existing actions check their own connectors |

`campaigns` and `leads` each need their workspace: a dashboard component of the
template's type whose `dataPoint` is also the `dataPoint` of a `command` action. That
command is the playbook that fills the app. A persona without such a workspace cannot
enable them, and validation says so.

`records` is the generic template for every other persona. The app binds its own data:

```json
{
  "id": "forms",
  "template": "records",
  "label": "Forms",
  "description": "Forms this team filed.",
  "dataPoint": "list-forms-rows",
  "commandId": "filer",
  "columns": [{ "field": "form_title", "label": "Form" }, { "field": "$stage", "label": "Status" }]
}
```

`dataPoint` is a list data point with `operation: "rows"`; `commandId` is the command
action (by its `commandId`, or its slash trigger when it has none) whose runs fill the
list; `label` is required; `columns` (1 to 8 of the data point's `select` fields) is
optional and defaults to its first six fields. A persona can have any number of records
apps. A team sees only the rows its own runs made (pipeline cases its executions opened,
plus accepted committed record intents); a team that made nothing sees none. A records
app shows a table and has no action to hold back, so its connectors can only be optional.

Use `{ "id": "leads", "template": "workspace-view", "pageId": "leads" }` to open the
same Leads view as the persona sidebar. The page must contain one supported
`prospecting-workspace` component backed by a `relationship-lifecycle` workspace data
point. Use the existing app ID when replacing an older Studio app so its links keep
working. No `commandId` or new data point is needed. The view opens directly for the
selected team and uses the existing permissions, mailbox bindings and approval steps.

## Fields

- `id` unique slug (max 48), `template` one of `campaigns`, `leads`, `records`, `workspace-view`
  (`campaigns` and `leads` each once). At most 12 apps.
- `label` (max 60) and `description` (max 300) override the template's wording.
- `enabled: false` switches an app off but keeps its choices.
- `connectors` (max 8) **replaces** the template's connectors when present. Each has
  `toolkit` (the Composio toolkit slug, lowercase, for example `instagram`,
  `googlemeet`, `zoom`), optional `label`, `purpose` (max 200) and `required`.
  Omit `connectors` to keep the template's defaults.
- A persona that declares no `apps` keeps the campaigns and leads apps its workspaces
  already imply, so an older definition still works. Declaring `apps: []` means none.

## The registry

App definitions live in three places. Each is a copy: nothing stays linked, so changing
one persona's app never changes another's.

1. **The platform registry** (`STUDIO_APP_REGISTRY` in `chat-app-model`): the 15 apps
   the personas offer today, each a ready definition with the persona it came from.
   `campaigns` (Archer), `leads` (Lane), `forms` (Sherma), `seller-leads` and
   `buyer-leads` (Nest), `candidates` (Juno), `opportunities` (Lina), `restock-cases`
   (KAI), `filings` (Emil), `wardrobe` (Cole), `courses` (Boli), `scrap-cases`
   (Chakri), `purchases` (Paya), `community` (Mirav) and `planning-cycles` (Fabio).
   Every author sees it under Edit Persona → Experience → Studio Apps → **App
   registry**, and `gabriel_list_studio_apps` returns it as `platform`. It is read-only
   and ships with the platform: adding an app to it is a change to the shared model, not
   something an author or agent does at runtime.
2. **My saved apps**: the author's own registry (`/api/studio-apps/registry`, at most
   100, private to the author, shared across the author's own personas). **Save to my
   apps** on any app in the editor stores its definition without `id` or `enabled`;
   `gabriel_register_studio_app` does the same from an agent. Saving the same name
   replaces the earlier entry.
3. **The persona's own `studio.apps`**: what its Studio teams actually get.

**Add to this persona** (platform apps) and **Start from this** (saved apps) copy a
definition into the persona. A lifecycle app (`campaigns`, `leads`) needs that persona's
matching workspace. A records app is rebound to a list data point and command the
persona actually has (its own ids are kept when the persona has them, otherwise the
first list and command are used and the author is told to check); its `columns` travel
only while the bound data point still has those fields.

## Create and register your own app

Authors and agents can create any number of **records** apps over a persona's own lists,
and use the `campaigns` and `leads` templates where the persona has the workspace. A
genuinely new kind of app (its own screen rather than a table of a list) needs a new
template in `STUDIO_APP_TEMPLATES` and a renderer, which is platform code; do not fake
one with a records app when a table of rows does not fit.

1. **Look first.** Call `gabriel_list_studio_apps`: `templates` (with their default
   connectors), `platform` (the 15 ready apps) and `saved` (the author's own). Reuse one
   when it fits.
2. **Pick the data.** A records app needs a list data point with `operation: "rows"` and
   a `command` action (by `commandId`, or its slash trigger) whose playbook fills that
   list. Read the persona's `assets/chat-app.json` for both; the table shows only the
   rows a team's own runs made.
3. **Declare it** in `chatApp.studio.apps` of `assets/chat-app.json` (see Fields below).
   Give each connector a lowercase toolkit slug and a short `purpose`; keep connectors
   `required: false` unless the app's own actions cannot work without the account.
4. **Check it.** `node scripts/validate-chat-app.js assets/chat-app.json`, then
   `node scripts/build-chat-app.js` and `node scripts/build-chat-app.js --check`. Refresh
   the vendored `scripts/chat-app-model.cjs` first if the validator rejects `records`.
5. **Register it** so the author's other personas can start from it:

   ```json
   {
     "name": "Forms",
     "sourcePageId": "<the persona's page id, optional>",
     "app": {
       "template": "records",
       "label": "Forms",
       "description": "Every form this team prepares and files.",
       "dataPoint": "list-forms-rows",
       "commandId": "filer",
       "columns": [{ "field": "form_title", "label": "Form" }, { "field": "$stage", "label": "Stage" }],
       "connectors": [{ "toolkit": "googledrive", "purpose": "Keep a copy of each filed form in Drive.", "required": false }]
     }
   }
   ```

   Send it as the arguments of `gabriel_register_studio_app` (Persona Playground author
   token with `digital-twin:admin`). `app` has no `id`, no `enabled` and no credentials;
   the registry validates it with the same rules as the persona definition and answers 422
   with the reason when it is wrong. The author sees it under **My saved apps**.
6. **Publish the persona** as usual. Teams get the app after the workspace's **Check for
   updates**; each person connects their own accounts.

## What a team sees

Each team has an **Apps** tab beside Outputs with a tile per app. An app is on a team
once the team runs the app's playbook; the other tiles offer **Add to team**, which
uses the team's normal add-playbook flow. Opening an app shows the persona's own
workspace limited to that team's records, and a **Connectors** control listing each
connector's purpose, Required or Optional, and the signed-in person's status
(Connected, Needs reconnecting, Not connected, Not enabled by the author). Connect
opens the toolkit's sign-in; people connect their own accounts.

While any required connector is not connected, every action inside the app that
would start work or publish is held back and the connectors open instead. The server
enforces the same rule for a command started from a team for a record of the app's
workspace (409 `STUDIO_APP_CONNECTOR_REQUIRED`). It is not a rule on the playbook itself:
the Coach, MCP, the API and the team's Canvas can still start it. If the connections
cannot be read, nothing is held back.

## Featured apps

A team adds apps in its Apps tab → **Add app**, which has three tabs:

- **Featured** opens first. It lists the apps this persona needs in the viewer's country:
  the country of the flag in the page header (there is no country control). Each market
  layer the persona chose is one group, such as "Press release distribution" or "Grocery
  ordering". A country outside the 21 markets sees an empty Featured tab.
- **Public apps** is the whole public catalog for every country, with a country filter.
- **My apps** holds the private apps the signed-in person built with `connector-app-builder`.

`chatApp.studio.featuredApps` fills Featured:

```json
"featuredApps": {
  "apps": [{ "appId": "instagram" }, { "appId": "canva" }],
  "layers": [{ "layer": "pressRelease" }, { "layer": "grocery", "edition": "Household" }]
}
```

- `layers` are what teams see. Each layer is a market need; the platform fills it per
  country in `server/src/shared/connector-app-market-data.ts`, so the persona never lists
  countries or local services. Every layer and its services in each market are in the
  generated [featured app layers reference](featured-app-layers.md); the key list is also
  `STUDIO_FEATURED_APP_LAYERS` in the vendored model and `studioFeaturedApps.layers` in
  `references/chat-app-contract.json`.
- `apps` (at most 40) are public catalog IDs the persona uses in every market. Featured does
  not list them. They matter where a market cannot use one: China swaps blocked or unused
  apps (Instagram, Gmail, Google Calendar...) for local ones and India swaps TikTok for Moj.
  A chosen layer that lists the replacement shows it (Archer's `social` layer shows RED in
  place of Instagram in China).
- `edition` (at most 40 characters) labels an entry for one edition of a persona with
  several, such as KAI's Household and Store. Omit it when the entry serves every edition.
- `chatApp.studio.connectorApps.allowedAppIds` (at most 100 IDs) narrows Public apps **and**
  Featured. Leave it unset unless the persona must restrict apps; when set, it must contain
  every app the chosen layers bring in every market, or those apps vanish from Featured.
  `allowCustom: false` refuses private My apps in the persona's teams; `enabled: false`
  turns connector apps off for the persona (installs answer 403 `CONNECTOR_APPS_DISABLED`).
- A listed service (`provider: "directory"`) is for discovery. Installing it answers 422
  `CONNECTOR_APP_LISTED_ONLY`; a team builds it as one of My apps. Do not describe a listed
  service as connected.

## App plan for a new persona

Make the plan while proposing the data model in the interview, and declare it with the Chat
App (build order step 9). Through the gateway this contract is skill topic `studio-apps` and the
layer list is topic `featured-app-layers`. Any agent building a persona, including the Gabriel Operator
plugin, follows these steps so that teams find the right apps on day one. Nothing is installed
when a team is created: the team finds the planned apps on Featured and as Studio app tiles,
and each person connects their own accounts. Never claim an app was connected or installed
for a team.

1. **Write down the work.** List what the persona does and every outside service that work
   touches: where it publishes, sells, books, orders, files, hires, reports, gets paid or
   verifies someone. Describe the persona by its job, not by its first customer. Archer
   markets anything (a restaurant today, a festival tomorrow), so it needs press wires,
   event listings, printers and music licensing, never food delivery or table booking; those
   belong to KAI, which runs a household's and a grocery store's food.
2. **Sort each service into one place.**

   | The service is | Declare it as |
   | --- | --- |
   | The persona's own data, shown to each team | a `studio.apps` app (`campaigns`, `leads` or `records`) |
   | A global app the persona's playbooks call (Instagram, Gmail, Shopify) | a `studio.apps` connector (Composio toolkit slug) and a `featuredApps.apps` entry |
   | Something that differs by country (tax portal, grocery chain, press wire, music society) | the matching `featuredApps.layers` entry |
   | Needed somewhere but not in the catalog, or not connectable | step 5 |

3. **Choose layers.** Read the [layer reference](featured-app-layers.md) and choose every
   layer whose description matches the work, ordered as the work happens. A layer whose name
   matches a keyword but serves another kind of work is wrong. The personas' current choices
   are good patterns:

   | Persona and work | Layers |
   | --- | --- |
   | Archer, content creation and publishing | `creativeTools`, `social`, `localAds`, `messaging`, `pressRelease`, `eventPromotion`, `printMarketing`, `musicRights` |
   | KAI, household food and grocery stores | `grocery` (Household), `delivery`, `nutrition` (Household), `recipes` (Household), `reservations` (Household), `foodLoss` (Store) |
   | Sherma, forms, tax and filings | `taxPortal`, `eInvoicing`, `eID`, `tenders`, `bookkeeping`, `companyRegistry`, `eSign` |
   | Lina, recruiting | `jobs`, `ats`, `companyRegistry`, `messaging` |
   | Emil, logistics | `customs`, `portCommunity`, `freight`, `transportDocs` |
   | Nest, real estate | `property`, `landRegistry` (Selling), `eSign`, `messaging`, `maps` |
   | Nora, banking | `creditBureau`, `openBanking`, `coreBanking`, `idv`, `eID`, `regulator`, `companyRegistry`, `eSign` |
   | Lane, chief of staff | `companyRegistry`, `startupData`, `events`, `messaging` |
   | Juno, dating | `messaging`, `reservations`, `events`, `maps` |
   | Mirav, neighborhood | `messaging`, `schools` (Schools), `schoolPay` (Schools), `culture` (Schools), `weather`, `maps`, `events` |
   | Boli, children's learning | `schools` (Schools), `payRail` (Parents) |
   | Cole, fashion | `resale` (Home), `fashion` (Retail), `storefront` (Retail) |
   | Fabio, manufacturing | `erp`, `mes`, `eInvoicing` |
   | Paya, shopping | `marketplaces`, `tickets`, `priceCompare`, `payRail`, `bookkeeping` (Business) |
   | Chakri, recycling | `messaging`, `payRail`, `wasteRegistry` (Business), `metalPrices` (Business), `bookkeeping` (Business), `maps` |

   A word in brackets is that layer's `edition`; a layer without one serves every edition.

4. **Check every market.** For each of the 21 markets, read the chosen layers' lines in the
   reference (or, in the platform repository, call `resolveFeaturedConnectorApps(featured,
   market)` from `server/src/shared/connector-app-markets.ts`). The persona's core needs
   should appear in every market. Note each empty layer per market; never fill a gap with an
   unrelated app.
5. **Close real gaps.**
   - **The catalog lacks a service, or a layer lacks one for a market.** This is a platform
     change, made in the platform repository (not the persona repository) and reviewed like
     code. Without a platform checkout (for example from the plugin), report the service's
     name, website, markets and layer to the platform team instead of these steps:
     1. Confirm the service is alive and the domain right: the site loads, DNS resolves,
        recent news. A defunct service (Farmy went bankrupt in 2026, Restu closed in 2021)
        or one that left a market (Too Good To Go in Czechia) stays out.
     2. Add a `listed(...)` row (id, name, category, access, view, markets, personas) to
        `server/src/shared/connector-app-directory.ts`, in its category in alphabetical order.
     3. Add the id to the layer's market in `server/src/shared/connector-app-market-data.ts`.
        A new kind of need gets a new layer: its key in `STUDIO_FEATURED_APP_LAYERS`
        (`app/shared/utils/chat-app-model.ts`), a `studioFeaturedApps.layers` entry in
        `server/skills/chat-app-builder/references/chat-app-contract.json`, and services for
        every market that has one. Never change a layer other personas use to suit one
        persona; add a layer instead.
     4. Add its mark to `app/shared/content/connector-app-logos.json` (`name`, and `source`:
        the official logo URL or the site's favicon) and run
        `node scripts/sync-connector-app-logos.mjs`, then `--check`. Marks are stored
        locally; opening Studio never contacts a logo service.
     5. Run `node scripts/sync-chat-app-model.mjs` (it regenerates the layer reference and the
        vendored model) and `server/src/shared/connector-app-markets.test.ts`.
     6. Copy the refreshed `scripts/chat-app-model.cjs` and the contract's
        `studioFeaturedApps` into every persona repository that uses a new layer.
   - **A team must connect to it.** A listed service, or any service with a remote HTTPS MCP
     but no public connection, becomes a private app built with the `connector-app-builder`
     skill, signed in as the person who will use it. It joins that person's My apps and
     installs into their team. It is never part of the persona definition: other people do
     not inherit it, each builds their own, and no agent can publish it to everyone.
   - **Neither exists.** Say so in the summary; do not invent a connector or a catalog entry.
6. **Declare and validate** in the persona repository: `chatApp.studio.featuredApps` and
   `studio.apps` in `assets/chat-app.json`. Refresh the vendored `scripts/chat-app-model.cjs`
   and `references/chat-app-contract.json` from the platform when they lack a layer. Run
   `node scripts/validate-chat-app.js assets/chat-app.json`, `node scripts/build-chat-app.js`
   and `node scripts/build-chat-app.js --check`, then commit, push and publish the workspace
   (`node scripts/publish-workspace.js publish` refuses uncommitted changes). Teams see the
   change after the editor's **Pull latest** and the workspace's **Check for updates**.
7. **Report** what Featured shows per market, which layers are empty where, and every private
   app built, for whom.

## Rules for agents

- Never put credentials or account identifiers in `studio.apps`; connections are
  per person and live with the toolkit provider.
- Never list countries, or local services in `featuredApps.apps`, to fake a market; choose
  layers. Never put a private My apps ID in a persona definition.
- Do not claim a connector works because a toolkit slug is listed: a toolkit must be
  published for the persona and each person must connect their own account.
- Keep `composioEnabledToolkitSlugs` in the persona's chat config in step with the
  connectors you require; enabling a toolkit also exposes its tools to the persona's
  chat, so do it deliberately.
- Validate with the persona's vendored `scripts/validate-chat-app.js`, rebuild the
  projection with `node scripts/build-chat-app.js`, and refresh the persona's
  vendored `scripts/chat-app-model.cjs` from the platform first: an older copy
  rejects `studio.apps`.
