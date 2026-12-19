<%*
const exts = ["png", "jpg", "jpeg", "gif", "svg", "webp", "bmp", "avif"];
const files = app.vault.getFiles().filter(f => exts.includes(f.extension.toLowerCase())).sort((a, b) => a.path.localeCompare(b.path));
const file = await tp.system.suggester(f => f.path, files, true, "Search for an image");
const alt = (await tp.system.prompt("Alt text (leave blank to use filename)"))?.trim() || file.basename;
const width = "auto";
%><img src="<% file.path %>" width=<% width %> alt="<% alt %>" style="height: 1.5em; vertical-align: -.5em; margin:0px">