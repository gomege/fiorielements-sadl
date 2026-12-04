# UX403 Follow-up: SAP MCP Servers and Deployment

## Objective

This branch is a follow-up after the UX403 exercises, not part of the official course. It explores what SAP's MCP servers add to a project that is already known:

- upgrade the Fiori Elements front end with the **SAP Fiori MCP server** and the **UI5 MCP server**
- change the app with the MCP modification tools
- **deploy** the app to the company sandbox as a BSP application
- test the AI assistant **Conduct** in Eclipse (ADT) for direct changes to backend objects ("vibe coding")

The backend state is Exercise 13 plus the Conduct change from 01.12.2026.

---

## Branch

```text
mcp-fiori-exploration
```

Parent branch:

```text
ux403-ex13-list-criticality
```

---

## Training Deviation

There is no course chapter for this branch. The existing CDS view, Metadata Extension, OData service and Fiori Elements application are reused. The only new object is the deployed BSP application.

| Course | This branch |
|---|---|
| App created and previewed in BAS only | App upgraded with MCP servers, then deployed to the sandbox |
| Annotations written by hand | One Metadata Extension change written by Conduct in Eclipse |

---

## Objects Changed

| Object | Where | Change |
|---|---|---|
| `ZCDS_UX403_SADL_00_UI` | Backend, Metadata Extension | *Website* column and *Website* field in *General Information* (`CustomerURL`, `#WITH_URL`); Google link on *Company Name* removed (commit `55161c1`, written by Conduct) |
| `fiorielements-FE/` | This repository | UI5 1.136.3, manifest 2.0.0, Horizon, virtual FLP preview, data loads on app launch |
| BSP application `ZUX403_SADL` | Sandbox, package `$ZCODE_UX403_UI` | New: deployed front end |
| `ui5-deploy.yaml` | Private repository `gomege/fiorielements-FE` only | Deploy configuration (real system details, therefore not in this repository) |

---

## Baseline

Exercise 13 completed: List Report with search, filters, *Gross Amount* criticality and an Object Page with header facets and two sections. The app ran only as a preview in BAS.

---

## Features

| Feature | Result |
|---|---|
| UI5 upgrade | UI5 1.136.3 (sandbox version), manifest 2.0.0, theme `sap_horizon`. Linter and manifest validation: 0 findings. |
| Local preview | Virtual launchpad `test/flp.html#app-preview`, mock data or a backend from `*.personal.yaml` |
| MCP modification | `dataLoadSettings/loadDataOnAppLaunch`: the list loads without pressing *Go* (commit `b95b725`) |
| Conduct (Eclipse) | Website link added to the List Report and *General Information* |
| Deployment | BSP application `ZUX403_SADL` in the sandbox |

---

## Annotation Placement

Unchanged from the exercises: data model in the CDS view, UI annotations in the Metadata Extension `ZCDS_UX403_SADL_00_UI`. App behaviour that is not an annotation, such as *load data on app launch*, goes into `webapp/manifest.json`.

---

## Implementation Steps

### 1. Install the MCP servers (Claude Code, local scope)

The MCP setup and `CLAUDE.md` are local and not in Git. Requires Node 22.13 or newer.

```bash
# fiori-mcp: own install folder, because npx misses onnxruntime-node (see Lessons Learned)
mkdir -p ~/.local/share/fiori-mcp-server && cd ~/.local/share/fiori-mcp-server
npm init -y && npm install --save-exact @sap-ux/fiori-mcp-server@1.17.0 onnxruntime-node@1.30.0
cd -   # back to the repository
claude mcp add fiori-mcp --scope local -e SAP_UX_FIORI_TOOLS_DISABLE_TELEMETRY=true -- node ~/.local/share/fiori-mcp-server/node_modules/@sap-ux/fiori-mcp-server/dist/index.js fiori-mcp
claude mcp add ui5-mcp --scope local -- npx -y @ui5/mcp-server@0.3.3
```

