# Noor Family Map — Doha

A Muslim family-friendly map of Doha: halal food, mosques and prayer spaces,
toilets and baby-changing, nursing/parent rooms, kids' play areas, halal
groceries and family hotels — with structured community contributions and a
trust layer (pending → community-confirmed → verified).

**Live prototype:** https://ridoine-git.github.io/noor-family-map/

## Status

Prototype. Base places come from OpenStreetMap (queried via the Overpass API,
24 Dec 2026). Community contributions are stored **locally on your device
only** (localStorage) with JSON export/import — there is no server or account
yet. Halal status is never inferred: a place is only shown as certified when
a certifier name and certificate photo are provided; otherwise it is labelled
"halal status not verified". Always verify on site.

## Data & attribution

Map data © OpenStreetMap contributors, available under the
[Open Database License (ODbL)](https://www.openstreetmap.org/copyright).
Tiles © OpenStreetMap contributors. Built with Leaflet.

## Categories

Seven agreed categories (halal food, mosque/prayer, toilets & baby change,
nursing/parent room, kids play, halal groceries, family hotel) plus
**✨ Other family place** for places that fit none of them. "Other" places
still need clear family relevance: contributors tick the generic amenities
they saw and/or explain what makes the place family-friendly, and may
suggest a new category name. Suggestions are stored with the contribution
(JSON export included) for taxonomy learning — they do not create a category
instantly. Moderation can reclassify a place, and a suggested category can
graduate into the agreed list when many places cluster under it. Places whose
OpenStreetMap type doesn't fit the taxonomy fall back to the generic
"Other" questionnaire instead of being forced into wrong questions.
