
local html = [=[
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN" "http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" lang="en" xml:lang="en">
<head>
  <meta http-equiv="Content-Type" content="text/html; charset=UTF-8" />
  <title>@TITLE@</title>
  <link rel="icon" type="image/svg+xml" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 64 64'%3E%3Ccircle cx='32' cy='32' r='25' fill='%231E88E5'/%3E%3Cellipse cx='32' cy='32' rx='11.5' ry='24.5' fill='none' stroke='%23FFFFFF' stroke-width='3.5'/%3E%3Cline x1='8' y1='32' x2='56' y2='32' stroke='%23FFFFFF' stroke-width='3.5'/%3E%3Cline x1='10' y1='21' x2='54' y2='21' stroke='%23FFFFFF' stroke-width='3.5'/%3E%3Cline x1='10' y1='43' x2='54' y2='43' stroke='%23FFFFFF' stroke-width='3.5'/%3E%3Ccircle cx='32' cy='32' r='25' fill='none' stroke='%231E88E5' stroke-width='3.5'/%3E%3C/svg%3E" />
  <style id="notecard-styles" type="text/css"></style>
  <script src="https://cdn.jsdelivr.net/npm/markdown-it@14.1.0/dist/markdown-it.min.js"></script>
</head>
<body>

<div id="content"></div>

<script type="text/javascript">
//<![CDATA[
const basePath = new URL(".", location.href).pathname;

async function fetchCachedNotecard(cacheName, name, version) {
  const cacheKey = cacheName + ":" + basePath + ":" + name;
  try {
    const raw = sessionStorage.getItem(cacheKey);
    if (raw) {
      const parsed = JSON.parse(raw);
      if (parsed.v === version) return parsed.text;
    }
  } catch {}

  const text = await fetchNotecard(name);
  try {
    sessionStorage.setItem(cacheKey, JSON.stringify({ v: version, text }));
  } catch {}
  return text;
}

async function fetchNotecard(name) {
  const params = new URLSearchParams({
    name,
    _t: Date.now()
  });

  const response = await fetch("notecard?" + params.toString(), { cache: "no-store" });
  if (!response.ok) {
    throw new Error(`HTTP ${response.status} loading "${name}"`);
  }

  const lines = await response.json();
  if (!Array.isArray(lines)) {
    throw new Error(`Expected JSON array for "${name}"`);
  }

  return lines.map(line => line ?? "").join("\n");
}

async function initPage() {
  try {
    try {
      if (localStorage.getItem("theme") === "dark") {
        document.body.classList.add("dark");
      }
    } catch {}

    const [cssText, layoutText, mdText] = await Promise.all([
      fetchCachedNotecard("moap_styles", "@STYLES_NOTECARD@", @CACHE_VERSION@).catch(() => ""),
      fetchCachedNotecard("moap_layout", "@LAYOUT_NOTECARD@", @CACHE_VERSION@).catch(() => ""),
      fetchCachedNotecard("moap_page", "@NOTECARD@", @CACHE_VERSION@)
    ]);

    if (cssText) {
      document.getElementById("notecard-styles").textContent = cssText;
    }

    const md = window.markdownit({
      html: true,        // Enable HTML tags in source
      linkify: true,     // Autoconvert URL-like text to links
      typographer: true  // Enable smartquotes and other typographic replacements
    });

    const pageHtml = md.render(mdText);
    const finalHtml = layoutText
      ? (layoutText.includes("@CONTENT@")
          ? layoutText.replaceAll("@CONTENT@", () => pageHtml)
          : layoutText + pageHtml)
      : pageHtml;

    const parser = new DOMParser();
    const doc = parser.parseFromString(finalHtml, "text/html");
    const container = document.getElementById("content");
    container.replaceChildren(...doc.body.childNodes);

    for (const oldScript of container.querySelectorAll("script")) {
      const newScript = document.createElement("script");
      for (const attr of oldScript.attributes) {
        newScript.setAttribute(attr.name, attr.value);
      }
      newScript.textContent = oldScript.textContent;
      oldScript.replaceWith(newScript);
    }
  } catch (err) {
    console.error("Error loading page:", err);
  }
}

document.addEventListener("DOMContentLoaded", initPage);
//]]>
</script>
</body>
</html>
]=]

local FACE_MEDIA = 2
local NOTECARD_STYLES = "styles"
local NOTECARD_LAYOUT = "layout"
local NOTECARD_INDEX = "index"

local STYLES_KEY = "s"
local LAYOUT_KEY = "l"
local INDEX_KEY = "i"

