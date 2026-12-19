<%*
const text = tp.file.selection();
const query = text.trim();
const { requestUrl, Notice } = tp.obsidian;

const UA = "Mozilla/5.0 (Windows NT 10.0; Win64; x64) "
  + "AppleWebKit/537.36 (KHTML, like Gecko) "
  + "Chrome/124.0 Safari/537.36";
const RESULT_LINKS = ".result:not(.result--ad) a.result__a";

let url = null;

if (!query) {
  new Notice("Search link: no text selected");
} else {
  try {
    const res = await requestUrl({
      url: "https://html.duckduckgo.com/html/?q="
        + encodeURIComponent(query),
      headers: { "User-Agent": UA },
      throw: false,
    });

    const doc = new DOMParser()
      .parseFromString(res.text, "text/html");
    for (const a of doc.querySelectorAll(RESULT_LINKS)) {
      const href = a.getAttribute("href") ?? "";
      if (href.includes("/y.js")) continue; // ad redirect
      // Links are wrapped as //duckduckgo.com/l/?uddg=<real url>
      const u = new URL(href, "https://duckduckgo.com");
      url = u.searchParams.get("uddg") ?? u.href;
      break;
    }

    if (!url) {
      new Notice(`No result for "${query}" `
        + "(DuckDuckGo may have rate-limited the request)");
    }
  } catch (e) {
    new Notice(`Search lookup failed: ${e.message}`);
  }
}

if (url) {
  const safeUrl = url
    .replace(/ /g, "%20")
    .replace(/\(/g, "%28")
    .replace(/\)/g, "%29");
  const label = text.replace(/([\[\]])/g, "\\$1");
  tR += `[${label}](${safeUrl})`;
} else {
  tR += text; // leave the selection unchanged
}
%>