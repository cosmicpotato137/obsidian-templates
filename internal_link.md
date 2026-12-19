<%*
const files = app.vault.getFiles().sort((a, b) => a.path.localeCompare(b.path));
const file = await tp.system.suggester(f => f.path, files, true, "Search for a file");
const text = (await tp.system.prompt("Link text (leave blank to use filename)"))?.trim() || file.basename;
%><a href="<% file.path %>" class="internal-link" target="_blank"><% text %></a>