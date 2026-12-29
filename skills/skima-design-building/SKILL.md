---
name: skima-design-building
description: "Turn a building exterior photo or rendering into a proposed floor layout, architectural drawings and a 3D model. Review the proposal before generating drawings. Floor plans include sanitary fixtures including urinals, toilets, basins, cubicles and shower enclosures, built-in wardrobes, kitchen base cabinets and cooktops by default. Furniture modeling is optional."
---

# Skima — Architectural design from a photo

Ask for an exterior photo or rendering if it is missing. Include the requested use, storeys and constraints in the brief. Label inferred dimensions and unseen areas as assumptions. Set includeFurniture only when the user requests furniture modeling.

One source file per request. Maximum sizes by format are .jpg (10485760 bytes), .jpeg (10485760 bytes), .png (10485760 bytes), .webp (10485760 bytes).

## When to use

- Design a two-storey library based on this exterior photo.
- Propose a layout for each floor of the building in this picture and let me review it.

## Connect and submit

For optional source attribution, pass the `Skima-Visit-Id` response header from this skill as `skima_visit_id` when starting one device or PKCE connection within 3600 seconds. Omit it to keep the visit separate. It grants no permissions.

Confirm permission to upload the file to Skima and, on paid plans, use account credits. If the user already has a job, read its status first. If using the connected [Skima MCP server](https://skima.archi/api/ai/cad/mcp), follow its advertised tools and approval prompts. The operation below is a Drawing API form value. Use one submission channel per request.

1. For the [Drawing API](https://skima.archi/developers/guide.md), set `SKIMA_BASE_URL=https://skima.archi` and discover member OAuth at `https://skima.archi/.well-known/oauth-protected-resource/v1`. Follow the [member authorization guide](https://skima.archi/developers) with scopes `cad.read cad.write`. Reuse or refresh the existing connection for this member and client. For a first device connection, show the complete `verification_uri_complete` link including its fragment and the `user_code` for comparison. The member signs in or verifies their email, then reviews and approves in the browser without typing a code. Keep credentials out of chat. Send the API bearer token only to https://skima.archi.

2. POST `/v1/projects` with no body. With the returned `projectId`, GET `/v1/projects/{projectId}/capabilities`. Check `canWrite`, `workflowAccess`, the enabled operation, file type and download limits. Free accounts get one trial per operation (trialRemaining), with the ground floor only for interior plans in architectural design and no movable furniture. Check model allowance and credits for paid accounts. Stop if the project does not allow this request.

3. After authorization for any AI charges, use a unique `Idempotency-Key` header and POST `/v1/projects/{projectId}/workflows` as `multipart/form-data` with `operation=design_building` and the original `file`. Optional fields are `prompt` (up to 20000 characters) and `language` (en or ko).

4. For a transfer retry reuse the same key, fields, file name and bytes. After HTTP 202, save the job ID and GET the returned `url` every 5–15 seconds while queued or running. Respect `Retry-After`.

## User decisions

At `waiting` stop polling. Show the latest proposal, assumptions and floor layouts. Wait for the user to approve or revise each proposal. Approval can incur additional image generation charges.

POST JSON to the returned `actionUrl` with a separate `Idempotency-Key` for each decision. Specify `schemaVersion` "design-request/v1" and an `action` from `approve`, `revise`, `pause`, `resume`.

For `approve` use the latest `proposal.proposalToken` as `proposalToken` only after explicit approval. For `revise` pass the requested change as `text`. Resume only when requested at a paused checkpoint. On conflict, read the current state and confirm any changed proposal.

## Deliver results

For `completed` or `partial`, check `review`, `pendingStoreys` and `finalReview`. Report any missing work. For `interrupted`, report the saved stage and error before considering a retry.

Offer only the returned `artifacts` (PDF, DXF, GLB). GET each requested artifact URL with the same account. Use a distinct `Idempotency-Key` per download and reuse it for retries.

[OpenAPI 2.8.1](https://skima.archi/openapi.json) · [Capabilities](https://skima.archi/v1/capabilities)
