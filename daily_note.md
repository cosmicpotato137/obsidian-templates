---
tags:
  - daily-note
  - base
Date: <% tp.file.title %>
---
## Today's Notes

```base
views:
  - type: table
    name: Created Today
    filters:
      and:
        - this.Date == Date
    sort:
      - property: file.mtime
        direction: DESC
  - type: table
    name: Modified Today
    filters:
      and:
        - file.mtime == this.Date

```
