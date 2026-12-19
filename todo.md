---
tags:
  - todo
Date: <%* let date = tp.date.now("YYYY-MM-DD"); let offset = 0; while (tp.file.find_tfile("TODO " + date)) { offset++; date = tp.date.now("YYYY-MM-DD", offset); }-%><% date %>
Checked: 0
Unchecked: 1
---
```dataviewjs
// Tracks the number of checked and unchecked boxes
eval(await dv.io.load("Scripts/todoCount.js"));
```
<% await tp.file.rename(date + " TODO") %>

- [ ] 