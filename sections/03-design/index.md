---
title: Design
has_children: false
nav_order: 4
---

# Design

A trip fixes who can play. An episode records what happened and who has voted. The distinction matters when a traveller tries to join after voting has started. A new member would change the number of votes needed to finish every open episode. Sillycation avoids that ambiguity by locking membership when the creator activates the trip.

This chapter describes the [integrated backend at revision 98994c4](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/tree/98994c4a32dcf51a20e14712af525b366d74f1e9/sillycation). The [requirements](../02-requirements/) define the intended browser experience. Frontend integration and dashboard acceptance (FR-21) remain unverified at this revision.

## Architecture

The backend uses a hexagonal architecture. Consider the rule that a protagonist cannot vote on their own story. A client can hide a voting button, but a participant can also send a request directly. The same domain rule must apply in either case.

| Component | Responsibility during a vote |
| --- | --- |
| [HTTP adapter](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/98994c4a32dcf51a20e14712af525b366d74f1e9/sillycation/adapters/api/routes/episodes.py) | Reads the authenticated identity and request data, invokes a command and returns a response. |
| [Application use case](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/98994c4a32dcf51a20e14712af525b366d74f1e9/sillycation/application/voting_use_cases.py) | Loads the episode and its trip, derives eligible voters and asks the episode to record the vote. |
| [Domain model](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/98994c4a32dcf51a20e14712af525b366d74f1e9/sillycation/domain/episode.py) | Checks eligibility and state, rejects duplicates and decides whether voting is complete. |
| [Repository ports](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/98994c4a32dcf51a20e14712af525b366d74f1e9/sillycation/application/ports/repositories.py) | Define the operations the application needs to load and save users, trips and episodes. |
| [Persistence adapter](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/98994c4a32dcf51a20e14712af525b366d74f1e9/sillycation/adapters/persistence/episode_repository.py) | Maps the episode and its votes to relational data and reconstructs them on a later read. |

The use cases depend on the ports. The domain can evaluate the voting rule without starting a web server or opening a database. The [application factory](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/98994c4a32dcf51a20e14712af525b366d74f1e9/sillycation/adapters/api/app.py) connects the adapters at startup.

## Infrastructure

In the local setup, multiple clients can address one HTTP service at a configured base URL. The service runs the use cases and accesses a SQLite file on the same host. Clients exchange JSON through the versioned REST API under `/api/v1`. Only the backend needs the database location.

With authentication enabled, the application registers login and protected game routes. A client sends a bearer token with each protected request. The server checks identity and the permissions for the requested trip. A token alone does not grant membership.

## Modelling

### Domain-driven design

The [domain specification](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/98994c4a32dcf51a20e14712af525b366d74f1e9/docs/domain_model_specification.md) groups the rules into four bounded contexts. They share one backend process. Each context answers a different question about the same game.

| Context | Question | Model |
| --- | --- | --- |
| Identity and access | Who is acting? | A [User](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/98994c4a32dcf51a20e14712af525b366d74f1e9/sillycation/domain/user.py) has a stable identifier, username, email and password hash. A user can belong to several trips. |
| Trip management | Who belongs to this trip and when can they play? | [Trip](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/98994c4a32dcf51a20e14712af525b366d74f1e9/sillycation/domain/trip.py) controls participants, join requests, the invitation code, dates and lifecycle. |
| Episode and voting | Who can publish or rate this story? | Episode owns its votes and distinguishes the author from the protagonist. |
| Ranking | How do completed stories affect the standings? | [RankingService](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/98994c4a32dcf51a20e14712af525b366d74f1e9/sillycation/domain/services.py) calculates entries from membership and completed episodes. |

### Object-oriented modelling

An **aggregate root** controls changes that must remain consistent together. The two main roots are `Trip` and `Episode`. A trip can approve a join request and add a participant in one decision. An episode can accept a vote and close voting in one decision. An episode refers to its trip by ID, so recording a vote does not require loading every other story.

[Value objects](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/98994c4a32dcf51a20e14712af525b366d74f1e9/sillycation/domain/value_objects.py) capture rules that several operations reuse. For example, `TripPeriod` checks date order and overlap, and `VoteValue` accepts integers from 1 to 5. The creation use cases construct new objects. Repositories use the roots' `restore` methods to reconstruct existing trips and episodes without repeating the original user actions.

