
local html = [=[
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN" "http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" lang="en" xml:lang="en">
<head>
  <meta http-equiv="Content-Type" content="text/html; charset=UTF-8" />
  <title>@TITLE@</title>
  <link rel="icon" type="image/svg+xml" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 64 64'%3E%3Cpath fill='%231E88E5' d='M16 6H38L52 20V54Q52 58 48 58H16Q12 58 12 54V10Q12 6 16 6Z'/%3E%3Cpath fill='%2390CAF9' d='M38 6V16Q38 20 42 20H52Z'/%3E%3Crect x='20' y='26' width='24' height='4' rx='2' fill='%23FFFFFF'/%3E%3Crect x='20' y='35' width='24' height='4' rx='2' fill='%23FFFFFF'/%3E%3Crect x='20' y='44' width='16' height='4' rx='2' fill='%23FFFFFF'/%3E%3C/svg%3E" />
  <style id="notecard-styles" type="text/css"></style>
  <script src="https://cdn.jsdelivr.net/npm/markdown-it@14.1.0/dist/markdown-it.min.js"></script>
</head>
<body>

<div id="content"></div>

<script type="text/javascript">
//<![CDATA[
async function fetchCachedNotecard(cacheName, name, version) {
  const cacheKey = cacheName + ":" + location.pathname;
  try {
    const raw = sessionStorage.getItem(cacheKey);
    if (raw) {
      const parsed = JSON.parse(raw);
      if (parsed.v === version && parsed.n === name) return parsed.text;
    }
  } catch {}

  const text = await fetchNotecard(name);
  try {
    sessionStorage.setItem(cacheKey, JSON.stringify({ n: name, v: version, text }));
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
    const theme = "@THEME@";
    if (theme) {
      document.documentElement.dataset.theme = theme;
      document.documentElement.classList.add("theme-" + theme);
    } else {
      delete document.documentElement.dataset.theme;
    }

    const cssText = await fetchCachedNotecard("moap_styles", "@STYLES_NOTECARD@", @CACHE_VERSION@).catch(() => "");
    if (cssText) {
      document.getElementById("notecard-styles").textContent = cssText;
    }

    let mdText = await fetchCachedNotecard("moap_notecard", "@NOTECARD@", @CACHE_VERSION@);
    const startLine = @START_LINE@;
    const endLine = @END_LINE@;
    if (startLine > 0 || endLine > 0) {
      const lines = mdText.split("\n");
      const from = startLine > 0 ? startLine - 1 : 0;
      const to = endLine > 0 ? endLine : lines.length;
      mdText = lines.slice(from, to).join("\n");
    }

    const md = window.markdownit({
      html: true,    // Enable HTML tags in source
      linkify: true,   // Autoconvert URL-like text to links
      typographer: true  // Enable smartquotes and other typographic replacements
    });

    const defaultValidateLink = md.validateLink;
    md.validateLink = function (url) {
      if (/^notecard:/i.test(url)) return true;
      return defaultValidateLink(url);
    };

    const htmlString = md.render(mdText);

    const parser = new DOMParser();
    const doc = parser.parseFromString(htmlString, "text/html");
    const container = document.getElementById("content");
    container.replaceChildren(...doc.body.childNodes);
  } catch (err) {
    console.error("Error loading notecard:", err);
  }
}

document.getElementById("content").addEventListener("click", async (event) => {
  const link = event.target.closest("a[href]");
  if (!link) return;

  const href = link.getAttribute("href");
  if (!/^notecard:/i.test(href)) return;

  event.preventDefault();

  let rawName = href.slice("notecard:".length);
  try {
    rawName = decodeURIComponent(rawName);
  } catch {
    // Keep rawName if it contains an unescaped '%' (e.g. "100% Guide")
  }

  const targetName = rawName.trim();
  if (!targetName) return;

  const params = new URLSearchParams({ name: targetName });
  try {
    await fetch("select?" + params.toString(), { cache: "no-store" });
  } catch (err) {
    console.error("Error selecting notecard:", err);
  }
});

document.addEventListener("DOMContentLoaded", initPage);
//]]>
</script>
</body>
</html>
]=]

