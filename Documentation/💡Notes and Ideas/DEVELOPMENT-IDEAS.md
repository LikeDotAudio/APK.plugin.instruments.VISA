# Development ideas — INSTRUMENTS

← [Notes and Ideas](INDEX.md)

These are directions that the code and its history show. They are not a plan. Roadmap items live only in the APK.audio `roadmap.htm`.

## The BIM part as the root

Panels, command tables and family roles come from the BIM part (ROAD-3565). This library is the build-time copy that nodes read.

## GRAB: proven queries, stacked

A model GRAB holds only queries that a unit answered alone. One unknown header spoils a stacked answer, so evidence comes first.

## Settings and measurements apart

`utopia: reading` marks the queries that measure. The stacked message holds data from one instant, not the settings.

## Each family stands alone

One repository for each family keeps the panel, the SDK and the history of a family together. Readers still read paths, so no reader changed.

## The whole surface of a box

Each SDK page gives inputs and outputs at three levels: connectors, API arguments and bus topics. A patch drawing can then use real terminals.

## Data, not code

Baselines and donors moved from Python literals to JSON. A change to them is now a readable diff with a schema.