### State shared across components

The API sends clients a view of the current state. The database holds the records from which the backend reconstructs that state. A client requests a change, such as submitting a draft, and the server decides whether it is valid. Submission, the last vote and trip completion take effect within the corresponding commands. They do not require a separate event delivery service.

## Interaction

### Joining a trip

A traveller submits an invitation code. The [join use case](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/98994c4a32dcf51a20e14712af525b366d74f1e9/sillycation/application/trip_use_cases.py) checks for overlapping membership in planned or active trips. A pending request does not reserve the dates. If the applicant joins a conflicting trip before the creator approves the request, the approval use case checks again and records a rejection. The applicant stays outside the group.

### Publishing and voting

1. A participant creates a private draft. The [episode use cases](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/98994c4a32dcf51a20e14712af525b366d74f1e9/sillycation/application/episode_use_cases.py) check the trip state, the protagonist's membership and the episode date. Only the author can edit, delete or submit the draft.
2. Submission makes the episode visible to the group and opens voting automatically. The author can vote unless they are also the protagonist.
3. A voter sends `POST /api/v1/episodes/{episode_id}/votes`. The application takes the fixed membership and excludes the protagonist. The episode accepts at most one vote from each eligible member.
4. The last eligible vote completes the episode. A subsequent [ranking request](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/98994c4a32dcf51a20e14712af525b366d74f1e9/sillycation/application/ranking_use_cases.py) includes its score in the protagonist's total.

The public [trip read routes](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/98994c4a32dcf51a20e14712af525b366d74f1e9/sillycation/adapters/api/routes/trip_reads.py) expose participants, episodes and ranking separately. The module also defines a dashboard route, but the application factory does not register that route in the public app. Whether the browser combines these reads or uses a dedicated endpoint remains open.

## Behaviour

| Lifecycle | Allowed transitions and conditions |
| --- | --- |
| [Trip state diagram](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/98994c4a32dcf51a20e14712af525b366d74f1e9/docs/Diagrams/trip-state-diagram.puml) | `PLANNED → ACTIVE → COMPLETED → ARCHIVED`. Only the creator advances the trip. Activation requires at least two members and the start date to have arrived. Completion requires the end date to have arrived and no unresolved episodes. Archiving moves the read-only result out of the default list. |
| [Episode state diagram](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/98994c4a32dcf51a20e14712af525b366d74f1e9/docs/Diagrams/episode-state-diagram.puml) | `DRAFT → SUBMITTED → VOTING → COMPLETED`. Submission passes through `SUBMITTED` within one operation. Clients see `VOTING` without a second command. The score remains unavailable until everyone eligible has voted. |

**Why exact scores matter.** Three episodes with a mean of 10/3 each give one participant 10 points. Two episodes worth 5 each give another participant the same total. Rounding each mean first could break the tie. The domain uses fractions and sums the scores before presentation. It sorts equal totals by user ID for a stable display, while both participants retain first place. A participant with a lower total comes third. Members with no completed stories still appear with zero points.

## Data-related aspects

The [relational schema](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/98994c4a32dcf51a20e14712af525b366d74f1e9/sillycation/adapters/persistence/tables.py) links accounts to trips through participant and join request records. Episodes refer to the trip, author and protagonist. Votes refer to the episode and voter. A unique constraint on that pair protects against duplicate votes. Scores and rankings are derived from the stored records, so there is no separate leaderboard to synchronise after a restart.

[Transactional commands](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/98994c4a32dcf51a20e14712af525b366d74f1e9/sillycation/application/transactional.py) use one [SQLite unit of work](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/98994c4a32dcf51a20e14712af525b366d74f1e9/sillycation/adapters/persistence/unit_of_work.py) per write. It starts `BEGIN IMMEDIATE` before reading the records needed for the decision. If two people vote at once, the second writer must wait for the first transaction or time out. This serialises writes across the database, including writes for unrelated trips. In return, two writers cannot both decide that the same earlier set of votes is current.

The command commits before returning a successful result. A failure before commit rolls back the changes. Read operations use separate repository transactions, so two successive API reads may reflect different states if a vote arrives between them.