local scriptHtml = [=[
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN" "http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" lang="en" xml:lang="en">
<head>
  <meta http-equiv="Content-Type" content="text/html; charset=UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>@TITLE@</title>
  <link rel="icon" type="image/svg+xml" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 64 64'%3E%3Cpath fill='%231E88E5' d='M16 6H38L52 20V54Q52 58 48 58H16Q12 58 12 54V10Q12 6 16 6Z'/%3E%3Cpath fill='%2390CAF9' d='M38 6V16Q38 20 42 20H52Z'/%3E%3Crect x='20' y='26' width='24' height='4' rx='2' fill='%23FFFFFF'/%3E%3Crect x='20' y='35' width='24' height='4' rx='2' fill='%23FFFFFF'/%3E%3Crect x='20' y='44' width='16' height='4' rx='2' fill='%23FFFFFF'/%3E%3C/svg%3E" />
  <link href="https://suzanna-linn.github.io/slua/assets/theme-day.css" rel="stylesheet" id="theme-day" />
  <link href="https://suzanna-linn.github.io/slua/assets/theme-night.css" rel="stylesheet" id="theme-night" />
  <link href="https://cdnjs.cloudflare.com/ajax/libs/prism/1.29.0/plugins/line-numbers/prism-line-numbers.min.css" rel="stylesheet" />
  <link href="https://cdnjs.cloudflare.com/ajax/libs/prism/1.29.0/plugins/toolbar/prism-toolbar.min.css" rel="stylesheet" />
</head>
<body>
  <div id="theme" data-value="@SCRIPT_THEME@"></div>
  <pre id="code-pre" class="language-@LANG_ATTR@ line-numbers"><code id="code" class="language-@LANG_ATTR@"></code></pre>

  <script type="text/javascript">window.Prism = window.Prism || {}; Prism.manual = true;</script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/prism/1.29.0/prism.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/prism/1.29.0/components/prism-json.min.js"></script>
  <script src="https://suzanna-linn.github.io/slua/assets/language-slua.js"></script>
  <script src="https://suzanna-linn.github.io/slua/assets/language-lsl.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/prism/1.29.0/plugins/line-numbers/prism-line-numbers.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/prism/1.29.0/plugins/toolbar/prism-toolbar.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/prism/1.29.0/plugins/copy-to-clipboard/prism-copy-to-clipboard.min.js"></script>

  <script type="text/javascript">
  //<![CDATA[
  async function fetchCachedNotecard(cacheName, name, version) {
    const cacheKey = cacheName + ":" + location.pathname;
    try {
      const raw = sessionStorage.getItem(cacheKey);
      if (raw) {
        const parsed = JSON.parse(raw);
        if (parsed.v === version && parsed.n === name) return parsed.text;
      }
    } catch {}

    const text = await fetchNotecard(name);
    try {
      sessionStorage.setItem(cacheKey, JSON.stringify({ n: name, v: version, text }));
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
      const isLsl = "@LANG_JS@" === "lsl";
      const scriptTheme = document.getElementById("theme")?.dataset.value || "day";
      document.getElementById("theme-day").disabled = scriptTheme !== "day";
      document.getElementById("theme-night").disabled = scriptTheme !== "night";

      let codeText = await fetchCachedNotecard("moap_notecard", "@NOTECARD@", @CACHE_VERSION@);
      const startLine = @START_LINE@;
      const endLine = @END_LINE@;
      if (startLine > 0 || endLine > 0) {
        const lines = codeText.split("\n");
        const from = startLine > 0 ? startLine - 1 : 0;
        const to = endLine > 0 ? endLine : lines.length;
        codeText = lines.slice(from, to).join("\n");
      }

      const displayStart = (startLine > 0 ? startLine : 1) - (isLsl ? 1 : 0);
      const preEl = document.getElementById("code-pre");
      const codeEl = document.getElementById("code");
      preEl.setAttribute("data-start", String(displayStart));
      codeEl.textContent = codeText;

      if (window.Prism) {
        Prism.hooks.add("before-insert", (env) => {
          if (!env.highlightedCode) return;
          const doc = new DOMParser().parseFromString("<code>" + env.highlightedCode + "</code>", "text/html");
          const codeNode = doc.body.firstChild;
          if (!codeNode || !codeNode.hasChildNodes()) {
            env.highlightedCode = "";
            return;
          }
          const xml = new XMLSerializer().serializeToString(codeNode);
          env.highlightedCode = xml.slice(xml.indexOf(">") + 1, xml.lastIndexOf("<"));
        });
        Prism.highlightElement(codeEl);
      }
    } catch (err) {
      console.error("Error loading script notecard:", err);
    }
  }

  document.addEventListener("DOMContentLoaded", initPage);
  //]]>
  </script>
</body>
</html>
]=]

