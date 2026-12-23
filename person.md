---
tags:
  - person
Date: <% tp.date.now() %>
labels:
status:
---
<% tp.file.move(tp.app.vault.config.newFileFolderPath + "/" + await tp.system.prompt("Name")) %>

## Notes