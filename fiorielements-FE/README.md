# fiorielements-FE: Fiori Elements App (UI5 front end)

SAP Fiori Elements List Report (OData V2, app ID `ztrainsadl.basicsadl`) that consumes the OData service `ZCDS_UX403_SADL_00_CDS` from the backend in `../src/`.

## Origin

- Generated in SAP Business Application Studio with the Fiori tools List Report/Object Page template.
- Imported from the former repository `gomege/fiorielements-FE`, branch `ux403-ex06-metadata-extention` (last front-end change), **without its Git history**.
- From Exercise 07 to 13, only the backend changed (CDS view and metadata extension). The app itself was untouched and picks up the new annotations from the service at runtime.

## UI5 version and tooling (since 02.12.2026)

| Item | Value |
|---|---|
| Target system | SWISS KRONO company sandbox (S/4HANA 2025, SAPUI5 1.136, at least 1.136.3). This is the only deployment target. |
| `minUI5Version` | `1.136.3`. The local preview uses this version automatically. |
| Manifest | Version `2.0.0` |
| Theme | `sap_horizon` |
| Local launchpad | Virtual `test/flp.html#app-preview`, provided by the `fiori-tools-preview` middleware. The old generator files in `webapp/test/` were removed. |
| Node.js | **22.13 or newer**, required by `@sap/ux-specification` (`UI5-1.136`) |

UI5 1.136 is no longer on SAP's list of maintained CDN versions (as of 12.2026: 1.120 and 1.148 LTS, 1.151, 1.154). It is still used because the target system runs it. Raise `minUI5Version` only after the sandbox system has been upgraded.

Checks after every change: `run_ui5_linter` and `run_manifest_validation` (UI5 MCP server). On 02.12.2026, both reported 0 findings.

## How this folder differs from `src/`

| Folder | Content | Maintained by |
|---|---|---|
| `../src/` | ABAP/CDS objects | **abapGit only**. Never edit by hand. |
| `fiorielements-FE/` | UI5 app (`webapp/`, `ui5*.yaml`, `package.json`) | **Git directly**. abapGit ignores this folder (starting folder is `/src/`). |

## Backend connection: kept out of Git

The `ui5*.yaml` files contain **placeholders** instead of real system details:

```yaml
backend:
  - path: /sap
    url: https://<backend-host>:<port>
    client: '<client>'
    destination: <bas-destination>
```

To run against a real system:

1. Copy the YAML you need, e.g. `ui5.yaml` → `ui5.personal.yaml`. Files named `*.personal.yaml` are ignored by Git.
2. Fill in the host, client and BAS destination of the system you want to use (company sandbox or IDES).
3. Start with `npx fiori run --config ./ui5.personal.yaml --open "test/flp.html#app-preview"`.

The SAP client is no longer in the start URLs. The `client` value of the proxy configuration supplies it.

Never commit host names, clients, destinations, user names or credentials.

## Run with mock data

```bash
npm install
npm run start-mock
```

This opens `test/flp.html#app-preview` and uses `webapp/localService/metadata.xml` and the annotation file `ZCDS_UX403_SADL_00_CDS_VAN.xml`. Both are snapshots from **Exercise 06**. Refresh them from the current service (`$metadata` and the annotation document) to see the Ex07–Ex13 features in mock mode. Afterwards, replace any absolute host URLs in `metadata.xml` with relative `/sap/...` paths before committing.

## Annotations

- The backend metadata extension `ZCDS_UX403_SADL_00_UI` is the main source of UI annotations.
- `webapp/annotations/annotation.xml` is the local annotation file. Local annotations override backend annotations for the same term. In Exercise 06, the local `UI.LineItem` copy was removed, so the columns come from the backend.

## Lessons learned in Exercise 06

- Local annotations take precedence over backend annotations for the same term.
- Keeping UI annotations only in the backend metadata extension avoids duplicated definitions.

```text
CDS view → Metadata extension → OData service → Fiori Elements app
```
