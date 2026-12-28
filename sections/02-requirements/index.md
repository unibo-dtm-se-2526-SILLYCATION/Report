---
title: Requirements
has_children: false
nav_order: 3
---

# Requirements

The [final specification, version 1.0](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/98994c4a32dcf51a20e14712af525b366d74f1e9/docs/requirements_specification_final.md) defines the scope. Each ID below links to the full requirement, user story and Definition of Done. The tables summarise what a reviewer should observe. They do not record test results.

## User stories

- **Registered user.** As a traveller, I want to request access with a code so that the organiser can confirm I belong to the group.
- **Trip creator.** As the organiser, I want to check the guest list before starting so that the same group takes part throughout the game.
- **Participant.** As a member, I want to save a story privately and correct it before others see it. I also want to see which stories still need votes so that we can finish the game.
- **Returning participant.** As a member of a past trip, I want to reopen its final ranking without changing the result.

## Terms used in the game

An **episode** records one incident. Its **author** writes it. Its **protagonist** is the participant whose total receives the episode score. They can be the same person. An **eligible voter** is any member of the fixed group except the protagonist.

For example, if four friends travel together and the three eligible voters give a story 2, 4 and 5, its score is 11/3. Only the last vote makes that score final. The protagonist receives the mean, even if a different friend wrote the story.

## Functional requirements

The minimum viable product (MVP) requires FR-01 through FR-21. The order below follows a trip from registration to the archive. The three extensions in section 8 of the specification can be deferred.

### Accounts and membership

