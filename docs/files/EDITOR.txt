
local html = [=[
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN" "http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
  <meta http-equiv="Content-Type" content="text/html; charset=UTF-8" />
  <title>Linkset data editor</title>
  <style type="text/css">
    body {
      font-family: Arial, sans-serif;
      background-color: #f4f4f4;
      margin: 0;
      padding: 20px;
      text-align: center;
    }

    h1 {
      color: #333;
      font-size: 24px;
      margin-bottom: 20px;
    }

    #stats {
      color: #555;
      font-size: 14px;
      margin-bottom: 15px;
    }

    #insert-btn-container {
      margin-bottom: 20px;
    }

    table {
      width: 90%;
      margin: 0 auto;
      border-collapse: collapse;
      background-color: #fff;
      box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
    }

    th, td {
      padding: 12px 15px;
      text-align: left;
      border-bottom: 1px solid #ddd;
      overflow-wrap: anywhere;
    }

    th {
      background-color: #4CAF50;
      color: white;
      text-transform: uppercase;
      letter-spacing: 0.1em;
    }

    tr:hover {
      background-color: #f1f1f1;
    }

    .action-btn {
      padding: 5px 10px;
      border: none;
      border-radius: 3px;
      cursor: pointer;
      margin-right: 5px;
      color: white;
    }

    .action-btn:disabled {
      opacity: 0.6;
      cursor: not-allowed;
    }

    #insert-btn, #sort-btn, #reload-btn, #copy-btn {
      padding: 10px 15px;
    }

    #insert-btn { background-color: #007BFF; }
    #sort-btn   { background-color: #ffc107; color: #212529; }
    #reload-btn { background-color: #17a2b8; }
    #copy-btn   { background-color: #6f42c1; }
    .edit-btn   { background-color: #28a745; }
    .save-btn   { background-color: #008CBA; }
    .delete-btn { background-color: #dc3545; }
    .cancel-btn { background-color: #6c757d; }

    th.actions-header,
    td:last-child {
      width: 1%;
      white-space: nowrap;
    }

    .alert {
      position: fixed;
      top: 80px;
      right: 40px;
      background: #333;
      color: #fff;
      padding: 10px 15px;
      border-radius: 6px;
      opacity: 0.9;
      max-width: 400px;
      overflow-wrap: anywhere;
      z-index: 1000;
    }

    #data tbody td:nth-child(1),
    #data tbody td:nth-child(2) {
      white-space: pre-wrap;
    }

    .cell-editor {
      width: 100%;
      box-sizing: border-box;
      font: inherit;
      padding: 6px;
      border: 1px solid #007BFF;
      background-color: #eef6ff;
      border-radius: 3px;
      resize: vertical;
      min-height: 2.2em;
      display: block;
    }
  </style>
</head>
<body>
  <h1>@OBJECT@</h1>

  <div id="stats">Total keys: - | Available space: -</div>

  <div id="insert-btn-container">
    <button id="insert-btn" class="action-btn">Insert New Row</button>
    <button id="sort-btn" class="action-btn">Sort by Key</button>
    <button id="reload-btn" class="action-btn">Reload</button>
    <button id="copy-btn" class="action-btn">Copy for Spreadsheet</button>
  </div>

  <table id="data">
    <thead>
      <tr>
        <th>Key</th>
        <th>Value</th>
        <th class="actions-header">Actions</th>
      </tr>
    </thead>
    <tbody>
    </tbody>
  </table>

  <div id="alert" class="alert" style="display:none;"></div>

<script type="text/javascript">
//<![CDATA[
const tbody = document.getElementById("data").querySelector("tbody");
const insertBtn = document.getElementById("insert-btn");
const sortBtn = document.getElementById("sort-btn");
const reloadBtn = document.getElementById("reload-btn");
const alertBox = document.getElementById("alert");
const statsBox = document.getElementById("stats");
const copyBtn = document.getElementById("copy-btn");

let alertTimer = null;
let loadToken = 0;

const MAX_POST_BYTES = 2048;
const textEncoder = new TextEncoder();

function exceedsPostLimit(payload, action = "save") {
  const bytes = textEncoder.encode(JSON.stringify(payload)).length;
  if (bytes > MAX_POST_BYTES) {
    showAlert(`Cannot ${action}: payload is ${bytes} bytes (max ${MAX_POST_BYTES} bytes).`);
    return true;
  }
  return false;
}

function blockIfEditing() {
  if (tbody.querySelector(".cell-editor")) {
    showAlert("Please finish or cancel the current edit first.");
    return true;
  }
  return false;
}

function makeBtn(text, cls, onClick) {
  const btn = document.createElement("button");
  btn.textContent = text;
  btn.className = "action-btn " + cls;
  btn.onclick = onClick;
  return btn;
}

function createEditor(initialValue = "") {
  const textarea = document.createElement("textarea");
  textarea.className = "cell-editor";
  textarea.value = initialValue;
  textarea.rows = Math.min(8, Math.max(1, initialValue.split("\n").length));
  return textarea;
}

function updateStats(totalKeys, free) {
  statsBox.textContent = `Total keys: ${totalKeys} | Available space: ${free.toLocaleString()} bytes`;
}

async function postJson(url, payload) {
  const response = await fetch(url, {
    method: "POST",
    headers: { "Content-Type": "application/json; charset=UTF-8" },
    body: JSON.stringify(payload),
  });
  if (!response.ok) throw new Error("HTTP error " + response.status);
  return response.json(); // CHANGED: parse JSON response with totalKeys and free
}

function formatSpreadsheetCell(value, delimiter = "\t") {
  if (
    value.includes(delimiter) ||
    value.includes('"') ||
    value.includes("\n") ||
    value.includes("\r")
  ) {
    return '"' + value.replace(/"/g, '""') + '"';
  }
  return value;
}

async function copyToClipboard(text) {
  if (navigator.clipboard && window.isSecureContext) {
    await navigator.clipboard.writeText(text);
    return;
  }

  const ta = document.createElement("textarea");
  ta.value = text;
  ta.style.position = "fixed";
  ta.style.opacity = "0";
  document.body.appendChild(ta);
  ta.focus();
  ta.select();
  const ok = document.execCommand("copy");
  ta.remove();
  if (!ok) throw new Error("Fallback copy command failed");
}

async function copyTableForSpreadsheet() {
  if (blockIfEditing()) return;

  const rows = Array.from(tbody.rows);
  if (rows.length === 0) {
    showAlert("No data to copy.");
    return;
  }

  // Use "\t" (TSV) for direct pasting into spreadsheets; change to "," or ";" for CSV
  const delimiter = "\t";
  const lines = [
    ["Key", "Value"].map(cell => formatSpreadsheetCell(cell, delimiter)).join(delimiter),
    ...rows.map(row =>
      [row.cells[0].textContent, row.cells[1].textContent]
        .map(cell => formatSpreadsheetCell(cell, delimiter))
        .join(delimiter)
    ),
  ];

  try {
    await copyToClipboard(lines.join("\r\n"));
    showAlert(`Copied ${rows.length} row(s) to clipboard.`);
  } catch (err) {
    console.error("Failed to copy:", err);
    showAlert("Failed to copy data to clipboard.");
  }
}

async function loadData() {
  const token = ++loadToken;
  tbody.replaceChildren();
  insertBtn.disabled = true;
  sortBtn.disabled = true;
  copyBtn.disabled = true;

  try {
    let nextRow = 1;
    while (token === loadToken) {
      const params = new URLSearchParams({ numKey: nextRow, _t: Date.now() });
      const response = await fetch("data?" + params, { cache: "no-store" });
      if (!response.ok) throw new Error("HTTP error " + response.status);
      if (token !== loadToken) return;

      const { totalKeys, free, linkset: rows } = await response.json();
      if (token !== loadToken) return;
      updateStats(totalKeys, free);

      for (const rowData of rows) {
        if (rowData[0] === "") return;
        createRow(rowData);
      }

      nextRow += rows.length;
      if (rows.length === 0 || nextRow > totalKeys) break;
    }
  } catch (err) {
    if (token === loadToken) {
      console.error("Error loading data:", err);
      showAlert("Failed to load data.");
    }
  } finally {
    if (token === loadToken) {
      insertBtn.disabled = false;
      sortBtn.disabled = false;
      copyBtn.disabled = false;
    }
  }
}

function createRow(rowData, isNew = false) {
  const row = tbody.insertRow(isNew ? 0 : -1);
  const keyCell = row.insertCell();
  const valueCell = row.insertCell();
  const actionsCell = row.insertCell();

  if (isNew) {
    const keyInput = createEditor("");
    const valueInput = createEditor("");
    keyCell.appendChild(keyInput);
    valueCell.appendChild(valueInput);
    keyInput.focus();

    const saveBtn = makeBtn("Save", "save-btn", () =>
      saveNewRow(row, keyInput, valueInput, [keyInput, valueInput, saveBtn, cancelBtn])
    );
    const cancelBtn = makeBtn("Cancel", "cancel-btn", () => row.remove());
    actionsCell.replaceChildren(saveBtn, cancelBtn);
  } else {
    keyCell.textContent = rowData[0];
    valueCell.textContent = rowData[1];
    addDefaultActions(row);
  }
}

function addDefaultActions(row) {
  row.cells[2].replaceChildren(
    makeBtn("Edit", "edit-btn", () => enableEditing(row)),
    makeBtn("Delete", "delete-btn", () => deleteRow(row))
  );
}

function insertNewRow() {
  if (!blockIfEditing()) createRow(null, true);
}

async function saveRow(row, endpoint, key, value, controls) {
  controls.forEach(el => (el.disabled = true));

  try {
    const data = await postJson(endpoint, { key, value });
    row.cells[0].textContent = key;
    row.cells[1].textContent = value;
    addDefaultActions(row);
    updateStats(data.totalKeys, data.free);
    console.log(`Successfully ${endpoint}d:`, data);
  } catch (error) {
    controls.forEach(el => (el.disabled = false));
    console.error(`Error (${endpoint}):`, error);
    showAlert(`Failed to ${endpoint} row.`);
  }
}

function saveNewRow(row, keyInput, valueInput, controls) {
  const key = keyInput.value;
  if (!key) {
    showAlert("Key cannot be empty.");
    keyInput.focus();
    return;
  }

  const value = valueInput.value;
  if (!value) {
    showAlert("Value cannot be empty.");
    valueInput.focus();
    return;
  }

  const duplicate = Array.from(tbody.rows).some(
    r => r !== row && r.cells[0].textContent === key
  );
  if (duplicate) {
    showAlert(`The key "${key}" already exists. Please use a unique key.`);
    keyInput.focus();
    return;
  }

  if (exceedsPostLimit({ key, value }, "insert")) {
    valueInput.focus();
    return;
  }

  saveRow(row, "insert", key, value, controls);
}

function enableEditing(row) {
  if (blockIfEditing()) return;

  const [keyCell, valueCell, actionsCell] = row.cells;
  const originalValue = valueCell.textContent;

  if (exceedsPostLimit({ key: keyCell.textContent, value: originalValue }, "edit")) return;

  const valueInput = createEditor(originalValue);

  valueCell.replaceChildren(valueInput);
  valueInput.focus();
  valueInput.select();

  const saveBtn = makeBtn("Save", "save-btn", () => {
    const value = valueInput.value;
    if (!value) {
      showAlert("Value cannot be empty. Use Delete to remove this key.");
      valueInput.focus();
      return;
    }

    if (exceedsPostLimit({ key: keyCell.textContent, value }, "save")) {
      valueInput.focus();
      return;
    }

    saveRow(row, "update", keyCell.textContent, value, [valueInput, saveBtn, cancelBtn]);
  });
  const cancelBtn = makeBtn("Cancel", "cancel-btn", () => {
    valueCell.textContent = originalValue;
    addDefaultActions(row);
  });
  actionsCell.replaceChildren(saveBtn, cancelBtn);
}

function deleteRow(row) {
  const key = row.cells[0].textContent;

  if (exceedsPostLimit({ key }, "delete")) return;

  showAlert(`Delete row with key "${key}"?`);

  const confirmBtn = makeBtn("Confirm", "delete-btn", async () => {
    confirmBtn.disabled = true;
    cancelBtn.disabled = true;

    try {
      const data = await postJson("delete", { key });
      row.remove();
      updateStats(data.totalKeys, data.free);
      console.log("Successfully deleted:", data);
    } catch (error) {
      addDefaultActions(row);
      console.error("Error deleting:", error);
      showAlert("Failed to delete row.");
    }
  });
  const cancelBtn = makeBtn("Cancel", "cancel-btn", () => addDefaultActions(row));

  row.cells[2].replaceChildren(confirmBtn, cancelBtn);
}

function sortTable() {
  if (blockIfEditing()) return;

  const rows = Array.from(tbody.rows);
  rows.sort((a, b) => {
    const keyA = a.cells[0].textContent.toLowerCase();
    const keyB = b.cells[0].textContent.toLowerCase();
    return keyA < keyB ? -1 : keyA > keyB ? 1 : 0;
  });
  tbody.append(...rows);
}

function showAlert(msg) {
  alertBox.textContent = msg;
  alertBox.style.display = "block";
  clearTimeout(alertTimer);
  alertTimer = setTimeout(() => {
    alertBox.style.display = "none";
  }, 3000);
}

insertBtn.onclick = insertNewRow;
sortBtn.onclick = sortTable;
reloadBtn.onclick = loadData;
copyBtn.onclick = copyTableForSpreadsheet;

document.addEventListener("DOMContentLoaded", loadData);
//]]>
</script>
</body>
</html>
]=]

local KEY_BATCH = 25

local url = ""

local function escapeXml(str)
    str = ll.ReplaceSubString(str, "&", "&amp;", 0)
    str = ll.ReplaceSubString(str, "<", "&lt;", 0)
    str = ll.ReplaceSubString(str, ">", "&gt;", 0)
    str = ll.ReplaceSubString(str, '"', "&quot;", 0)
    return str
end

local function getLinksetDataBatch(startPos, maxSize)
    local totalKeys = ll.LinksetDataCountKeys()
    if totalKeys == 0 then
        return lljson.encode({ totalKeys = totalKeys, free = ll.LinksetDataAvailable(), linkset = {} })
    end

    local tabData = { totalKeys = totalKeys, free = ll.LinksetDataAvailable(), linkset = { [totalKeys - startPos + 1] = 0 } }

    local tabKeys = {}
    local currentBytes = 1
    local full = false

    local function getLinksetData(key, value, parent)
        if type(key) == "number" and parent == tabData.linkset then
            if not full then
                if key % KEY_BATCH == 1 then
                    tabKeys = ll.LinksetDataListKeys(startPos + key - 1, KEY_BATCH)
                end
        
                local lKey = tabKeys[((key - 1) % KEY_BATCH) + 1]
                local lVal = ll.LinksetDataRead(lKey)
                currentBytes += #lKey + #lVal + 8
                
                if currentBytes > maxSize then
                    full = true
                    if key > 1 then
                        return lljson.remove
                    end
                end
                
                return { lKey, lVal }
            else
                return lljson.remove
            end
        else
            return value
        end
    end
        
    local tabJson = lljson.encode(tabData, { allow_sparse = true, replacer = getLinksetData })
    return tabJson
end

function LLEvents.http_request(id, method, body)
    if method == URL_REQUEST_GRANTED then
        url = body
        print(url .. "/edit")
    elseif method == URL_REQUEST_DENIED then
        print("Unable to get URL!")
    elseif method == "GET" then
        local path = ll.ToLower(ll.GetHTTPHeader(id, "x-path-info"))
        local query = ll.ToLower(ll.GetHTTPHeader(id, "x-query-string"))
        if path == "/edit" then
            local object = escapeXml(ll.GetObjectDesc())
            if object == "" then object = "Linkset Data Editor" end
            local page = ll.ReplaceSubString(html, "@OBJECT@", object, 0)
            ll.SetContentType(id, CONTENT_TYPE_XHTML)
            ll.HTTPResponse(id, 200, page)
        elseif path == "/data" then
            local startPos = tonumber(query:match("numkey=(%d+)")) or 1
            ll.SetContentType(id, CONTENT_TYPE_JSON)
            ll.HTTPResponse(id, 200, getLinksetDataBatch(startPos, ll.GetFreeMemory() - 5000))
        else
            ll.HTTPResponse(id, 404, "Not Found")
        end
    elseif method == "POST" then
        local path = ll.ToLower(ll.GetHTTPHeader(id, "x-path-info"))
        local data = lljson.decode(body)
        local lKey = data.key
        local lValue = data.value
        if path == "/insert" then
            ll.LinksetDataWrite(lKey, lValue)
        elseif path == "/update" then
            ll.LinksetDataWrite(lKey, lValue)
        elseif path == "/delete" then
            ll.LinksetDataDelete(lKey)
        end
        ll.SetContentType(id, CONTENT_TYPE_JSON)
        ll.HTTPResponse(id, 200, lljson.encode({
            totalKeys = ll.LinksetDataCountKeys(),
            free = ll.LinksetDataAvailable(),
        }))
    else
        ll.HTTPResponse(id, 405, "Method Not Allowed")
    end
end

function LLEvents.on_rez(start_param)
    ll.ResetScript()
end

function LLEvents.changed(change)
    if bit32.btest(change, bit32.bor(CHANGED_REGION_START, CHANGED_REGION, CHANGED_TELEPORT, CHANGED_OWNER)) then
        ll.ResetScript()
    end
end

ll.RequestURL()