local url = ""
local viewVersion = 0
local cacheVersion = 0

local notecardNames = {}
local preloadReady = false
local coPreload = nil

local function show(targetUrl)
    ll.SetPrimMediaParams(FACE_MEDIA, {
        PRIM_MEDIA_CURRENT_URL, targetUrl,
        PRIM_MEDIA_HOME_URL, targetUrl,
        PRIM_MEDIA_AUTO_ZOOM, false,
        PRIM_MEDIA_FIRST_CLICK_INTERACT, true,
        PRIM_MEDIA_PERMS_INTERACT, PRIM_MEDIA_PERM_ANYONE,
        PRIM_MEDIA_PERMS_CONTROL, PRIM_MEDIA_PERM_NONE,
        PRIM_MEDIA_AUTO_PLAY, true,
        PRIM_MEDIA_WIDTH_PIXELS, 2048,
        PRIM_MEDIA_HEIGHT_PIXELS, 1024
    })
end

local function showPage()
    if url ~= "" and preloadReady and #notecardNames > 0 then
        viewVersion += 1
        show(`{url}/{NOTECARD_INDEX}?v={viewVersion}`)
    end
end

local function trim(s)
    return if s then ll.StringTrim(s, STRING_TRIM) else ""
end

local function escapeXml(s)
    return (s:gsub("[&<>\"']", {
        ["&"] = "&amp;",
        ["<"] = "&lt;",
        [">"] = "&gt;",
        ['"'] = "&quot;",
        ["'"] = "&#39;",
    }))
end

local function escapeJsString(s)
    return (s:gsub('[%]\\"\r\n\t<>]', {
        ["\\"] = "\\\\",
        ['"'] = '\\"',
        ["\r"] = "\\r",
        ["\n"] = "\\n",
        ["\t"] = "\\t",
        ["<"] = "\\u003C",
        [">"] = "\\u003E",
        ["]"] = "\\u005D",
    }))
end

local function getNotecardNames()
    notecardNames = {}
    for i = 1, ll.GetInventoryNumber(INVENTORY_NOTECARD) do
        local name = ll.GetInventoryName(INVENTORY_NOTECARD, i)
        if name ~= NOTECARD_STYLES and name ~= NOTECARD_LAYOUT then
            table.insert(notecardNames, name)
        end
    end
end

local function resolveNotecard(name)
    if not name or name == "" then
        return nil
    end
    if table.find(notecardNames, name) then
        return name
    end
    local lower = name:lower()
    for _, n in notecardNames do
        if n:lower() == lower then
            return n
        end
    end
    return nil
end

local function notecardToJson(notecardName)

    local function awaitDataserver(f, ...): string
        local thread = coroutine.running()
        local queryId
        local function onDataserver(id, data)
            if id == queryId then
                LLEvents:off("dataserver", onDataserver)
                if coroutine.status(thread) ~= "dead" then
                    assert(coroutine.resume(thread, data))
                end
            end
        end
        LLEvents:on("dataserver", onDataserver)
        queryId = f(...)
        return coroutine.yield()
    end

    local numLines = tonumber(awaitDataserver(ll.GetNumberOfNotecardLines, notecardName)) or 0
    if numLines == 0 then return "[]" end
    local t = { [numLines] = true }

    return lljson.encode(t, { allow_sparse = true, replacer = function(key, value, parent)
        if parent then
            local data = ll.GetNotecardLineSync(notecardName, key)
            if data == NAK then
                data = awaitDataserver(ll.GetNotecardLine, notecardName, key)
            end
            if data == EOF then data = "" end
            return data
        else
            return value
        end
    end })
end

local function stopPreload()
    if coPreload then
        coroutine.close(coPreload)
        coPreload = nil
    end
end

local function preload()
    local function readStored(name)
        if ll.GetInventoryType(name) == INVENTORY_NOTECARD then
            return notecardToJson(name)
        else
            return "[]"
        end
    end

    stopPreload()
    preloadReady = false
    coPreload = coroutine.create(function()
        ll.LinksetDataWrite(STYLES_KEY, readStored(NOTECARD_STYLES))
        ll.LinksetDataWrite(LAYOUT_KEY, readStored(NOTECARD_LAYOUT))
        ll.LinksetDataWrite(INDEX_KEY, readStored(NOTECARD_INDEX))
        cacheVersion += 1
        preloadReady = true
        coPreload = nil
        showPage()
    end)
    assert(coroutine.resume(coPreload))
end

