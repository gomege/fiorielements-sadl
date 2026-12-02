# Next Steps: SAP MCP Servers and Deployment

Handover note, updated 03.12.2026. Branch `mcp-fiori-exploration`, created from `ux403-ex13-list-criticality`.
Continue from here on any computer. This file, `fiorielements-FE/README.md` and the private repository are the complete state.

## Where things stand

| Item | Status |
|---|---|
| MCP servers approved at SWISS KRONO | Yes (confirmed by the user, 02.12.2026) |
| Front end in this repo | `fiorielements-FE/`, imported without history; system details replaced by placeholders |
| UI5 upgrade with the MCP servers | Done: UI5 1.136.3, manifest v2, Horizon, virtual FLP preview. Linter and manifest validation report 0 findings. |
| Private BAS repository `gomege/fiorielements-FE` | Branch `ux403-ex06-metadata-extention` contains the same upgrade, with the real system settings, and works in BAS against the sandbox (tested 03.12.2026) |
| Deploy configuration | `ui5-deploy.yaml` committed **only in the private repository**: app `ZUX403_SADL`, package `$ZCODE_UX403_UI`, no transport |
| Deployment | **Open.** The package `$ZCODE_UX403_UI` does not exist yet. |

## Next step: deploy (from BAS, any computer)

BAS runs in the browser, so the dev space is the same on every computer.

1. Create the package `$ZCODE_UX403_UI` in the sandbox. It is a local `$` package and is **not** linked to abapGit. Never deploy into `ZCODE_GIT_FIORIELEMENTS-SADL`, or abapGit would serialize the BSP app into `src/`.
2. In BAS: `git pull` on `ux403-ex06-metadata-extention`, then `npm ci`.
3. The destination in `ui5-deploy.yaml` was corrected in BAS to match the one in `ui5.yaml`.
4. Make sure the Ex13 backend state is imported into the sandbox with abapGit and activated.
5. `npm run deploy-test` (test mode: nothing is written), then `npm run deploy`. Check the summary before confirming.
6. Test `/sap/bc/ui5_ui5/sap/zux403_sadl/index.html` in the sandbox. A launchpad tile is optional and a separate step (`fiori add flp-config`).
7. Commit anything BAS generates to the private repository only.

## Setting up Claude Code on another computer

The MCP setup and `CLAUDE.md` are local and are not in Git.

1. Clone this repository and switch to `mcp-fiori-exploration`.
2. Install the `claude-git-guard` skill and protect the repo.
3. Copy your local `CLAUDE.md` into the repository folder. It is ignored by Git.
4. Register the MCP servers, local scope, with Node 22.13 or newer:
   ```bash
   # fiori-mcp: own install folder, because npx misses onnxruntime-node (see Known issues)
   mkdir -p ~/.local/share/fiori-mcp-server && cd ~/.local/share/fiori-mcp-server
   npm init -y && npm install --save-exact @sap-ux/fiori-mcp-server@1.17.0 onnxruntime-node@1.30.0
   cd -   # back to the repository
   claude mcp add fiori-mcp --scope local -e SAP_UX_FIORI_TOOLS_DISABLE_TELEMETRY=true -- node ~/.local/share/fiori-mcp-server/node_modules/@sap-ux/fiori-mcp-server/dist/index.js fiori-mcp
   claude mcp add ui5-mcp --scope local -- npx -y @ui5/mcp-server@0.3.3
   ```
   On Windows, use a folder such as `%LOCALAPPDATA%\fiori-mcp-server`, give `node` the full path to `dist\index.js`, and prefix `npx` with `cmd /c`. If the default Node is older than 22.13, point the servers to a newer Node.
   Also set `"enableTelemetry": false` in `~/.fioritools/telemetrysettings.json`.
5. In `fiorielements-FE/`: `npm ci`, then `npm run start-mock`.

## Known issues

- `search_docs` (fiori-mcp) **fixed on 02.12.2026**. Cause: versions 1.16.3 to 1.18.2 need `onnxruntime-node` but do not declare it, so `npx` never installs it (`Cannot find module 'onnxruntime-node'`, visible only with `LOG_LEVEL=debug`). Fix: separate install folder with `onnxruntime-node@1.30.0`, which matches the bundled transformers 4.3.2 (about 400 MB including the model). The model (about 97 MB) is cached in the server's package folder under `.cache/`, not in `~/.cache/huggingface`. The HuggingFace download must be allowed on the office network.
- The mock data `webapp/localService/metadata.xml` is still the Ex06 snapshot. Refresh it from the current service before testing the Ex07–Ex13 features locally, and replace absolute host URLs with relative `/sap/...` paths before committing.
- SAP no longer lists UI5 1.136 as a maintained CDN version. It is kept because the sandbox runs 1.136.

## Open points from Ex13

- Was removing the Google link on *Company Name* intentional? Commit `55161c1` added a *Website* column with `CustomerURL` instead. If yes, update the Ex13 regression step.
- Tick the Ex12 bonus (customer web site as a link) and add a note to the Ex13 README?

## Later

- Replace this file with a `README.md` in the usual exercise structure.
- Try the MCP modification tools on the app, for example `dataLoadSettings/loadDataOnAppLaunch`.
