# Next Steps: Exploring the SAP Fiori MCP Server

Handover note, 01.12.2026. Branch `mcp-fiori-exploration`, created from `ux403-ex13-list-criticality`.

## Goal

Explore the benefits of SAP's MCP servers on this project, starting with
[`@sap-ux/fiori-mcp-server`](https://github.com/SAP/open-ux-tools/tree/main/packages/fiori-mcp-server).
Nothing is installed yet.

## What the server offers (from its README, not yet tested)

| Area | Tools |
|---|---|
| Documentation | `search_docs`: Fiori elements, annotations, UI5, Fiori tools docs |
| Find apps and systems | `list_fiori_apps`, `list_sap_systems` |
| Create apps | `download_odata_service_metadata`, then `generate_fiori_app_odata` |
| Change existing apps | `list_functionality` → `get_functionality_details` → `execute_functionality` (pages, controller extensions, `manifest.json` settings) |

Also recommended alongside it: `@ui5/mcp-server`. (`@cap-js/mcp-server` is for CAP projects, not relevant here.)

## Open decisions

- [ ] Is the tool approved at SWISS KRONO? Check with Group Information Security / Legal-DPO.
- [ ] App source: **A** = generate a new local app with the MCP server (recommended), or **B** = copy the existing BAS app into this repo.

## Steps

1. Install the server for this project only, with a pinned version and telemetry off (`SAP_UX_FIORI_TOOLS_DISABLE_TELEMETRY=true`). Keep `.mcp.json` out of git.
2. Try `search_docs` first (no system access needed), with Ex08–Ex13 topics such as criticality and header facets.
3. Generate a Fiori Elements app for `ZCDS_UX403_SADL_00_CDS` into `app/`. abapGit only reads `src/`. This needs a saved system connection (VS Code extension *Connection Manager for SAP Systems*) or a `metadata.xml` from `/sap/opu/odata/sap/ZCDS_UX403_SADL_00_CDS/$metadata`.
4. Change the app with the three modification tools, for example enable initial load or add a page. Compare with the BAS app.
5. Replace this file with a `README.md` in the usual exercise structure.

## Notes

- Telemetry is on by default. On first use, `search_docs` downloads an embedding model (about 86 MB) from HuggingFace.
- Never put SAP credentials or tokens into chat, files or the remote URL.

## Open points from Ex13

- Was removing the Google link on *Company Name* intentional? Commit `55161c1` added a *Website* column with `CustomerURL` instead. If yes, update the Ex13 regression step.
- Tick the Ex12 bonus (customer web site as a link) and add a note to the Ex13 README?
