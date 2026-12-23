---
tags:
  - todo
Date: <%* let date = tp.date.now("YYYY-MM-DD"); let offset = 0; while (tp.file.find_tfile("TODO " + date)) { offset++; date = tp.date.now("YYYY-MM-DD", offset); }-%><% date %>
Checked: 0
Unchecked: 1
---
<% tp.user.jsCodeBlock("Scripts/todoCount.js") %>
<% await tp.file.rename(date + " TODO") %>

- [ ] 