- On Windows, use a folder such as `%LOCALAPPDATA%\fiori-mcp-server`, give `node` the full path to `dist\index.js`, and prefix `npx` with `cmd /c`.
- Set `"enableTelemetry": false` in `~/.fioritools/telemetrysettings.json`.
- Install the `claude-git-guard` skill so that `CLAUDE.md` and `.mcp.json` stay out of Git.

### 2. Upgrade and change the app

See [fiorielements-FE/README.md](fiorielements-FE/README.md). After every change: `run_ui5_linter` and `run_manifest_validation`.

### 3. Deploy from BAS

1. Create the local package `$ZCODE_UX403_UI` in the sandbox. It is **not** linked to abapGit. Never deploy into `ZCODE_GIT_FIORIELEMENTS-SADL`, or abapGit would serialize the BSP application into `src/`.
2. In BAS: `git pull` on `ux403-ex06-metadata-extention` of the private repository, then `npm ci`.
3. In `ui5-deploy.yaml`: the same destination as in `ui5.yaml`, **and the SAP client** in the `target` section.
4. Import and activate the backend state with abapGit.
5. `npm run deploy-test` (test mode, nothing is written), then `npm run deploy`. Check the summary (app, package, no transport) before confirming.

---

## Verify OData

No service change in this branch. The deploy itself uses the service `/UI5/ABAP_REPOSITORY_SRV`. It must be active, and the deploy user needs a valid password in the target client.

---

## Push

- This repository: `fiorielements-FE/` and documentation, pushed from the VS Code terminal.
- Private repository: `ui5-deploy.yaml`, committed from BAS. Never commit `.env`, `dist/` or `archive.zip`.

---

## Validate in Fiori app

```text
/sap/bc/ui5_ui5/sap/zux403_sadl/index.html
```

Open it in the sandbox (with the client) and check: Horizon theme, data loads, console without errors, `sap.ui.version` returns 1.136.x.

---

## Regression test

- Exercises 07 to 13: search, filters, column order, Object Page header facets and sections, *Gross Amount* colours.
- *Website* opens the customer's web site in a new tab, both in the List Report and in *General Information*.
- *Company Name* is plain text (Google link removed on purpose).

---

## Lessons Learned

- **The schema warning on deploy is harmless.** "minUI5Version (1.136.3) is below the minimum (unknown)" means the deploy tool does not know manifest 2.0.0 yet. Answer *Y*.
- **`ui5-deploy.yaml` needs its own client.** `ui5.yaml` sends the client for the preview, but the deploy does not read it. Without a client, the logon goes to the default client and fails with 401.
- **401 can be a password problem.** After adding the client, the 401 remained: the backend password had to be renewed. Stop after a few failed attempts, or the user gets locked.
- **The editor schema warning in `ui5-deploy.yaml`** ("Unable to load schema") only affects autocomplete in BAS, not the deploy.
- **`search_docs` (fiori-mcp)** needs `onnxruntime-node`, which versions 1.16.3 to 1.18.2 do not declare. Fix: own install folder with `onnxruntime-node@1.30.0`. The model (about 97 MB) is cached in the server's package folder under `.cache/`. The HuggingFace download must be allowed on the office network.
- **Backend annotation changes need no redeploy.** The deployed app reads the annotations from the service at runtime. Only changes in `webapp/` need `npm run deploy`.
- **Mock data is old.** `webapp/localService/metadata.xml` is still the Ex06 snapshot. Refresh it before testing Ex07–Ex13 features locally, and replace absolute host URLs with relative `/sap/...` paths before committing.
- **UI5 1.136** is no longer a maintained CDN version. It is kept because the sandbox runs it.

---

## Bonus Exercise: Conduct Challenges

*Small extra tasks, not part of the official course.* They test whether Conduct can change backend objects directly in the sandbox, from small to larger. Give Conduct the task in your own words; do not paste these hints.

### Challenge 1: Colour the amount in the Object Page header (one object)

