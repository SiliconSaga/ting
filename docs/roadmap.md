# Roadmap and design notes

Ideas and known gaps for iterations after the pilot. Nothing here is
built unless it says so. The pilot's own design and plan live upstream
(see [index.md](index.md)).

## Open (uncoded) surveys

A Google-Form-style survey: anyone with the URL answers once, no
envelope code.

- **Implement as self-issued codes.** The open URL mints a `Code` row
  on first visit and cookies it, so the response, persistence and
  aggregation stack is reused unchanged.
- **Dedup is by cookie, best effort.** No IP rate limit; clearing
  cookies defeats it, and that is accepted. A server-burned token is
  the next tier if abuse appears.
- **Results integrity.** Aggregate open responses separately from
  coded ones ("verified, one per family" versus "any visitor"), and
  give `/summary` a tier label or a separate section so it cannot
  overstate credibility.
- **Likely schema change:** a `cohort.is_open` flag plus a UI
  affordance.
- **Widgets.** The four sandbox types (checkboxes, radio, short_text,
  long_text) are meant to host it. `validate_payload` already handles
  them; `survey/show.html` still dispatches only ranking, NPS and
  likert.
- **Stretch:** pass open responses through to a Google Form or Sheet,
  so the community keeps its view while ting holds the canonical data.

## Vouching for incident reports

Unverified anonymous reports get weaponized, so each report carries a
vouch count.

- A vouch needs a code from a *different* family.
- A public threshold, e.g. 3 independent vouches before a report
  appears in the public summary. Signed reports (reporter identified
  off-site) need fewer.
- Vouching is its own budget, separate from voting and endorsement, so
  it does not dilute the advocacy signal.

## Board responses

- **Admin bulletin:** one text field shown to every code holder on
  their next visit. The `bulletins` table and `ting bulletin post`
  exist; nothing renders them to code holders yet.
- Rare admin-to-specific-code messages.
- The board sees only aggregates and comment bodies, never code
  identifiers.
- The aggregate view exports as a one-page PDF for the meeting tablet.

## Who watches the watchers

The author and host can mint codes through the CLI and could in theory
stuff the results. Options:

- An open-source audit trail, with at least one outside observer
  invited to watch it.
- **A one-time code-generation event**, after which no further codes
  can be minted, with the generated count published. The school can
  then check it received exactly that many envelopes. Probably the
  simplest credible answer.

## Display and analytics

- **Ranking display:** "% who put X first / in the top 2 / top 3" as
  grouped bars rather than one Borda bar, for a non-statistician board
  audience. Keep Borda as an expandable detail.
- **Session-aware duration:** derive per-code sessions with a gap rule
  (>60 min between responses starts a new session), emit
  `survey_session_completed`, and record the total interaction span.
- **Sentiment over time:** election-style drift charts of what parents
  support, sortable and filterable by time. Possibly NPS for the
  board, the PTA and the site itself.

## Known gaps

| Area | Gap | Direction |
|---|---|---|
| Tests | No coverage for `ting demo populate`, `ting snapshot`, `ting report`, or the HTMX out-of-band tab-counter refresh | Add them |
| Integration tests | All share one session-scoped testcontainer Postgres | A container per module, or a schema per test |
| Retention | `summary_snapshots` has none | A trim CronJob beside the snapshot CronJob, once that is wired (see [deployment.md](deployment.md)) |
| `/privacy` | No retention statement, no delete-my-responses path | Add both |
| `demo populate` | Endorsements use a broad `except Exception` plus `rollback`, which aborts the whole run | `except IntegrityError` with a savepoint, or `ON CONFLICT DO NOTHING` |
| Ranking widget | Pointer-only (SortableJS), a real WCAG gap | ARIA move-up/move-down buttons plus `aria-live` announcements |
| Slugs | `Question.slug` and `Survey.slug` are globally unique | Composite uniqueness, with URL disambiguation such as `/respond/{survey_slug}/{question_slug}` |
| Borda | No dedup guard on options or ballots | Cheap defensive hardening |
| Markup | Survey progress counts render in both `_tabs.html` and `list.html` | Extract a partial if a third place needs it |

## Refactors

- `_ctx(request, **extra)` is duplicated across the route modules.
  Extract it; the best single cleanup.
- `seed_loader.py` validation could become a Pydantic schema.
- A `TimestampMixin` for the `created_at` boilerplate.
- Split `build_summary` (~160 lines) by question type once new types
  start aggregating.
- **`ruff format` adoption is deferred.** It would reformat over half
  the files. Adopt it as one isolated commit on a clean tree, checking
  hand-wrapped constructs first (the `_STATUS_COPY` dict in
  `src/ting/app.py`), then consider having `lint` run
  `ruff format --check`.

## Beyond the MVP

- **Next:** a backing Google Sheet; moderation tooling; login;
  personalized board responses; identity proofing beyond codes;
  real-time updates; a native mobile app.
- **Later:** Keybase-style opt-in off-site vouching; cross-school
  federation; a town-level instance; OpenCollective integration for
  pledged funds.

## Positioning

- Not PTA-only: the PTA is the channel and fiscal sponsor, but the
  platform is for anyone with a code.
- Not anti-board or anti-union: it produces digestible aggregates
  *for* the board.
- It must not require board buy-in to launch.
- A supplement to public comment, not a replacement — the answer to
  the "unaccountable website replacing public input" critique.
- **District acceptance is unconfirmed:** whether NJ public schools can
  accept private funding earmarked for a staff position. If not, money
  flows through the PTA or another 501(c)(3) for a programmatic
  purpose. Consider pro bono school-finance counsel.