local FACE_MEDIA = 2
local CHANNEL_SCRIPT = 8
local NOTECARD_STYLES = "styles.css"
local PERMS = {
    ANYONE = PRIM_MEDIA_PERM_ANYONE,
    GROUP = PRIM_MEDIA_PERM_GROUP,
    OWNER = PRIM_MEDIA_PERM_OWNER,
}
local STYLES_KEY = "s"
local NOTECARD_KEY = "n"

local url = ""
local viewVersion = 0

local notecardNames = {}
local activeNotecard = nil
local activeStartLine = 0
local activeEndLine = 0
local hasIndexNotecard = false
local stylesLoaded = false

local themeNames = {}
local activeTheme = ""
local SCRIPT_THEMES = { "day", "night" }
local activeScriptTheme = "day"
local SCRIPT_LANGS = { "slua", "lsl", "html", "css", "js", "javascript", "json", "xml" }

local coRunning = nil
local activePerm = "OWNER"
local cacheVersion = 0

local function show(url)
    ll.SetPrimMediaParams(FACE_MEDIA, {
        PRIM_MEDIA_CURRENT_URL, url,
        PRIM_MEDIA_HOME_URL, url,
        PRIM_MEDIA_AUTO_ZOOM, false,
        PRIM_MEDIA_FIRST_CLICK_INTERACT, true,
        PRIM_MEDIA_PERMS_INTERACT, PERMS[activePerm],
        PRIM_MEDIA_PERMS_CONTROL, PRIM_MEDIA_PERM_NONE,
        PRIM_MEDIA_AUTO_PLAY, true,
        PRIM_MEDIA_WIDTH_PIXELS, 2048,
        PRIM_MEDIA_HEIGHT_PIXELS, 1024
    })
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
        if name ~= NOTECARD_STYLES then
            table.insert(notecardNames, name)
        end
    end
    hasIndexNotecard = table.find(notecardNames, "index") ~= nil
end

local function showNotecard()
    if url ~= "" and activeNotecard then
        viewVersion += 1
        show(`{url}/init?v={viewVersion}`)
    end
end

local function scanStylesThemes(notecardName)
    themeNames = {}
    local inComment = false

    local function stripComments(line)
        if not inComment and not line:find("/*", 1, true) then
            return line
        end
        local out, pos, len = {}, 1, #line
        while pos <= len do
            if inComment then
                local closePos = line:find("*/", pos, true)
                if closePos then
                    inComment = false
                    pos = closePos + 2
                else
                    break
                end
            else
                local openPos = line:find("/*", pos, true)
                if openPos then
                    if openPos > pos then
                        table.insert(out, line:sub(pos, openPos - 1))
                    end
                    inComment = true
                    pos = openPos + 2
                else
                    table.insert(out, line:sub(pos))
                    break
                end
            end
        end
        return table.concat(out)
    end

    return function(line)
        line = stripComments(line)
        if line == "" then return end

        for theme in line:gmatch('data%-theme%s*=%s*["\']?([%w_%-]+)["\']?') do
            if not table.find(themeNames, theme) then
                table.insert(themeNames, theme)
            end
        end

        for theme in line:gmatch('%.theme%-([%w_%-]+)') do
            if not table.find(themeNames, theme) then
                table.insert(themeNames, theme)
            end
        end
    end
end

local function notecardToJson(notecardName, onNotecardLine)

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
            if onNotecardLine and data ~= "" then
                onNotecardLine(data)
            end
            return data
        else
            return value
        end
    end })
end

