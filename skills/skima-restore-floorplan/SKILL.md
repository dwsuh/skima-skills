---
name: skima-restore-floorplan
description: "Convert a floor plan image or scan into an editable CAD drawing (DXF) and a 3D model. Reconstruct walls, rooms, openings and sanitary fixtures including urinals, toilets, basins, cubicles and shower enclosures, built-in wardrobes, kitchen base cabinets and cooktops. Restored rooms include interior elevations. Door and window marks on the plan link to the corresponding schedules. Furniture modeling is optional."
---

# Skima — Floor plan image to editable CAD and 3D

Ask for the complete floor plan image if it is missing. Pass known dimensions and units in the brief. Flag uncertain scale and openings for review. Set includeFurniture only when the user requests furniture modeling.

To start a new building from text alone, use Skima MCP (cad.modeling.session.create). The Drawing API requires one source file per AI workflow. A prompt supplements the file. For drawings from explicit geometry, submit a JSON model without AI.

Check walls, openings and fixed fixtures against the source. Review uncertain placements before using the drawings.

One source file per request. Maximum sizes by format are .jpg (10485760 bytes), .jpeg (10485760 bytes), .png (10485760 bytes), .webp (10485760 bytes).

Optional `language` defaults to `en`. The optional `prompt` accepts up to 20000 characters.

`includeFurniture` defaults to `false`. Fixed fixtures and built-ins are included. Only request movable furniture on an eligible paid plan.

Example field values for multipart/form-data. Attach the actual file as binary and send each remaining value as a separate form field.

```json
{
  "operation": "restore_floorplan",
  "file": "plan.png",
  "includeFurniture": "false",
  "language": "en",
  "prompt": "Convert this apartment floor plan image into editable CAD and a 3D model."
}
```

## Member families

Check `operations[].memberTopics` for the current file workflow. Use only relevant families supported by the brief and evidence.

- **Read from a floor plan** — Spaces and storey boundaries · Structural slabs and terraces · Slab openings and courtyards · Columns and grids · Wall bodies and junctions · Swing, sliding and folding doors · Windows, glazing and jambs · Louver blades and fixings · Stair flights and slab landings · Room floor and wall finishes · Furniture sets, shelving and workstations · Kitchen runs, storage, wardrobes and vanities · Sanitary fixtures, cubicles and showers · Ramps and grade transitions · Materials and texture references · Primitives, profiles and meshes

- **Read with optional furniture modeling when requested and available** — Custom furniture parts · Joinery assemblies and fronts

## When to use

- Convert this apartment floor plan image into editable CAD and a 3D model.
- Can you turn a scanned floor plan into a DXF drawing?
- Turn this image into an editable floor plan.

## Connect and submit

One file workflow can run per account. On generation_already_running, report the existing work and stop. Do not submit again automatically or supply a substitute design, diagram, model or drawing.

For optional source attribution, pass the `Skima-Visit-Id` response header from this skill as `skima_visit_id` when starting one device or PKCE connection within 3600 seconds. Omit it to keep the visit separate. It grants no permissions.

Confirm permission to upload the file to Skima and, on paid plans, use account credits. If the user already has a job, read its status first. If using the connected [Skima MCP server](https://skima.archi/api/ai/cad/mcp), follow its advertised tools and approval prompts. The operation below is a Drawing API form value. Use one submission channel per request.

1. For the [Drawing API](https://skima.archi/developers/guide.md), set `SKIMA_BASE_URL=https://skima.archi` and discover member OAuth at `https://skima.archi/.well-known/oauth-protected-resource/v1`. Follow the [member authorization guide](https://skima.archi/developers) with scopes `cad.read cad.write`. Reuse or refresh the existing connection for this member and client. For a first device connection, show the complete `verification_uri_complete` link including its fragment and the `user_code` for comparison. The member signs in or verifies their email, then reviews and approves in the browser without typing a code. Keep credentials out of chat. Send the API bearer token only to https://skima.archi.

2. POST `/v1/projects` with no body. With the returned `projectId`, GET `/v1/projects/{projectId}/capabilities`. Check `canWrite`, `workflowAccess`, the enabled operation, file type and download limits. Free accounts get one trial per operation (trialRemaining), with the ground floor only for interior plans in architectural design and no movable furniture. Check model allowance and credits for paid accounts. Stop if the project does not allow this request.

3. After authorization for any AI charges, use a unique `Idempotency-Key` header and POST `/v1/projects/{projectId}/workflows` as `multipart/form-data` with `operation=restore_floorplan` and the original `file`. Optional fields are `prompt` (up to 20000 characters) and `language` (en or ko).

4. For a transfer retry reuse the same key, fields, file name and bytes. After HTTP 202, save the job ID and GET the returned `url` every 5–15 seconds while queued or running. Respect `Retry-After`.

## Deliver results

For `completed` or `partial`, check `review`, `pendingStoreys` and `finalReview`. Report any missing work. For `interrupted`, report the saved stage and error before considering a retry.

Offer only the returned `artifacts` (PDF, DXF, GLB). GET each requested artifact URL with the same account. Use a distinct `Idempotency-Key` per download and reuse it for retries.

[OpenAPI 2.17.0](https://skima.archi/openapi.json) · [Capabilities](https://skima.archi/v1/capabilities)
