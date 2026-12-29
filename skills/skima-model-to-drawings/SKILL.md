---
name: skima-model-to-drawings
description: "Generate floor plans, elevations and sections from a 3D building model. Recognized low-detail washroom assemblies use standard fixtures in interpreted views. Automatic layout starts with A3 landscape and enlarges the sheet when needed. Request a sheet size or plot scale in the prompt. Only explicit requests use 1:75. Supports SketchUp, Blender and GLB files."
---

# Skima — Architectural drawings from a 3D model (SketchUp, Blender and GLB)

Ask for the original building model if it is missing. Include requested views, cut locations and any explicit paper sizes or plot scales in the brief. Leave unspecified print settings automatic. Preserve the source scale.

One source file per request. Maximum sizes by format are .glb (31457280 bytes), .blend (10485760 bytes), .skp (31457280 bytes).

Building plans, elevations and sections keep the requested paper size. The default is A3 landscape. All floor plans use one scale that fits the building and annotations on every selected sheet. Automatic scaling skips 1:75. Add `-F "prompt=Use A2 at 1:75 for floor plans and fit elevations to A3."` to the upload to request specific sizes. With `-F "prompt=Use 1:50 for floor plans."`, the sheets stay A3. If the requested scale cannot fit, check the adjusted scale in the drawing review.

For model uploads, set optional multipart fields `openingSymbols` and `openingSchedule` independently to `true` or `false`. Marks default to on. Omit the schedule setting to follow the sheet plan. For example, add `-F openingSymbols=true -F openingSchedule=false` to keep marks without a schedule. Use a new idempotency key when changing options.

To hide small loose items such as tableware on floor plans, add `-F showPlanAccessories=false` to a model file upload. Use `-F showPlanAccessories=true` to show identified items. Omit this field for automatic display on building plans and omission on interior plans. The source model and other views keep their original settings.

Upload a static GLB 2.0 with embedded buffers and triangles. World coordinates are in meters (1000 mm per unit), Y up. An 8 m wall spans 8 units. If your source uses millimeters, convert it to meters before export. No automatic rescaling. Avoid animation, skinning, external resources and KHR_draco_mesh_compression, KHR_mesh_quantization, EXT_meshopt_compression, KHR_meshopt_compression, EXT_mesh_gpu_instancing. The node limit is 100000.

Upload the original SketchUp (.skp) file.

Upload a self-contained Blender (.blend) scene. The converted GLB must also fit the .blend upload limit.

## When to use

- Create floor plans, elevations and sections from my 3D building model.
- Make a PDF drawing set from my architectural model.
- Extract architectural drawings from this GLB file.
- Get floor plans from a Blender building scene.
- Turn this SketchUp model into CAD drawings.

## Connect and submit

For optional source attribution, pass the `Skima-Visit-Id` response header from this skill as `skima_visit_id` when starting one device or PKCE connection within 3600 seconds. Omit it to keep the visit separate. It grants no permissions.

Confirm permission to upload the file to Skima and, on paid plans, use account credits. If the user already has a job, read its status first. If using the connected [Skima MCP server](https://skima.archi/api/ai/cad/mcp), follow its advertised tools and approval prompts. The operation below is a Drawing API form value. Use one submission channel per request.

1. For the [Drawing API](https://skima.archi/developers/guide.md), set `SKIMA_BASE_URL=https://skima.archi` and discover member OAuth at `https://skima.archi/.well-known/oauth-protected-resource/v1`. Follow the [member authorization guide](https://skima.archi/developers) with scopes `cad.read cad.write`. Reuse or refresh the existing connection for this member and client. For a first device connection, show the complete `verification_uri_complete` link including its fragment and the `user_code` for comparison. The member signs in or verifies their email, then reviews and approves in the browser without typing a code. Keep credentials out of chat. Send the API bearer token only to https://skima.archi.

2. POST `/v1/projects` with no body. With the returned `projectId`, GET `/v1/projects/{projectId}/capabilities`. Check `canWrite`, `workflowAccess`, the enabled operation, file type and download limits. Free accounts get one trial per operation (trialRemaining), with the ground floor only for interior plans in architectural design and no movable furniture. Check model allowance and credits for paid accounts. Stop if the project does not allow this request.

3. After authorization for any AI charges, use a unique `Idempotency-Key` header and POST `/v1/projects/{projectId}/workflows` as `multipart/form-data` with `operation=model_to_drawings` and the original `file`. Optional fields are `prompt` (up to 2000 characters) and `language` (en or ko).

4. For a transfer retry reuse the same key, fields, file name and bytes. After HTTP 202, save the job ID and GET the returned `url` every 5–15 seconds while queued or running. Respect `Retry-After`.

## Deliver results

For `completed` or `partial`, check `review`, `pendingStoreys` and `finalReview`. Report any missing work. For `interrupted`, report the saved stage and error before considering a retry.

Offer only the returned `artifacts` (PDF, DXF, GLB). GET each requested artifact URL with the same account. Use a distinct `Idempotency-Key` per download and reuse it for retries.

[OpenAPI 2.8.1](https://skima.archi/openapi.json) · [Capabilities](https://skima.archi/v1/capabilities)