local function generateIndex()
    local lines = {
        "# Index of Notecards",
        "",
        "| Notecard |",
        "| --- |",
    }
    for _, name in notecardNames do
        table.insert(lines, `| [{name:gsub("([\\|%[%]_*`<>~])", "\\%1")}](notecard:{ll.EscapeURL(name)}) |`)
    end
    return lljson.encode(lines)
end

local function stopRead()
    if coRunning then
        coroutine.close(coRunning)
        coRunning = nil
    end
end

local function readNotecard(notecardName, styles)

    local function read()

        local function reading(name)
            if name == "index" and not hasIndexNotecard then
                return generateIndex()
            elseif ll.GetInventoryType(name) == INVENTORY_NOTECARD then
                if name == NOTECARD_STYLES then
                    return notecardToJson(name, scanStylesThemes(name))
                end
                return notecardToJson(name)
            else
                return "[]"
            end
        end

        if styles then
            themeNames = {}
            ll.LinksetDataWrite(STYLES_KEY, reading(NOTECARD_STYLES))
            if activeTheme ~= "" and not table.find(themeNames, activeTheme) then
                activeTheme = ""
            end
            cacheVersion += 1
            stylesLoaded = true
        end

        ll.LinksetDataWrite(NOTECARD_KEY, reading(notecardName))
        activeNotecard = notecardName
        coRunning = nil
        showNotecard()
    end

    if styles or not stylesLoaded then
        styles = true
        stylesLoaded = false
    end

    stopRead()
    coRunning = coroutine.create(read)
    assert(coroutine.resume(coRunning))
end

