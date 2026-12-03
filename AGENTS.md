# Project instructions

## Documentation language and maintenance

- Keep canonical project documentation in English. Ordinary-user localized
  guides are allowed only at `docs/i18n/<locale>/README.md`.
- Update localized guides only after the canonical English documentation is
  current. Keep `docs/development.md` English-only and never translate or use
  `docs/superpowers/**` as current user documentation.
- Preserve technical identifiers, repository paths, BCP-47 codes, product
  names, shell commands, and literal UI labels in localized guides.
- User documentation contract: `guides`. Canonical user docs are the English
  guides under `docs/`. Use semantic emoji section markers from
  `syllik/ai-workflow` `global/documentation.md`.
- Update the relevant documentation in the same change as any code, UI, UX, or
  workflow change. Do not defer documentation updates to a separate task.
- Keep documentation aligned with the current implementation. Remove or revise
  stale control names, flows, routes, and acceptance criteria when behavior
  changes.
- Keep user-facing UI copy and documentation terminology consistent with the
  unified Translate workflow and its supporting LLM Translation prompt page.

## Agent role routing

- Planner, Architect, Executor, Reviewer and Auditor are provider-independent
  workflow roles defined by `syllik/ai-workflow`. Select a runtime by task
  capability and risk, not a fixed model or vendor identity. Reviewer remains
  separate and read-only; Executor has no publication or merge authority.
- References to Codex CLI below describe an optional application translation
  feature, not the required agent for implementation or independent PR review.
  Keep the product's existing Codex CLI interface and safety controls intact.

## Active workflow rules

- The application has one primary Translate workflow and one supporting LLM
  Translation prompt page. Do not reintroduce separate legacy translate
  workflows, a Machine translate page, provider, state namespace, control,
  dependency, or documentation flow.
- The checked-in `data/youtube-metadata-languages.json` snapshot is the only
  source of valid video metadata localization language codes. The YouTube Data
  API v3 `i18nLanguages.list` response is an application/UI catalog only. Never
  restore live metadata discovery, infer a code from a translated language
  name, substitute captions/audio/ISO lists, or replace the snapshot with a
  fallback. Do not add a runtime dependency on undocumented YouTube Studio
  internals.
- The supporting LLM Translation prompt page has no provider integration, API
  key, environment setting, or dependency. It copies a prompt for an external
  LLM; the user downloads that LLM's JSON result and uploads it back to
  Translate.
- The optional `generate_codex_localizations.py` helper is local CLI automation,
  not a third application workflow or an in-app LLM provider integration. It may
  invoke an installed Codex CLI using saved local authentication, but it must
  never require provider API-key environment variables or publish to YouTube.
  Its generated direct localization JSON becomes the internal Translate draft.
- Progress is `current / total` from live YouTube state and the checked-in
  metadata catalog, excluding the selected video's default language. The
  supporting LLM Translation prompt page offers only currently missing
  metadata-catalog languages, selects the first ten by default, and rejects
  more than ten targets.
- Translation source context always treats the selected video's default
  language and `snippet.title`/`snippet.description` as the authoritative
  primary source. Selected existing localizations contribute their real title
  and description only as optional verified reference translations. Source
  selection is scoped to the selected video and resets when the video changes;
  the same selection is used by Translate and the supporting prompt page.
- The external LLM must return one downloadable UTF-8 JSON file: a direct map
  keyed by exactly the requested language codes, with only `title` and
  `description` for every key. Never accept wrapper metadata such as `catalog`,
  `languages`, `outputContract`, `schemaVersion`, or `source`.
- Treat uploads as untrusted: validate them before they become the internal
  translation draft. Preview never writes, and Publish revalidates, merges
  omitted existing localizations, and refreshes the selected video from YouTube
  before showing the next progress value.
- Codex and valid external-LLM uploads merge into the current translation draft.
  Overlapping language codes replace only that entry; existing YouTube
  localizations omitted from the draft remain preserved during normal Publish.
  Changing the selected video clears its draft and Preview state. Codex
  generation runs through a cancellable background controller; worker runtime
  handles stay outside Streamlit session state, and only validated batch events
  may update the draft.
- Reset languages is a separate destructive service operation. Its local
  component requires native browser confirmation, sends only the canonical
  default-language localization with current default title/description as the
  YouTube API workaround, verifies the fresh post-write resource, invalidates
  related state without changing URL parameters, and never uses normal Publish
  merge semantics.
- Sidebar video cards are compact and use metadata-catalog counts: `current` is
  existing known non-default localizations and `total` is every non-default
  code from the checked-in catalog. Unknown existing localization codes and the
  default language are excluded from both values. Numeric Load more appends
  cursor-backed batches; URL page changes reset only the accumulated visible
  list.
- `FAQ` is a static navigation page. It must not construct a YouTube service, start OAuth, fetch API data, or render the persistent video sidebar, so it remains available when YouTube access fails.
<!-- ai-workflow:agents-routing:start -->
Canonical AI routing:
1. Read the canonical workflow: https://github.com/syllik/ai-workflow/blob/HEAD/FLOW.md.
2. Select one GitHub record from https://github.com/syllik/ai-workflow/blob/HEAD/workspace.yaml / https://github.com/syllik/ai-workflow/blob/HEAD/projects/index.md.
3. Read the role index https://github.com/syllik/ai-workflow/blob/HEAD/global/workflow.md, then only the selected role file.
4. On that record's `integrationBranch`, read target `AGENTS.md`, then `.ai/context.md`.
5. Read relevant `.ai/decisions.md`, task files, and required declared `contextDependencies`; block if required dependency context is unavailable.

GitHub Issue/PR entry never bypasses this route; use GitHub records only, no auto-discovery; legacy contexts are migration-only.
Canonical root: ~/Desktop/WORK
<!-- ai-workflow:agents-routing:end -->
