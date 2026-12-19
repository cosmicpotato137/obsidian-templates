---
tags:
  - workout
  - log
Date: <% date = tp.date.now() %>
Exercise: <%*
  logFilePath = tp.file.path(true);
  logDir = logFilePath.substring(0, logFilePath.lastIndexOf("/") + 1);
  
  exercise = (await tp.user.findFile(fileTypes = ["md"], filePath = "Notes", showNewFile = true, newFilePrompt = "Create new exercise", newFileTemplate = "workout_tracker", skipUserPrompt = true, tags = ["workout", "tracker"])).basename;
  %>"[[<% exercise %>]]"
Sets: <% sets = await tp.system.prompt("Sets") %>
Reps: <% reps = await tp.system.prompt("Reps") %>
Weight: <% weight = await tp.system.prompt("Weight") %>
---
<%*
  let baseName = exercise + " " + date;
  let targetPath = logDir + baseName + ".md";
  let i = 1;
  while (app.vault.getAbstractFileByPath(targetPath)) {
    targetPath = logDir + baseName + " " + i + ".md";
    i++;
  }
  await app.vault.rename(app.vault.getAbstractFileByPath(logFilePath), targetPath);
%>


## Notes