# diffusr for agents

diffusr makes ad creative: video, images, image edits, Recasts, songs.

## Connect

- MCP: `https://app.diffusr.ai/api/mcp` (sign in with OAuth), or
- REST: `https://app.diffusr.ai/api/v2/<tool>` with `Authorization: Bearer $DIFFUSR_KEY`.
- Command line: `npx diffusr login` (show the person the code and link; they
  press Yes, connect), then `npx diffusr make_image "..." --json`. Add `--yes`
  only after the person agreed to the price.
- Test keys (`dfsr_test_...`) give free fake results: use one while building.
  Live keys (`dfsr_live_...`) spend real credits.

## Rules

1. Every make tool (`make_video`, `make_image`, `edit_image`, `recast`,
   `make_music`, `creator_video`, `remix_video`) takes `dry_run: true`: it
   checks the request, returns the price, and spends nothing. Always call it first.
2. Quote the price in credits and ask the human before any
   call without `dry_run`. A yes covers that quote only.
3. Never retry a make call "to be safe": each call is a new run. Send an
   `Idempotency-Key` header (REST) or `idempotency_key` (MCP) for safe retries.
4. Results are async: poll `get_result(id)` every 15-30 s, or pass `callback_url`.
5. Local files go through `upload_asset` first. Never base64 a file into a call.
6. `429` has `Retry-After`: wait that long.
7. A published Remix/Recast video template: use `remix_video`
   (`list_video_templates` shows the inputs). Every other diffusr template or
   format (talking head, podcast, product ad, Zack D Films, microdrama…) and
   any brief: a Creatives Agent session (`start_session`). On MCP,
   `list_video_templates` names them all under `agent_templates`.

## Docs

- https://diffusr.ai/docs
- How-to guide for agents: https://diffusr.ai/agents/diffusr.md (recipes at https://diffusr.ai/agents/<name>.md, overview at https://diffusr.ai/llms.txt)
- Docs index: https://diffusr.ai/docs/llms.txt (every page also as `.md`)
- OpenAPI: https://app.diffusr.ai/api/v2/openapi.json
- Skills with the full recipes: `skills/` in https://github.com/jkrperson/diffusr-agent-kit (`diffusr`, `ugc-talking-head`,
  `two-host-podcast`, `product-ad`, `recast`, `animation-looks`, `seedance-references`).