local function resolveNotecard(prefix)
    local target = prefix:upper()
    local selNotecard = nil
    if target ~= "" then
        if table.find(notecardNames, prefix) then
           selNotecard = prefix
        else
            for _, name in notecardNames do
                if name:sub(1, #target):upper() == target then
                    selNotecard = name
                    break
                end
            end
            if not selNotecard and not hasIndexNotecard and ("INDEX"):sub(1, #target) == target then
                selNotecard = "index"
            end
        end
    end
    return selNotecard
end

local function selectNotecard(prefix, startLine, endLine)
    local selNotecard = resolveNotecard(prefix)
    if selNotecard then
        activeStartLine = startLine or 0
        activeEndLine = endLine or 0
        if selNotecard == activeNotecard and stylesLoaded then
            showNotecard()
        else
            readNotecard(selNotecard)
        end
    end
    return selNotecard
end

local function selectTheme(prefix)
    local target = prefix:upper()
    local selTheme = nil
    if target ~= "" then
        if table.find(themeNames, prefix) then
            selTheme = prefix
        else
            for _, name in themeNames do
                if name:sub(1, #target):upper() == target then
                    selTheme = name
                    break
                end
            end
            if not selTheme and ("DEFAULT"):sub(1, #target) == target then
                selTheme = ""
            end
        end
    end
    if selTheme then
        activeTheme = selTheme
        showNotecard()
    end
    return selTheme
end

local function selectScriptTheme(prefix)
    local target = prefix:upper()
    local selTheme = nil
    if target ~= "" then
        for _, name in SCRIPT_THEMES do
            if name:upper() == target or name:sub(1, #target):upper() == target then
                activeScriptTheme = name
                showNotecard()
                selTheme = name
                break
            end
        end
    end
    return selTheme
end

local function parseLineRange(startStr, endStr, offset)
    offset = offset or 0
    if startStr:upper() == "ALL" and endStr == "" then
        return 0, 0, nil
    end
    local startLine, endLine = 0, 0
    if startStr ~= "" then
        local n = tonumber(startStr)
        if not n or n ~= math.floor(n) then
            return nil, nil, "Invalid start line"
        end
        n += offset
        if n < 1 then
            return nil, nil, "Invalid start line"
        end
        startLine = n
    end
    if endStr ~= "" then
        local n = tonumber(endStr)
        if not n or n ~= math.floor(n) then
            return nil, nil, "Invalid end line"
        end
        n += offset
        if n < 1 then
            return nil, nil, "Invalid end line"
        end
        endLine = n
    end
    if startLine > 0 and endLine > 0 and endLine < startLine then
        return nil, nil, "End line must be >= start line"
    end
    return startLine, endLine, nil
end

local function getParam(params, paramName)
    local paramValue = ("&" .. params):match("[?&]" .. paramName .. "=([^&#]*)")
    return if paramValue then ll.UnescapeURL(paramValue:gsub("%+", " ")) else nil
end

local function getScriptLang(name)
    if not name then return nil end
    local ext = name:match("%.([^%.%s]+)$")
    if ext then
        local index = table.find(SCRIPT_LANGS, ext:lower())
        if index then
            return SCRIPT_LANGS[index]
        end
    end
    return nil
end

function LLEvents.http_request(id, method, body)
    if method == URL_REQUEST_GRANTED then
        url = body
        print(`{url}/init`)
        if #notecardNames > 0 then
            readNotecard("index", true)
        else
            print("No notecard to show")
        end
    elseif method == URL_REQUEST_DENIED then
        print("Unable to get URL!")
    elseif method == "GET" then
        local path = ll.ToLower(ll.GetHTTPHeader(id, "x-path-info"))
        local query = ll.GetHTTPHeader(id, "x-query-string") or ""

        if path == "/init" then
            if activeNotecard then
                local lang = getScriptLang(activeNotecard)
                local page = ""
                if lang then
                    page = ll.ReplaceSubString(scriptHtml, "@LANG_ATTR@", escapeXml(lang), 0)
                    page = ll.ReplaceSubString(page, "@LANG_JS@", escapeJsString(lang), 0)
                    page = ll.ReplaceSubString(page, "@SCRIPT_THEME@", escapeXml(activeScriptTheme), 0)
                else
                    page = ll.ReplaceSubString(html, "@THEME@", escapeJsString(activeTheme), 0)
                end
                page = ll.ReplaceSubString(page, "@CACHE_VERSION@", tostring(cacheVersion), 0)
                page = ll.ReplaceSubString(page, "@START_LINE@", tostring(activeStartLine), 0)
                page = ll.ReplaceSubString(page, "@END_LINE@", tostring(activeEndLine), 0)
                page = ll.ReplaceSubString(page, "@NOTECARD@", escapeJsString(activeNotecard), 0)
                ll.SetContentType(id, CONTENT_TYPE_XHTML)
                ll.HTTPResponse(id, 200, page)
            else
                ll.HTTPResponse(id, 404, "No active notecard")
            end

        elseif path == "/notecard" then
            local name = getParam(query, "name")
            if name then
                if name == NOTECARD_STYLES then
                    ll.SetContentType(id, CONTENT_TYPE_JSON)
                    ll.HTTPResponse(id, 200, ll.LinksetDataRead(STYLES_KEY))
                elseif activeNotecard and name == activeNotecard then
                    ll.SetContentType(id, CONTENT_TYPE_JSON)
                    ll.HTTPResponse(id, 200, ll.LinksetDataRead(NOTECARD_KEY))
                else
                    ll.HTTPResponse(id, 404, "Notecard not active")
                end
            else
                ll.HTTPResponse(id, 400, "Missing name")
            end

        elseif path == "/select" then
            local name = trim(getParam(query, "name"))
            if name then
                selectNotecard(name)
            end
            ll.HTTPResponse(id, 204, "")

        else
            ll.HTTPResponse(id, 404, "Not found")
        end
    end
end

function LLEvents.listen(channel, name, id, message)

    local function hasPerm()
        return activePerm == "ANYONE" or id == ll.GetOwner() or (ll.SameGroup(id) and activePerm ~= "OWNER")
    end

    if channel == CHANNEL_SCRIPT then

        if message:sub(1,7) == "http://" or message:sub(1,8) == "https://" then
            if hasPerm() then
                stopRead()
                activeNotecard = nil
                activeStartLine = 0
                activeEndLine = 0
                show(message)
            end
            return
        end

        local pieces = message:split(",")
        local command = trim(pieces[1]):upper()
        local arg1 = trim(pieces[2])
        local arg2 = trim(pieces[3])
        local arg3 = trim(pieces[4])

        if command == "NOTECARD" or command == "N" then
            if hasPerm() then
                local notecardPrefix = arg1
                local selNotecard = resolveNotecard(notecardPrefix)
                if selNotecard then
                    local offset = if getScriptLang(selNotecard) == "lsl" then 1 else 0
                    local startLine, endLine, err = parseLineRange(arg2, arg3, offset)
                    if err then
                        ll.RegionSayTo(id, 0, err)
                    else
                        selectNotecard(selNotecard, startLine, endLine)
                    end
                else
                    ll.RegionSayTo(id, 0, `Notecard starting with '{notecardPrefix}' doesn't exist`)
                end
            else
                ll.RegionSayTo(id, 0, "You can't change notecards")
            end

        elseif command == "LINES" or command == "L" then
            if hasPerm() then
                if not activeNotecard then
                    ll.RegionSayTo(id, 0, "No active notecard")
                else
                    local offset = if getScriptLang(activeNotecard) == "lsl" then 1 else 0
                    local startLine, endLine, err = parseLineRange(arg1, arg2, offset)
                    if err then
                        ll.RegionSayTo(id, 0, err)
                    else
                        activeStartLine = startLine
                        activeEndLine = endLine
                        showNotecard()
                    end
                end
            else
                ll.RegionSayTo(id, 0, "You can't change lines")
            end

        elseif command == "PERMS" or command == "P" then
            if id == ll.GetOwner() or (ll.SameGroup(id) and activePerm ~= "OWNER") then
                local perm = arg1:upper()
                if PERMS[perm] then
                    if id == ll.GetOwner() then
                        activePerm = perm
                        showNotecard()
                    else
                        if perm ~= "OWNER" then
                            activePerm = perm
                            showNotecard()
                        else
                            ll.RegionSayTo(id, 0, "You can't change the permission to OWNER")
                        end
                    end
                    ll.AllowInventoryDrop(activePerm == "ANYONE")
                else
                    ll.RegionSayTo(id, 0, `Perms for '{perm}' doesn't exist`)
                end
            else
                ll.RegionSayTo(id, 0, "You can't change permissions")
            end

        elseif command == "THEME" or command == "T" then
            if hasPerm() then
                local themePrefix = arg1
                if getScriptLang(activeNotecard) then
                    if themePrefix == "" then
                        ll.RegionSayTo(id, 0, `Script themes: {table.concat(SCRIPT_THEMES, ", ")} (active: {activeScriptTheme})`)
                    elseif not selectScriptTheme(themePrefix) then
                        ll.RegionSayTo(id, 0, `Script theme starting with '{themePrefix}' doesn't exist`)
                    end
                else
                    if themePrefix == "" then
                        local themes = if #themeNames > 0 then table.concat(themeNames, ", ") else "(none)"
                        local current = if activeTheme ~= "" then activeTheme else "(default)"
                        ll.RegionSayTo(id, 0, `Themes: {themes} (active: {current})`)
                    elseif not selectTheme(themePrefix) then
                        ll.RegionSayTo(id, 0, `Theme starting with '{themePrefix}' doesn't exist`)
                    end
                end
            else
                ll.RegionSayTo(id, 0, "You can't change themes")
            end
        end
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
            stopRead()
            activeNotecard = nil
            activeStartLine = 0
            activeEndLine = 0
            themeNames = {}
            ll.LinksetDataDelete(STYLES_KEY)
            ll.LinksetDataDelete(NOTECARD_KEY)
            ll.ClearPrimMedia(FACE_MEDIA)
        elseif activeNotecard and ll.GetInventoryType(activeNotecard) == INVENTORY_NOTECARD then
            readNotecard(activeNotecard, true)
        else
            activeStartLine = 0
            activeEndLine = 0
            readNotecard("index", true)
        end
    end
end

ll.ClearPrimMedia(FACE_MEDIA)
ll.AllowInventoryDrop(activePerm == "ANYONE")
ll.Listen(CHANNEL_SCRIPT, "", "", "")
getNotecardNames()

ll.RequestURL()
local title = escapeXml(ll.GetObjectDesc())
html = ll.ReplaceSubString(html, "@TITLE@", title, 0)
html = ll.ReplaceSubString(html, "@STYLES_NOTECARD@", escapeJsString(NOTECARD_STYLES), 0)
scriptHtml = ll.ReplaceSubString(scriptHtml, "@TITLE@", title, 0)
