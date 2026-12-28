---
title: Development
has_children: false
nav_order: 5
---

# Development

This chapter follows one feature, voting, from its first domain rules to an acceptance test that reopens the database. It describes the backend at [Artifact revision 344fc87](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/commit/344fc87a1d21a0d6a8078eaabb1832c8c9e13290). Browser integration and acceptance of the trip dashboard (FR-21) remain open at this revision.

## DVCS

The project uses separate Git repositories for the application and the report. Changes to Artifact target `master`. Changes to the report target `main`, the source branch for GitHub Pages.

The voting history illustrates how branch names and Conventional Commit prefixes identify the purpose of a change.

| Branch and pull request | Change |
| --- | --- |
| [feat/vote-domain, #10](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/pull/10) | Added voting and automatic completion to the episode, together with unit tests. |
| [feat/application-voting-use-case, #16](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/pull/16) | Connected the voting rule to the trip and episode repositories through an application use case. |
| [fix/ranking-ties, #44](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/pull/44) | Corrected the calculation of equal totals and linked the fix to [issue #43](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/issues/43) with `Closes #43`. |
| [test/acceptance-ranking-ties, #51](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/pull/51) | Exercised the tie through the public API and updated the evidence for the affected requirements. |

For example, the signed commit on the last branch became a separate squash commit on `master`. Its subject, `test: verify persistent ranking ties through the public API (#51)`, keeps the link to the discussion and checks. GitHub shows no formal review submissions for #44 or #51. Signature verification alone provides no evidence of peer review.

## Implementation details

### Requests and identity

The backend uses HTTP because each action has a clear request and response. For example, a participant sends a JSON body such as `{"value": 4}` to `POST /api/v1/episodes/{episode_id}/votes`. The [request schema](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/344fc87a1d21a0d6a8078eaabb1832c8c9e13290/sillycation/adapters/api/schemas/requests.py) requires an integer from 1 to 5. Sending the string `"4"` fails validation. The [route](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/344fc87a1d21a0d6a8078eaabb1832c8c9e13290/sillycation/adapters/api/routes/episodes.py) takes the voter identity from authentication, so the client only supplies the rating.

The [password adapter](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/344fc87a1d21a0d6a8078eaabb1832c8c9e13290/sillycation/adapters/passwords.py) uses Argon2id to hash and verify passwords. After login, the client can send a signed JSON Web Token with subsequent requests. The [token adapter](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/344fc87a1d21a0d6a8078eaabb1832c8c9e13290/sillycation/adapters/api/jwt_tokens.py) checks the signature, issuer, audience and validity period. The token identifies the user. To decide whether that user can vote, the [application](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/344fc87a1d21a0d6a8078eaabb1832c8c9e13290/sillycation/application/voting_use_cases.py) loads the current trip and excludes the protagonist from the eligible participants. The episode then checks the voting state, eligibility and previous votes.

### Storage and concurrent updates

The [episode repository](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/344fc87a1d21a0d6a8078eaabb1832c8c9e13290/sillycation/adapters/persistence/episode_repository.py) uses SQLAlchemy Core to query a SQLite file. It restores an episode with its votes and replaces the corresponding rows when saving. Two writers reading the same old vote list could otherwise overwrite each other's changes.

The [SQLite unit of work](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/344fc87a1d21a0d6a8078eaabb1832c8c9e13290/sillycation/adapters/persistence/unit_of_work.py) starts a write transaction before loading the data for a command. This keeps the read, decision and save together. [Concurrent command tests](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/344fc87a1d21a0d6a8078eaabb1832c8c9e13290/tests/integration/test_sql_concurrent_commands.py) exercise two different voters submitting at once and one voter submitting twice. The first case must retain both votes. The second must preserve the accepted value and reject the duplicate.

### From a reported defect to a regression test

Issue #43 exposed a rounding problem. Adding three rounded values of 10/3 could produce a total just below 10. Another participant with two scores of 5 would then appear ahead. The fix keeps exact fractions in the domain and converts them to decimal values in the [API response mapper](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/344fc87a1d21a0d6a8078eaabb1832c8c9e13290/sillycation/adapters/api/mappers.py).

The [ranking unit tests](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/344fc87a1d21a0d6a8078eaabb1832c8c9e13290/tests/unit/test_ranking_service.py) check equality inside the domain. The [acceptance test](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/344fc87a1d21a0d6a8078eaabb1832c8c9e13290/tests/acceptance/test_ranking.py) creates six episodes for four travellers, casts the votes and checks positions 1, 1, 3 and 4. It then starts a new application against the same SQLite file and compares the full ranking. This checks that saving and reloading the data preserves the result.

## Technological details

The [project configuration](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/344fc87a1d21a0d6a8078eaabb1832c8c9e13290/pyproject.toml) requires Python 3.11 or later within Python 3. The project declares runtime and development dependencies separately, and the Poetry [lockfile](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/344fc87a1d21a0d6a8078eaabb1832c8c9e13290/poetry.lock) records resolved versions. FastAPI exposes the HTTP routes and OpenAPI documentation. Pydantic validates request bodies. Uvicorn runs the application. SQLite keeps local storage in a file without requiring a separate database server.

### Testing and quality checks

Test-driven development (TDD) calls for a failing test before the implementation, followed by a passing test and refactoring. The recorded commits for #10 and #16 each contain both production code and tests. They show which rules the tests cover. They cannot establish the order in which the code and tests were written. The public acceptance case in #51 was added after the fix in #44.

The [GitHub Actions workflow](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/344fc87a1d21a0d6a8078eaabb1832c8c9e13290/.github/workflows/check.yml) uses the same Poe tasks available locally through `poetry run poe`.

| Task | Purpose |
| --- | --- |
| `compile` | Check that the application and test files compile. |
| `static-checks` and `format-check` | Run Ruff lint and formatting checks and Mypy type checks. |
| `test` | Run the pytest suite across the configured operating systems and Python versions. |
| `coverage`, `coverage-report` and `coverage-html` | Run pytest under Coverage.py and produce text and HTML reports. |

The [post-merge run for 344fc87](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/actions/runs/52339777701) failed. Preliminary checks and all six Linux and Windows test jobs passed. GitHub could not allocate hosted macOS runners for Python 3.11, 3.12 or 3.13. All three jobs were cancelled before any step ran, and deployment was skipped. This run provides no macOS test result.

The [acceptance matrix](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/344fc87a1d21a0d6a8078eaabb1832c8c9e13290/docs/acceptance/traceability-matrix.md) records the remaining dashboard gap. The API tests exercise server behaviour. Completing FR-21 still requires checking the integrated browser experience, including the updated ranking and episode states.
