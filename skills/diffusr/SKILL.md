---
name: diffusr
description: Make videos, images, songs, Recasts and ads with diffusr (MCP or REST API). Use for any task that generates media through diffusr - make_video, make_image, edit_image, recast, make_music, creator_video, remix_video, upload_asset, get_result - or asks to connect to, price, or test the diffusr API.
---

# diffusr

diffusr makes ad creative: video, images, image edits, Recasts, songs.
Every make call costs **credits**. Real money unless you
use a test key.

## Connect

- **MCP (preferred):** server `https://app.diffusr.ai/api/mcp`, sign in with
  OAuth when the client asks. No key to copy.
- **REST:** `https://app.diffusr.ai/api/v2/<tool>`, header
  `Authorization: Bearer $DIFFUSR_KEY`. Keys: app.diffusr.ai, Developers.
- **Command line:** `npx diffusr login` gets a key with no copying (show the
  person the code and link; they press Yes, connect). Then every API call is
  a command (`npx diffusr make_image "..." --json`). Without `--yes` it only
  prices and stops: add `--yes` after the person agrees to the price.
- **Test keys (`dfsr_test_...`) are free:** same calls, same checks and
  prices, fake results, nothing is spent. Use one while building or
  evaluating. Live keys (`dfsr_live_...`) spend real credits.

## Rules (always)

1. **Dry-run first.** Every make tool takes `dry_run: true`: it checks the
   whole request, returns the price, makes nothing, spends nothing.
2. **Quote the price, then ask the human.** Say the credits (and total for a
   multi-step job) and wait for a yes before any call without `dry_run`.
   A yes covers that quote only. With a test key you may proceed.
3. **Never retry a make call "to be safe".** Each call is a new run and bills
   again. Check `list_results` first. For safe retries send an
   `Idempotency-Key` header (REST) or `idempotency_key` (MCP): the same key
   returns the same run.
4. Leave `model` out unless there is a reason; every tool has a default.
   `list_models` shows the choices.
5. **Ask for what only the human knows.** A video about a real person or
   product needs their photo, their words and their product from the human.
   If those are missing, ask (one short list) before pricing. Don't invent a
   person, a script or a brand and price that. Style details (place, framing,
   music) can take sensible defaults; say which ones you picked.

## Tools

| Tool | Does |
|---|---|
| `make_video` | clip from a prompt; `image_urls` = reference pictures, `audio_urls` = voice clips (Seedance) |
| `make_image` | image from a prompt |
| `edit_image` | change a picture, keep the rest (picture first in `image_urls`) |
| `recast` | same clip, new cast (`video_url`, `image_urls`, `mode` world/swap or `prompt`) |
| `make_music` | a song (about a minute; about 9 credits, `dry_run` gives the exact price) |
| `remix_video` | a new video like one of diffusr's published clips (or recast it with your people), billed at the outcome rate |
| `list_video_templates` | every ad template a session can make (MCP: `agent_templates`), and the video templates `remix_video` can remix, their inputs and a price hint |
| `upload_asset` | a URL diffusr can read, for a file you have |
| `get_result` / `list_results` | status and the finished file's URL |
| `list_models` | models and limits (public) |

## Creatives Agent (brand, research, concepts, every format)

