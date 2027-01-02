---
name: skima-model-to-drawings
description: "Turn AI-generated or uploaded GLB, Blender or SketchUp building models into floor plans, elevations and sections for DXF and PDF export. Check the source scale and available geometry. Skima selects sheets during model reading. Pass the user’s original request verbatim. Never add unrequested views, counts or restrictions. Fitted interiors support room elevations and measured built-in furniture drawings. Ask for exterior elevations or building sections when needed. Recognized low-detail washroom assemblies use standard fixtures in interpreted views. Request a sheet size or plot scale in the prompt. Only explicit requests use 1:75."
---

# Skima — Architectural drawings from a 3D building model (GLB, Blender and SketchUp)

Reuse the building model the user supplied or the agent generated for this task. If only a preview is available, ask for the model file. Check a known dimension and identify geometry missing from exterior-only meshes. Describe such gaps in the review. Pass the original request verbatim in brief, including explicit views, additions, exclusions, only-lists, cuts, paper sizes and scales. Do not invent a sheet list or announce specific sheets before model reading. Leave unspecified print settings automatic. Preserve the source scale.

To start a new building from text alone, use Skima MCP (cad.modeling.session.create). The Drawing API requires one source file per AI workflow. A prompt supplements the file. For drawings from explicit geometry, submit a JSON model without AI.

Source geometry is preserved by default. When requesting architectural completion, specify the parts to complete. Check the review for unresolved hosts and compare the interpreted model with the original. Proposed wall layers can differ from a conceptual wall width. Verify assumed wall thicknesses and door pivots. A single swing arc on a plan does not establish the precise 3D pivot or hardware clearance.

One source file per request. Maximum sizes by format are .glb (31457280 bytes), .blend (10485760 bytes), .skp (31457280 bytes).

Optional `language` defaults to `en`. The optional `prompt` accepts up to 2000 characters.

`openingSymbols` — Model uploads only. Show door and window marks on plans and elevations, independently of schedule pages. Default `true`.

`openingSchedule` — Model uploads only. Include or omit the opening schedule. If omitted, follow the drawing plan.

`showPlanAccessories` — Model uploads only. For a 3D model file, show or hide identified small loose items such as tableware on floor plans only. Set only when requested. Omit for automatic display by scope (shown for buildings, hidden for interiors). The 3D source stays intact.

Example field values for multipart/form-data. Attach the actual file as binary and send each remaining value as a separate form field.

```json
{
  "operation": "model_to_drawings",
  "file": "building.glb",
  "openingSymbols": "true",
  "openingSchedule": "false",
  "showPlanAccessories": "false",
  "language": "en",
  "prompt": "Create floor plans, elevations and sections in PDF and DXF from the 3D building model you made."
}
```

For an apartment or fit-out, use `-F "prompt=Draw room elevations and the fitted cabinets from this model."` Request building elevations and sections explicitly for an interior. Open areas may share a developed elevation. Check the source parts in the viewer before using furniture drawings.

Building plans, elevations and sections keep the requested paper size. The default is A3 landscape. All floor plans use one scale that fits the building and annotations on every selected sheet. Automatic scaling skips 1:75. Add `-F "prompt=Use A2 at 1:75 for floor plans and fit elevations to A3."` to the upload to request specific sizes. With `-F "prompt=Use 1:50 for floor plans."`, the sheets stay A3. If the requested scale cannot fit, check the adjusted scale in the drawing review.

For model uploads, set optional multipart fields `openingSymbols` and `openingSchedule` independently to `true` or `false`. Marks default to on. Omit the schedule setting to follow the sheet plan. For example, add `-F openingSymbols=true -F openingSchedule=false` to keep marks without a schedule. Use a new idempotency key when changing options.

To hide small loose items such as tableware on floor plans, add `-F showPlanAccessories=false` to a model file upload. Use `-F showPlanAccessories=true` to show identified items. Omit this field for automatic display on building plans and omission on interior plans. The source model and other views keep their original settings.

Upload a static GLB 2.0 with embedded buffers and triangles. World coordinates are in meters (1000 mm per unit), Y up. An 8 m wall spans 8 units. If your source uses millimeters, convert it to meters before export. No automatic rescaling. Avoid animation, skinning, external resources and KHR_draco_mesh_compression, KHR_mesh_quantization, EXT_meshopt_compression, KHR_meshopt_compression, EXT_mesh_gpu_instancing. The node limit is 100000.

Upload the original SketchUp (.skp) file.

Upload a self-contained Blender (.blend) scene. The converted GLB must also fit the .blend upload limit.

## Member families

Check `operations[].memberTopics` for the current file workflow. Use only relevant families supported by the brief and evidence.

