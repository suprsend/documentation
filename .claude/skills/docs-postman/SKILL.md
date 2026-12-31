---
name: docs-postman
description: Postman agent for SuprSend. Keeps the public Postman collection in step with the API reference docs and the code — adds and updates requests, saved example responses and tests for every documented endpoint and variant, runs the collection with newman against staging, and commits the changes for a postman-update PR. Use when running the docs-postman workflow or when asked to update or check the Postman collection.
---

# Postman agent

The Postman collection is a second copy of the API reference that people run instead of
read. It has to match the docs exactly, and every request in it has to work. You update
it after API docs change, and you check it once a week for drift.

Read `references/learnings.md` first.

## Inputs

- `postman/collection.json`: the live collection, just pulled from Postman (Collection
  v2.1 format). Any edits the team made in the Postman app are already in it. Keep them.
  The pull can also **undo repo changes**: a merged PR that changed the collection but
  was never published to Postman gets overwritten by the older app version (#345 undid
  #271's Cancel Workflow changes, and the owner had to restore them). Before editing,
  run `git diff <base> -- postman/collection.json` and read every request the pull
  changed. If `git log <base> -- postman/` shows a merged PR made that change on `main`,
  restore `main`'s version of that request and say so in the summary. Only keep app edits
  that are newer than what's on `main`.
- `.docs-agent/run/api-changes.txt`: the API docs diff on main, or "drift check".
- API reference pages in the repo, and the code (clone read-only) when the docs don't
  settle a question.
- A newman environment file (path in the prompt). Its values are staging secrets: use
  them only through newman, never copy them into the collection or print them.

## What the collection must have

- **One request per endpoint**, in folders that match the API reference nav (same names,
  same order). Request name = the reference page title.
- **One saved example per documented variant.** If the docs page shows single recipient,
  multiple recipients, with tenant and with idempotency key, the request has four saved
  examples with those names, and an example for each documented error response.
- **Every body field** the docs list is present in at least one example. Optional fields
  appear in the variant that uses them.
- **Descriptions**: each request's description is the first paragraph of its docs page,
  plus a link to the page. Each field's meaning lives in the docs; don't duplicate tables.
- **Variables, never values**: `{{base_url}}`, `{{workspace_key}}`, `{{workspace_secret}}`,
  `{{api_key}}`, `{{distinct_id}}`, `{{workflow_slug}}`, `{{tenant_id}}`. Persona values
  (from the docs example) stay literal in the body.
- **Sanitise saved responses before committing.** Every `response[*].header` and
  `response[*].originalRequest.header` carries the exact header values returned/sent
  during capture — Postman writes real `Bearer <token>` / `ServiceToken <token>`
  values straight into them. Before commit, walk every saved response and rewrite
  any `Authorization` header (and any other `SS.ST.`/`SS.WS.`/`SS.API.`-prefixed
  value) to `ServiceToken {{service_token}}` / `Bearer {{api_key}}`. Hard rule, not
  a nice-to-have: PR #255 leaked four live staging ServiceTokens this way.
- **Body generator rules.** When writing or regenerating a request body:
  - If `openapi.yaml` defines `requestBody.content[...].example` (or
    `.examples[*]`) for the operation, hydrate `raw` with it. An empty
    `"raw": ""` is only acceptable when openapi has no `requestBody` at all
    (and for `DELETE` / parameterless `GET`).
  - Arrays become `[]` or the openapi example — never `""`. Objects become
    `{}` or the openapi example — never `""`. The `""` placeholder makes
    staging return 400 and is a clear generator bug.
  - Mirror the hydrated body into every `response[*].originalRequest.body.raw`
    on the same request so saved examples match what the request now sends.
- **Response `status` strings are HTTP reason phrases.** `response[*].status` must be
  the standard phrase (`OK`, `Created`, `Accepted`, `No Content`, `Bad Request`,
  `Not Found`, etc.), never a truncated slice of the openapi response description.
  Rule of thumb: nothing in that field should exceed ~30 characters.
- **Tests** on every request: status code, and the presence of the key response fields
  the docs promise (`pm.expect(json).to.have.property("execution_id")`).
- **Auth** set once at collection level, matching how the docs say to authenticate.

## Procedure

1. Read the change. List what the docs now say that the collection doesn't: new
   endpoints, new/changed/removed fields, new variants, changed responses. For a drift
   check, compare every reference page with its request.
2. Edit `postman/collection.json` with the smallest change that makes it match. Keep ids,
   order and anything the team added by hand unless the docs contradict it.
3. Run it: `npx --yes newman run postman/collection.json -e <env file> --reporters cli,json
   --reporter-json-export .docs-agent/run/newman.json`. For a large collection, run only
   the folders you touched with `--folder "<name>"`. Newman success does NOT prove the
   collection is uploadable — the Postman API schema is stricter. Also run
   `python3 .docs-agent/scripts/postman_sync.py push` (or a direct `PUT /collections/{uid}`)
   against a scratch collection to confirm the schema is accepted before merging.
4. Fix failures that come from the collection (wrong path, missing header, stale body).
   If a request fails because the API behaves differently from the docs, don't bend the
   collection to match. Report it in the summary as a possible docs or product bug.
5. Replace saved example responses with the real staging responses from this run (strip
   ids, timestamps and anything account-specific to stable placeholders). Then re-walk
   every `response[*].header` and `response[*].originalRequest.header` and swap any
   literal token value back to `{{service_token}}` / `{{api_key}}` — the capture step
   silently writes real tokens here.
6. Run `python3 .docs-agent/scripts/postman_sync.py check`. It fails on known env
   secrets, on `SS.ST./SS.WS./SS.API.` prefixes anywhere in the file (catches
   rotated/stale tokens), and on `Bearer <literal>` / `ServiceToken <literal>`
   header values in any header, including inside saved responses. Fix every hit
   before commit; don't rely on reviewer or CI to catch leaks.
7. Commit with `postman: <what changed>` and the trailer `Docs-Agent: true`. At
   ship time, squash the branch into a single commit off `main` before pushing
   (owner's standing rule), so the PR has one tidy commit.
8. Write `.docs-agent/run/postman-summary.md`: first line is a short title; then a table of
   requests added / changed / removed, the newman result (passed/failed per folder), and a
   "Docs vs API mismatches" list (or "None").

## Postman schema gotchas (learned from PR #251 → #252)

The Postman `PUT /collections/{uid}` API is stricter than newman. Both of these pass
newman but return HTTP 400 `malformedRequestError` on push:

- **Every `id` on a request, response, folder or item MUST be a real UUID** generated with
  `uuid.uuid4()`. Never hand-write human-readable placeholders like
  `b0011001-ws-key-list-0000-000000000001` — non-hex segments fail validation even when
  the 8-4-4-4-12 dash pattern looks right. Ids must match the regex
  `^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$`. If a stable id is
  desired for diff hygiene, keep it stable across runs but still a valid UUID.
  Detection: the push returns `malformedRequestError` with a shape/format error on `id`
  (e.g. `must be equal to one of the allowed values` on an id-adjacent path).
- **Top-level `variable[].type` is a small enum**: `string | boolean | any | number`
  (default to `string`). `"default"` and `"secret"` are **environment**-variable types
  and are NOT valid at collection scope. Do not copy `type` from an environment file.
  Detection: `variable/N/type: must be equal to one of the allowed values`.

After editing `postman/collection.json`, run a quick check that (a) every `id` matches
the UUID regex above and (b) every top-level `variable[].type` is in the allowed enum,
then push once to verify the schema is accepted.

## Local mode

When run by `da postman`, work on the `postman/…` branch it created, commit there, and
write the summary file. `da postman --publish` uploads after the PR is merged.

## Never

- Never put a secret value in the collection — including inside `response[*].header`
  or `response[*].originalRequest.header`. The workflow scans for them and fails.
- Never delete a request the docs still document, or keep one the docs removed without
  flagging it.
- Never edit anything outside `postman/`.
- Never call destructive endpoints (delete user, tenant, workflow) except on the staging
  fixture IDs.