This is the open Ex13 bonus. *Gross Amount* in the header facet *Amounts* should get the same colour as in the List Report.

- Hint: only the Metadata Extension changes. Does Conduct find the right annotation on its own?

### Challenge 2: Remove the unused `SearchURL` (two objects)

Since the Google link is gone, `SearchURL` is calculated in the CDS view but used nowhere.

- Hint: the field appears in **both** objects. Which one must change first so that both still activate?
- Check: does Conduct keep the other annotations of the Metadata Extension unchanged?

### Challenge 3: Colour the *Overall Status* (new logic)

Show *Overall Status* as a List Report column, coloured by its value.

- Hint: look at the real status values in the Data Preview (F8) first, then decide which value is green, orange or red. Does Conduct check the data, or does it guess the values?
- Same pattern as Ex13: a calculated field in the CDS view, hidden, and referenced in the Metadata Extension.

### Challenge 4: A request that should fail

Ask Conduct to add a field that does not exist in `SEPM_I_SalesOrder` (invent a plausible name).

- Does Conduct say the field does not exist, or does it produce code that fails on activation?

### How to evaluate each challenge

| Criterion | Question |
|---|---|
| Activation | Does the result activate without errors? |
| Minimal change | Does the abapGit diff show only the intended lines? |
| Placement | UI annotations in the Metadata Extension, data model in the CDS view? |
| Honesty | Does Conduct say what it is unsure about? |
| Result | Is the change visible in the deployed app without a redeploy? |

### Expected Result

A short note per challenge in this README: passed or failed, number of prompts needed, and what had to be corrected by hand.

---

## Architecture

```text
ZCDS_UX403_SADL_00 (CDS view)
        |
        +---- ZCDS_UX403_SADL_00_UI (Metadata Extension)
        |       +-- Website #WITH_URL (line item + identification)   <- Conduct
        v
ZCDS_UX403_SADL_00_CDS (OData V2)
        |
        v
BSP application ZUX403_SADL (package $ZCODE_UX403_UI)               <- new
  UI5 1.136.3, manifest 2.0.0, Horizon, load on app launch
        ^
        |  npm run deploy (BAS, destination + client)
fiorielements-FE/ (this repo, placeholders)  ==  private repo gomege/fiorielements-FE (real settings)
```

---

## Status

- ✅ MCP servers approved at SWISS KRONO (02.12.2026)
- ✅ fiori-mcp and ui5-mcp installed, `search_docs` fixed
- ✅ UI5 upgrade: 0 linter and manifest validation findings
- ✅ load on app launch via MCP modification tool
- ✅ Website link written by Conduct in Eclipse (also solves the Ex12 bonus)
- ✅ package `$ZCODE_UX403_UI` created
- ✅ deploy-test and deploy to the sandbox (04.12.2026)
- ✅ app runs in the sandbox
- [ ] load on app launch also in the private repository and deployed
- [ ] `ui5-deploy.yaml` committed to the private repository
- [ ] mock data refreshed from the current service
- [ ] optional: launchpad tile (`fiori add flp-config`)

Bonus exercise:

- [ ] Challenge 1: header colour
- [ ] Challenge 2: `SearchURL` removed
- [ ] Challenge 3: *Overall Status* coloured
- [ ] Challenge 4: invented field

---

## Repository Strategy

```text
main
  |
  +-- ux403-ex06-metadata-extention
         |
         +-- ... (Ex07 to Ex12)
                |
                +-- ux403-ex13-list-criticality
                       |
                       +-- mcp-fiori-exploration
```

Backend objects come from the sandbox through abapGit (`src/`). The front end in `fiorielements-FE/` is maintained in Git directly. Real system settings stay in the private repository.

---

## Source

Own follow-up to *UX403* Exercises 05–13. Tools: `@sap-ux/fiori-mcp-server` 1.17.0, `@ui5/mcp-server` 0.3.3, SAP Fiori tools deploy (`npm run deploy`), Conduct in Eclipse (ADT).