local function getParam(params, paramName)
    local paramValue = ("&" .. params):match("[?&]" .. paramName .. "=([^&#]*)")
    return if paramValue then ll.UnescapeURL(paramValue:gsub("%+", " ")) else nil
end

local function sendPageHtml(id, pageName)
    local resolved = resolveNotecard(if pageName and pageName ~= "" then pageName else NOTECARD_INDEX)
    if resolved then
        local responseHtml = ll.ReplaceSubString(html, "@CACHE_VERSION@", tostring(cacheVersion), 0)
        responseHtml = ll.ReplaceSubString(responseHtml, "@NOTECARD@", escapeJsString(resolved), 0)
        ll.SetContentType(id, CONTENT_TYPE_XHTML)
        ll.HTTPResponse(id, 200, responseHtml)
    else
        ll.HTTPResponse(id, 404, "Page not found")
    end
end

function LLEvents.http_request(id, method, body)
    if method == URL_REQUEST_GRANTED then
        url = body
        print(`{url}/{NOTECARD_INDEX}`)
        if #notecardNames == 0 then
            print("No page notecards to show")
        else
            showPage()
        end
    elseif method == URL_REQUEST_DENIED then
        print("Unable to get URL!")
    elseif method == "GET" then
        local rawPath = ll.GetHTTPHeader(id, "x-path-info") or ""
        local lowerPath = ll.ToLower(rawPath)
        local query = ll.GetHTTPHeader(id, "x-query-string") or ""

        if not preloadReady then
            ll.HTTPResponse(id, 503, "Loading, please retry")
            return
        end

        if lowerPath == "/notecard" then
            local name = trim(getParam(query, "name"))
            if name == "" then
                ll.HTTPResponse(id, 400, "Missing name")
            elseif name == NOTECARD_STYLES then
                ll.SetContentType(id, CONTENT_TYPE_JSON)
                ll.HTTPResponse(id, 200, ll.LinksetDataRead(STYLES_KEY))
            elseif name == NOTECARD_LAYOUT then
                ll.SetContentType(id, CONTENT_TYPE_JSON)
                ll.HTTPResponse(id, 200, ll.LinksetDataRead(LAYOUT_KEY))
            else
                local resolved = resolveNotecard(name)
                if not resolved then
                    ll.HTTPResponse(id, 404, "Notecard not found")
                elseif resolved == NOTECARD_INDEX then
                    ll.SetContentType(id, CONTENT_TYPE_JSON)
                    ll.HTTPResponse(id, 200, ll.LinksetDataRead(INDEX_KEY))
                else
                    local co = coroutine.create(function()
                        local json = if ll.GetInventoryType(resolved) == INVENTORY_NOTECARD
                            then notecardToJson(resolved)
                            else "[]"
                        ll.SetContentType(id, CONTENT_TYPE_JSON)
                        ll.HTTPResponse(id, 200, json)
                    end)
                    assert(coroutine.resume(co))
                end
            end
        else
            local page = trim(ll.UnescapeURL(rawPath:sub(2)))
            sendPageHtml(id, page)
        end
    elseif method == "POST" then
        if not preloadReady then
            ll.HTTPResponse(id, 503, "Loading, please retry")
            return
        end
        local page = trim(getParam(body, "page"))
        sendPageHtml(id, page)
    else
        ll.HTTPResponse(id, 405, "Method not allowed")
    end
end

function LLEvents.on_rez(start_param)
    ll.ResetScript()
end

function LLEvents.changed(change)
    if bit32.btest(change, bit32.bor(CHANGED_REGION_START, CHANGED_OWNER)) then
        ll.ResetScript()
    end
    if bit32.btest(change, CHANGED_INVENTORY) then
        getNotecardNames()
        if #notecardNames == 0 then
            stopPreload()
            preloadReady = false
            ll.LinksetDataDelete(STYLES_KEY)
            ll.LinksetDataDelete(LAYOUT_KEY)
            ll.LinksetDataDelete(INDEX_KEY)
            ll.ClearPrimMedia(FACE_MEDIA)
        else
            preload()
        end
    end
end

html = ll.ReplaceSubString(html, "@TITLE@", escapeXml(ll.GetObjectDesc()), 0)
html = ll.ReplaceSubString(html, "@STYLES_NOTECARD@", escapeJsString(NOTECARD_STYLES), 0)
html = ll.ReplaceSubString(html, "@LAYOUT_NOTECARD@", escapeJsString(NOTECARD_LAYOUT), 0)

ll.ClearPrimMedia(FACE_MEDIA)
getNotecardNames()
ll.RequestURL()
if #notecardNames > 0 then
    preload()
end