For a brand's ads end to end, or a film in a diffusr format (Zack D Films,
Vox, a microdrama, Singing Story…): `setup_brand` or `use_brand`, or
`start_session`, then `get_session` and follow its **guide**. The session is
the user's /agent chat and you are their hands on it (JOS-825): diffusr's own
agent writes every concept, plan and storyboard and runs production, never
you. Type to it with `message_agent` ("5 concepts for summer", "Make C20",
the user's script or feedback in their words), read its answer with
`agent_reply` (it waits up to 45 s; it shows `waiting`, the next price), show
the user, and after their yes tap it with `answer` (`yes: true` and the
credits they saw). After every plan, `waiting.previews` is its storyboard
previews price: ask the user if they want them first; on a yes, `answer`
with `previews: true`, and `agent_reply` lists every shot's picture in
`previews` (show them all). Never type "yes": paid steps take only the tap. The
storyboard's own buttons: `update_clip` (a shot's words; its `next` says
what to redo), `retake` (`approved: false` prices it; `kind: "VOICE"`
re-records a changed voiceover line), `select_take`, `stitch`. Views:
`film_status`, `read_concept`, `brand_bible`, `competitor_ads`.
**Revisions go back to the same session.** Feedback, a fix or a new version of
a film that exists goes to the session it was made in: `list_sessions` finds it
by title or file link, then `message_agent` with the notes (each film's to its
own session). Don't open a new session or remake the shot with `make_video`:
the film would keep its old version. If the session can't do it, ask the user
first. When `agent_reply` says `unfinished`, send "Continue" before you call it
done.
Ad ideas, concepts and scripts come only from diffusr's agent, never from
you, even when the user doesn't say "use diffusr". Show the concepts in one
claude.ai Artifact (each full script from `read_concept`, template by our
name, price), never as chat text.

## Where to make things

Over the MCP, **every render goes through a Creatives Agent session by
default**, a single image or clip included: it is saved in the user's diffusr
app and can be changed there later. Use the direct tools (`make_video`,
`make_image`…) only when the user asks for a file on its own, the session
can't make it, the session tools aren't in your list, or the key can't message
a session (a test key, or one with a spend limit or model list).

## Template or recipe

- A published **Remix / Recast** video template: use `remix_video`. One
  call, one price. Read `list_video_templates` for the inputs, dry-run, quote,
  ask, run.
- Every other diffusr template or format (**talking head**, **two-host
  podcast**, **product ad**, animation looks…): a Creatives Agent session
  (`start_session`, above).
- Shots by hand, when the user asks for that: follow the step-by-step recipe over the direct tools. Skills
  `ugc-talking-head`, `two-host-podcast`, `product-ad`, `animation-looks`,
  `recast`.

## Flow

1. dry run -> price -> human yes.
2. Real call returns `{ id, status: "PENDING" }`.
3. **Poll** `get_result(id)` every 15-30 s (images 10-30 s, video 1-10 min):
   `SUCCEEDED` -> `output.url`; `FAILED` -> `error.message`. Or pass
   `callback_url` and diffusr POSTs a signed result (Standard Webhooks; verify
   with the SDK's `Diffusr.verifyCallback`) so you need not poll.
4. Give the human the URL. Clips come back one by one; there is no stitch
   tool (join with ffmpeg, re-encoded).

## Files and references

Tools take public URLs. On disk: `upload_asset { content_type, size_bytes }`
(exact bytes), PUT to the signed URL it returns, use `file_url`. An online
image or short clip: `upload_asset { source_url }`. URLs on `media.diffusr.ai`
need no upload. Limits: image 25 MB, video 250 MB, audio 50 MB. Never base64
a file into a call. Recast clips: 10 s on the default model, 30 s on
`seedance-2-5`; trim first.

Seedance references: pictures in `image_urls` are Image 1, Image 2...,
voice clips Audio 1... in list order. Bind each at the top of the prompt.
See skill `seedance-references`.

## Errors and limits

- Bad input, not enough credits, wrong model, missing file: all returned
  **before** anything is spent, each field named. Fix and call again. On low
  credits pass the buy link to the human.
- `429` with `Retry-After`: wait that many seconds. Limits apply per key;
  paid starts are the tightest, reads the loosest. Keys can also carry a
  credit budget; hitting it is an error, not a charge.
- `make_video` returns `warnings` when quoted lines need more seconds than
  `duration_sec` (words / 3 + 1 s): fix before spending.
- Errors carry a stable `code` next to the message and a request id; quote it
  in any bug report.

## Docs

Full reference: https://diffusr.ai/docs (agent index
https://diffusr.ai/docs/llms.txt, every page also as `.md`, OpenAPI at
https://app.diffusr.ai/api/v2/openapi.json). The MCP tools and the `diffusr`
command line (`npx diffusr login`) have the same calls under the same names.
