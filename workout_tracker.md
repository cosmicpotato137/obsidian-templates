---
tags:
  - base
  - tracker
  - workout
Date:
  - 2026-02-22
Exercise: <% exercise = await tp.system.prompt("New exercise") %>
---
<% tp.file.rename(exercise) %>
```button
name Log Workout
type command
action Templater: Create workout_log
```
## Description

## Volume Over Time

```dataviewjs
eval(await dv.io.load("Scripts/exerciseChart.js"));
```

## Exercise Log


```base
filters:
  and:
    - this.Exercise == Exercise
    - this.file != file
formulas:
  Volume: reps * sets * weight
views:
  - type: table
    name: Table
    order:
      - file.name
      - formula.Volume
    sort:
      - property: Date
        direction: DESC

```
