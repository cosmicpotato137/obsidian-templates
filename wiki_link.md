<%*
const text = tp.file.selection();
const query = text.trim();
const { requestUrl, Notice } = tp.obsidian;
const api = "https://en.wikipedia.org/w/api.php";

let title = null;

if (!query) {
new Notice("Wikipedia link: no text selected");
} else {
try {
  // 1. Exact title match (follows redirects, normalizes capitalization)
  const exact = await requestUrl(
	`${api}?action=query&format=json&redirects=1&titles=${encodeURIComponent
(query)}`
  );
  const page = Object.values(exact.json.query?.pages ?? {})[0];
  if (page && !("missing" in page) && !("invalid" in page)) {
	title = page.title;
  }

  // 2. Fall back to the top full-text search result
  if (!title) {
	const search = await requestUrl(
	  `${api}?action=query&format=json&list=search&srnamespace=0&srlimit=1&s
rsearch=${encodeURIComponent(query)}`
	);
	title = search.json.query?.search?.[0]?.title ?? null;
  }
} catch (e) {
  new Notice(`Wikipedia lookup failed: ${e.message}`);
}
}

if (title) {
const slug = encodeURIComponent(title.replace(/ /g, "_"))
  .replace(/\(/g, "%28")
  .replace(/\)/g, "%29");
const label = text.replace(/([\[\]])/g, "\\$1");
tR += `[${label}](https://en.wikipedia.org/wiki/${slug})`;
} else {
if (query) new Notice(`No Wikipedia page found for "${query}"`);
tR += text; // leave the selection unchanged
}
%>