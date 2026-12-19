---
tags:
  - base
  - tracker
  - workout
  - therapy
Date:
  - 2026-02-22
Exercise: <% exercise = await tp.system.prompt("New therapy") %>
---
<% tp.file.rename(exercise) %>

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
views:
  - type: table
    name: Table
    sort:
      - property: Date
        direction: DESC

```