| ID | Acceptance criteria |
| --- | --- |
| [FR-01](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/98994c4a32dcf51a20e14712af525b366d74f1e9/docs/requirements_specification_final.md#L24) | Register with a username, email and password. Reject missing fields and duplicate usernames or emails. Keep the account after restart and store only a password hash. |
| [FR-02](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/98994c4a32dcf51a20e14712af525b366d74f1e9/docs/requirements_specification_final.md#L54) | Accept valid credentials, reject invalid ones and deny anonymous access to protected operations. |
| [FR-03](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/98994c4a32dcf51a20e14712af525b366d74f1e9/docs/requirements_specification_final.md#L78) | Create a planned trip with a name, optional description and both dates. Include the creator as a member. Reject reversed dates or an overlap with a planned or active trip, even by one day. |
| [FR-04](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/98994c4a32dcf51a20e14712af525b366d74f1e9/docs/requirements_specification_final.md#L121) | Give each trip a unique code that the creator can retrieve. Reject unknown codes and codes for trips no longer planned. |
| [FR-05](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/98994c4a32dcf51a20e14712af525b366d74f1e9/docs/requirements_specification_final.md#L146) | A valid code creates a pending request that survives a restart. Reject existing members, duplicate pending requests and applicants with overlapping planned or active trips. |
| [FR-06](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/98994c4a32dcf51a20e14712af525b366d74f1e9/docs/requirements_specification_final.md#L185) | The creator can list pending requests. Only the creator can approve or reject them while the trip is planned. Recheck dates on approval. Only successful approval adds a member. |
| [FR-07](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/98994c4a32dcf51a20e14712af525b366d74f1e9/docs/requirements_specification_final.md#L217) | Show the saved participant list, including the creator, to members only. |

### Trip and episode states

| ID | Acceptance criteria |
| --- | --- |
| [FR-08](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/98994c4a32dcf51a20e14712af525b366d74f1e9/docs/requirements_specification_final.md#L239) | Only the creator can advance a trip from planned to active to completed to archived, one step at a time. Activation requires the start date to have arrived and at least two members. It locks membership. |
| [FR-09](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/98994c4a32dcf51a20e14712af525b366d74f1e9/docs/requirements_specification_final.md#L308) | Only members of an active trip can create a private draft. Record the author and require a title, description, date within the trip and protagonist from the group. |
| [FR-10](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/98994c4a32dcf51a20e14712af525b366d74f1e9/docs/requirements_specification_final.md#L351) | Only the author may edit or delete a draft. Validate edits and refuse changes after submission. |
| [FR-11](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/98994c4a32dcf51a20e14712af525b366d74f1e9/docs/requirements_specification_final.md#L377) | Only the author may submit a valid draft during an active trip. Submission makes it visible to members and fixes its content. |
| [FR-12](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/98994c4a32dcf51a20e14712af525b366d74f1e9/docs/requirements_specification_final.md#L414) | Submission automatically opens voting. Accept votes only while the trip is active and the episode is in the voting state. |

### Votes and ranking

| ID | Acceptance criteria |
| --- | --- |
| [FR-13](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/98994c4a32dcf51a20e14712af525b366d74f1e9/docs/requirements_specification_final.md#L444) | Save one integer from 1 to 5 per eligible voter and episode. Reject invalid values, repeat votes, edits and deletions. |
| [FR-14](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/98994c4a32dcf51a20e14712af525b366d74f1e9/docs/requirements_specification_final.md#L475) | Reject the protagonist’s vote. Allow the author to vote if someone else is the protagonist. |
| [FR-15](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/98994c4a32dcf51a20e14712af525b366d74f1e9/docs/requirements_specification_final.md#L499) | Keep voting open until all eligible members have voted. The last vote completes the episode automatically and blocks further votes. |
| [FR-16](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/98994c4a32dcf51a20e14712af525b366d74f1e9/docs/requirements_specification_final.md#L535) | Expose the arithmetic mean of valid stored votes through the API only after completion. |
| [FR-17](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/98994c4a32dcf51a20e14712af525b366d74f1e9/docs/requirements_specification_final.md#L564) | List all members by descending sum of completed episode scores attributed to them as protagonists. Include members with zero points. |
| [FR-18](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/98994c4a32dcf51a20e14712af525b366d74f1e9/docs/requirements_specification_final.md#L600) | Give equal totals the same position and skip the occupied places consistently. Totals of 10, 10 and 3 must yield positions 1, 1 and 3. |

### Closure and dashboard

| ID | Acceptance criteria |
| --- | --- |
| [FR-19](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/98994c4a32dcf51a20e14712af525b366d74f1e9/docs/requirements_specification_final.md#L634) | Only the creator can complete an active trip on or after its end date. Any draft, submitted episode or open vote blocks completion. Afterwards, keep the final ranking readable and reject changes to game data. |
| [FR-20](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/98994c4a32dcf51a20e14712af525b366d74f1e9/docs/requirements_specification_final.md#L675) | Only the creator may archive a completed trip. Remove it from the default list and preserve read-only history for its members. |
| [FR-21](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/98994c4a32dcf51a20e14712af525b366d74f1e9/docs/requirements_specification_final.md#L711) | Only members may view trip details, status, participants, episodes, their states, completed scores and ranking. Check updates after voting, final standings after closure and archived history through the API and browser. |

### Optional extensions outside the MVP

| ID | Acceptance criteria |
| --- | --- |
| [FR-22](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/98994c4a32dcf51a20e14712af525b366d74f1e9/docs/requirements_specification_final.md#L750) | Allow members to comment on episodes during an active trip. Retain the author and episode, exclude outsiders and block new comments after closure. |
| [FR-23](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/98994c4a32dcf51a20e14712af525b366d74f1e9/docs/requirements_specification_final.md#L777) | Allow an episode without a picture or with one valid picture reference. Reject unsupported files and apply the episode’s visibility rules. |
| [FR-24](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/98994c4a32dcf51a20e14712af525b366d74f1e9/docs/requirements_specification_final.md#L802) | Identify every first-place participant as a game loser. At completion the creator may add a final picture and penalty text. Allow closure without either and preserve any supplied details unchanged in the dashboard and archive. |

## Non-functional requirements

| ID | Acceptance criteria |
| --- | --- |
| [NFR-01](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/98994c4a32dcf51a20e14712af525b366d74f1e9/docs/requirements_specification_final.md#L840) | Provide a versioned REST API under `/api/v1`. Check generated OpenAPI request and response schemas, consistent HTTP errors and access to documentation during development. |
| [NFR-02](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/98994c4a32dcf51a20e14712af525b366d74f1e9/docs/requirements_specification_final.md#L869) | Initialise a clean relational database. Verify that accounts, trips, requests, membership, episodes, votes and any final trip data survive a restart through repository integration tests. |
| [NFR-03](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/98994c4a32dcf51a20e14712af525b366d74f1e9/docs/requirements_specification_final.md#L894) | Verify secure password hashing and authentication. Test that outsiders cannot read private data and ordinary members cannot perform creator-only actions. Check HTTP errors for denied operations. |
| [NFR-04](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/98994c4a32dcf51a20e14712af525b366d74f1e9/docs/requirements_specification_final.md#L918) | Run domain, integration and acceptance tests in CI. Map acceptance scenarios to functional requirements. Report at least 70% overall coverage and meaningful Web API coverage. |
| [NFR-05](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/98994c4a32dcf51a20e14712af525b366d74f1e9/docs/requirements_specification_final.md#L945) | Run build or syntax checks, static analysis and tests on pushes and pull requests in GitHub Actions. Fail the workflow on errors, display results and provide equivalent local commands. |
| [NFR-06](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/98994c4a32dcf51a20e14712af525b366d74f1e9/docs/requirements_specification_final.md#L969) | Review and document domain boundaries. Keep business rules in the domain, database code behind repository interfaces and core logic out of HTTP handlers. Dependencies must point towards the domain. |
| [NFR-07](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/98994c4a32dcf51a20e14712af525b366d74f1e9/docs/requirements_specification_final.md#L993) | Under documented local conditions, ordinary requests without uploads should normally finish within one second. Check ranking responsiveness and inspect dashboard queries for repeated per-item reads. |
| [NFR-08](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/98994c4a32dcf51a20e14712af525b366d74f1e9/docs/requirements_specification_final.md#L1014) | Manually exercise the main workflow on desktop and mobile-sized browsers. Check form feedback, clear states and voting in few steps. The client must use the versioned API and leave business validation to the backend. |
| [NFR-09](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/98994c4a32dcf51a20e14712af525b366d74f1e9/docs/requirements_specification_final.md#L1040) | From a clean environment, follow the README to install declared dependencies with Poetry, initialise storage, run the app and execute tests. Include Docker configuration if deployment requires it. |

## Implementation constraints

The specification requires SQLAlchemy for relational persistence, GitHub Actions for continuous integration and Poetry for reproducible setup. It permits SQLite to keep deployment lightweight. Domain-driven design and hexagonal architecture keep the game rules independent of the database and web framework. These are project constraints from NFR-02, NFR-05, NFR-06 and NFR-09.
