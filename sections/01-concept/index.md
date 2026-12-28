---
title: Concept
has_children: false
nav_order: 2
---

# Concept

A group of friends is waiting for a train. One traveller proudly leads everyone to the right platform at the wrong station. Someone writes about it in the group chat. By the end of the trip, the story is buried under messages about tickets and meeting times. Who remembers the details, and did everyone get a chance to vote?

Sillycation is a web application for turning moments like this into a private game for a trip. A participant records the story, names the person at its centre and shares it with the group. Everyone except that person votes. The group can then see how each story contributes to the trip ranking.

## How a group would use it

- **Before departure**, one friend creates the trip and shares an invitation code. The creator decides who joins. Having the code alone does not give access to the group's stories.
- **During the trip**, participants can use a phone browser to write a draft when something happens and return later to submit it or vote. They do not have to be online together. The group stays fixed once the game starts, so each story has a known set of voters.
- **After the trip**, the creator can close the game once the end date arrives and every story is resolved. Participants can revisit the final ranking and stories from a phone or desktop browser, even after the creator moves the trip to the archive.

## What the group keeps

The application needs to retain accounts, trip dates, join requests, membership, stories and votes in a relational database. This lets a traveller resume a draft or finish voting after a restart. The ranking follows from the completed stories, so a group can check why two friends share a position.

The [requirements](../02-requirements/) describe the intended browser experience. At the [reference revision](https://github.com/unibo-dtm-se-2526-SILLYCATION/Artifact/blob/98994c4a32dcf51a20e14712af525b366d74f1e9/docs/acceptance/traceability-matrix.md), dashboard acceptance is still partial. The browser workflow remains to be verified.