- **Reconstruct from source evidence** — Spaces and storey boundaries · Structural slabs and terraces · Wall bodies and junctions · Flat roof layers · Parapet core and layer returns · Folded and solid coping · Swing, sliding and folding doors · Windows, glazing and jambs · Stair flights and slab landings · Furniture sets, shelving and workstations · Joinery assemblies and fronts · Sanitary fixtures, cubicles and showers · Planting areas, trees and supports

- **Preserve source geometry** — Mat, blinding and perimeter insulation · Ground floor build-up · Exposed floors and soffits · Gable, hip and shed roofs · Roof framing and truss joints · Roof closures and junctions · Eaves, verges and flashings · Roof drainage · Direct roofs and canopy plates · Perforated screens and facade canopies · Facade panels, accents and returns · Lift and service shafts · Railings, fences and gates · Freestanding and attached canopy assemblies · Ceilings, steps and soffits · Custom furniture parts · Planter walls, base and soil · Primitives, profiles and meshes · Instances, generic assemblies and relations

- **Measure visible geometry** — Slab openings and courtyards · Wall and slab junctions · Columns and grids · Beams and frame connections · Wall build-up and cladding · Skylights and curbs · Window and curtain walls · Facade bands and terminations · Tiered seating · Lift cars, guides and landing doors · Room floor and wall finishes · Kitchen runs, storage, wardrobes and vanities · Site grade, paving and decks · Ramps and grade transitions · Water and basin edges · Materials and texture references

- **Assemble verified parts on request and flag unresolved supports** — Louver blades and fixings · Straight and arc stairs, treads and posts · Stair guards and handrails

Check `sectionDetails` for possible enlargements. The cut and available space determine placement.

## When to use

- Create floor plans, elevations and sections in PDF and DXF from the 3D building model you made.
- Cut a section through the stairs in this building model and draw the south elevation.
- Convert this AI-generated GLB building to editable DXF drawings and a PDF sheet set.
- Turn this Blender building scene (.blend) into CAD floor plans, elevations and sections.
- Turn this SketchUp model into CAD drawings.

## Connect and submit

One file workflow can run per account. On generation_already_running, report the existing work and stop. Do not submit again automatically or supply a substitute design, diagram, model or drawing.

For optional source attribution, pass the `Skima-Visit-Id` response header from this skill as `skima_visit_id` when starting one device or PKCE connection within 3600 seconds. Omit it to keep the visit separate. It grants no permissions.

Confirm permission to upload the file to Skima and, on paid plans, use account credits. If the user already has a job, read its status first. If using the connected [Skima MCP server](https://skima.archi/api/ai/cad/mcp), follow its advertised tools and approval prompts. The operation below is a Drawing API form value. Use one submission channel per request.

1. For the [Drawing API](https://skima.archi/developers/guide.md), set `SKIMA_BASE_URL=https://skima.archi` and discover member OAuth at `https://skima.archi/.well-known/oauth-protected-resource/v1`. Follow the [member authorization guide](https://skima.archi/developers) with scopes `cad.read cad.write`. Reuse or refresh the existing connection for this member and client. For a first device connection, show the complete `verification_uri_complete` link including its fragment and the `user_code` for comparison. The member signs in or verifies their email, then reviews and approves in the browser without typing a code. Keep credentials out of chat. Send the API bearer token only to https://skima.archi.

2. POST `/v1/projects` with no body. With the returned `projectId`, GET `/v1/projects/{projectId}/capabilities`. Check `canWrite`, `workflowAccess`, the enabled operation, file type and download limits. Free accounts get one trial per operation (trialRemaining), with the ground floor only for interior plans in architectural design and no movable furniture. Check model allowance and credits for paid accounts. Stop if the project does not allow this request.

3. After authorization for any AI charges, use a unique `Idempotency-Key` header and POST `/v1/projects/{projectId}/workflows` as `multipart/form-data` with `operation=model_to_drawings` and the original `file`. Optional fields are `prompt` (up to 2000 characters) and `language` (en or ko).

4. For a transfer retry reuse the same key, fields, file name and bytes. After HTTP 202, save the job ID and GET the returned `url` every 5–15 seconds while queued or running. Respect `Retry-After`.

## Deliver results

For `completed` or `partial`, check `review`, `pendingStoreys` and `finalReview`. Report any missing work. For `interrupted`, report the saved stage and error before considering a retry.

Offer only the returned `artifacts` (PDF, DXF, GLB). GET each requested artifact URL with the same account. Use a distinct `Idempotency-Key` per download and reuse it for retries.

[OpenAPI 2.17.0](https://skima.archi/openapi.json) · [Capabilities](https://skima.archi/v1/capabilities)
