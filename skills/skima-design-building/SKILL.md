---
name: skima-design-building
description: "Design a building from an exterior photo or AI rendering, review the proposed layout and generate a 3D model, floor plans, elevations and sections after approval. Interior layouts and dimensions hidden from view are design assumptions. Floor plans include sanitary fixtures including urinals, toilets, basins, cubicles and shower enclosures, built-in wardrobes, kitchen base cabinets and cooktops by default. Furniture modeling is optional."
---

# Skima — Building design from an exterior photo or rendering

Ask for an exterior photo or rendering if it is missing. Include the requested use, storeys and constraints in the brief. Label inferred dimensions and unseen areas as assumptions. Set includeFurniture only when the user requests furniture modeling.

To start a new building from text alone, use Skima MCP (cad.modeling.session.create). The Drawing API requires one source file per AI workflow. A prompt supplements the file. For drawings from explicit geometry, submit a JSON model without AI.

Review the proposed floors before approval. Check pendingStoreys and finalReview for incomplete floors or unresolved openings.

One source file per request. Maximum sizes by format are .jpg (10485760 bytes), .jpeg (10485760 bytes), .png (10485760 bytes), .webp (10485760 bytes).

Optional `language` defaults to `en`. The optional `prompt` accepts up to 20000 characters.

`includeFurniture` defaults to `false`. Fixed fixtures and built-ins are included. Only request movable furniture on an eligible paid plan.

Example field values for multipart/form-data. Attach the actual file as binary and send each remaining value as a separate form field.

```json
{
  "operation": "design_building",
  "file": "exterior.jpg",
  "includeFurniture": "false",
  "language": "en",
  "prompt": "Design a two-storey library from this exterior photo and produce a 3D model and architectural drawings."
}
```

## Member families

Check `operations[].memberTopics` for the current file workflow. Use only relevant families supported by the brief and evidence.

- **Design from a brief and exterior reference** — Spaces and storey boundaries · Structural slabs and terraces · Slab openings and courtyards · Columns and grids · Beams and frame connections · Wall bodies and junctions · Wall build-up and cladding · Flat roof layers · Parapet core and layer returns · Folded and solid coping · Gable, hip and shed roofs · Roof framing and truss joints · Roof closures and junctions · Eaves, verges and flashings · Roof drainage · Skylights and curbs · Direct roofs and canopy plates · Swing, sliding and folding doors · Windows, glazing and jambs · Window and curtain walls · Facade bands and terminations · Louver blades and fixings · Stair flights and slab landings · Straight and arc stairs, treads and posts · Stair guards and handrails · Tiered seating · Lift and service shafts · Lift cars, guides and landing doors · Railings, fences and gates · Freestanding and attached canopy assemblies · Room floor and wall finishes · Furniture sets, shelving and workstations · Kitchen runs, storage, wardrobes and vanities · Sanitary fixtures, cubicles and showers · Site grade, paving and decks · Ramps and grade transitions · Planter walls, base and soil · Planting areas, trees and supports · Water and basin edges · Materials and texture references · Primitives, profiles and meshes · Instances, generic assemblies and relations

- **Read with optional furniture modeling when requested and available** — Custom furniture parts · Joinery assemblies and fronts

Check `sectionDetails` for possible enlargements. The cut and available space determine placement.

## When to use

- Design a two-storey library from this exterior photo and produce a 3D model and architectural drawings.
- Use this AI-generated rendering to propose floor plans, elevations and sections.
- Propose a layout for each floor of the building in this picture and let me review it.

## Connect and submit

One file workflow can run per account. On generation_already_running, report the existing work and stop. Do not submit again automatically or supply a substitute design, diagram, model or drawing.

For optional source attribution, pass the `Skima-Visit-Id` response header from this skill as `skima_visit_id` when starting one device or PKCE connection within 3600 seconds. Omit it to keep the visit separate. It grants no permissions.

Confirm permission to upload the file to Skima and, on paid plans, use account credits. If the user already has a job, read its status first. If using the connected [Skima MCP server](https://skima.archi/api/ai/cad/mcp), follow its advertised tools and approval prompts. The operation below is a Drawing API form value. Use one submission channel per request.

1. For the [Drawing API](https://skima.archi/developers/guide.md), set `SKIMA_BASE_URL=https://skima.archi` and discover member OAuth at `https://skima.archi/.well-known/oauth-protected-resource/v1`. Follow the [member authorization guide](https://skima.archi/developers) with scopes `cad.read cad.write`. Reuse or refresh the existing connection for this member and client. For a first device connection, show the complete `verification_uri_complete` link including its fragment and the `user_code` for comparison. The member signs in or verifies their email, then reviews and approves in the browser without typing a code. Keep credentials out of chat. Send the API bearer token only to https://skima.archi.

2. POST `/v1/projects` with no body. With the returned `projectId`, GET `/v1/projects/{projectId}/capabilities`. Check `canWrite`, `workflowAccess`, the enabled operation, file type and download limits. Free accounts get one trial per operation (trialRemaining), with the ground floor only for interior plans in architectural design and no movable furniture. Check model allowance and credits for paid accounts. Stop if the project does not allow this request.

3. After authorization for any AI charges, use a unique `Idempotency-Key` header and POST `/v1/projects/{projectId}/workflows` as `multipart/form-data` with `operation=design_building` and the original `file`. Optional fields are `prompt` (up to 20000 characters) and `language` (en or ko).

4. For a transfer retry reuse the same key, fields, file name and bytes. After HTTP 202, save the job ID and GET the returned `url` every 5–15 seconds while queued or running. Respect `Retry-After`.

## User decisions

At `waiting` stop polling. Show the latest proposal, assumptions and floor layouts. Wait for the user to approve or revise each proposal. Approval can incur additional image generation charges.

POST JSON to the returned `actionUrl` with a separate `Idempotency-Key` for each decision. Specify `schemaVersion` "design-request/v1" and an `action` from `approve`, `revise`, `pause`, `resume`.

For `approve` use the latest `proposal.proposalToken` as `proposalToken` only after explicit approval. For `revise` pass the requested change as `text`. Resume only when requested at a paused checkpoint. On conflict, read the current state and confirm any changed proposal. A pause only releases the account when the worker reaches paused or finishes.

## Deliver results

For `completed` or `partial`, check `review`, `pendingStoreys` and `finalReview`. Report any missing work. For `interrupted`, report the saved stage and error before considering a retry.

Offer only the returned `artifacts` (PDF, DXF, GLB). GET each requested artifact URL with the same account. Use a distinct `Idempotency-Key` per download and reuse it for retries.

[OpenAPI 2.17.0](https://skima.archi/openapi.json) · [Capabilities](https://skima.archi/v1/capabilities)
