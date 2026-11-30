# Lexica project instructions

## Architecture

- This is a Next.js 16 App Router project using React 19, TypeScript 5, Tailwind CSS 4, shadcn/ui, Prisma, and Bun/npm.
- Keep server-side dictionary logic in `src/lib/dictionary.ts` and route handlers under `src/app/api/`.
- Keep the primary browser experience in `src/app/page.tsx`. Reusable UI primitives belong in `src/components/ui/`; app-specific helpers belong in `src/lib/` or `src/hooks/`.
- Use the `@/*` import alias for workspace imports (for example, `@/lib/dictionary`).
- Prisma is configured for SQLite. Do not add database requirements to the core lookup flow unless the task explicitly calls for server-side persistence.

## Dictionary behavior

- Preserve the source priority: Merriam-Webster, then Wiktionary, then AI fallback.
- AI fallback is only for upstream network failure. Never use it to invent a result for a misspelled or genuinely missing word.
- Surface the data origin through `DictionaryEntry.source`: `merriam-webster`, `wiktionary`, or `ai-fallback`.
- Preserve the `DictionaryEntry`, `Definition`, and `DefSegment` shapes in both `src/lib/dictionary.ts` and the client types in `src/app/page.tsx`.
- Keep API parsing and normalization in `src/lib/dictionary.ts`. Route handlers should remain responsible for source selection, caching, and HTTP responses.
- When parsing Merriam-Webster markup or Wiktionary data, retain styled segments, cross-reference targets, and sense structure instead of flattening visible text unnecessarily.
- Keep lookup inputs bounded and normalized (trimmed and lowercased on the client); continue to reject empty or overlong words.
- Do not log secrets or API keys. Read Merriam-Webster credentials only from `MERRIAM_WEBSTER_DICTIONARY_API_KEY` and `MERRIAM_WEBSTER_THESAURUS_API_KEY`.

## UI and styling

- Use existing shadcn/ui components and Lucide icons before introducing a new component pattern.
- Use `src/lib/utils.ts` and `cn()` to compose conditional Tailwind classes.
- Follow the existing Lexica visual language: warm white or stone surfaces, red primary actions, amber accents, serif headwords, and muted secondary text.
- Respect network utility tokens and reduced-motion behavior in `src/app/globals.css`; do not replace the shared tokens with ad hoc hard-coded equivalents without a project-specific reason.
- Preserve accessible labels, keyboard behavior, focus states, tooltips, and `sr-only` text for interactive controls.
- Keep mobile behavior and the existing localStorage limits and keys intact unless the task explicitly changes those behaviors.

## Implementation conventions

- Use strict TypeScript and existing interfaces; avoid introducing `any` or parallel data shapes when the shared dictionary types can be reused.
- Prefer small focused changes and preserve unrelated worktree changes.
- Do not alter `.env`, committed lockfiles, generated `.next/` output, or SQLite runtime data unless the task explicitly requires it.
- Do not silently catch network or parsing failures. Preserve the source fallback chain and meaningful HTTP error statuses.
- Keep route cache headers appropriate to their data: 24-hour entries for dictionary lookups and 1-hour entries for the Word of the Day or AI fallback, unless requirements justify a change.

## Validation

- Run focused parser validation after dictionary parser or adapter changes:

  `bun scripts/test-mw-parser.ts`

- Run the repository linter after code changes:

  `npm run lint`

- Run a production build after App Router, routing, layout, or dependency changes:

  `npm run build`

- If changing standalone/runtime behavior, run the relevant script under `tests/` before completing the task.
- Verify environment-dependent external lookups with the mock Merriam-Webster server or the existing Wiktionary/AI fallback paths when keys or network access are unavailable.
