
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Crane Fleet Management Dashboard</title>

<style>
* { box-sizing: border-box; }

body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #f1f5f9;
    color: #1e293b;
}

header {
    background: #172554;
    color: white;
    padding: 24px 30px;
}
header h1 { margin: 0; font-size: 26px; }
header p { color: #cbd5e1; margin-bottom: 0; }

.container {
    max-width: 1600px;
    margin: auto;
    padding: 25px;
}

.summary {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(170px, 1fr));
    gap: 15px;
    margin-bottom: 25px;
}

.card {
    background: white;
    padding: 20px;
    border-radius: 10px;
    box-shadow: 0 2px 8px #00000010;
}
.card h3 {
    color: #64748b;
    font-size: 14px;
    margin: 0;
}
.card strong {
    display: block;
    font-size: 30px;
    margin-top: 10px;
}

.toolbar {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
    margin-bottom: 15px;
}

input, select, button {
    padding: 11px;
    border: 1px solid #cbd5e1;
    border-radius: 6px;
    font-size: 14px;
}

input, select { background: white; }

button {
    background: #1d4ed8;
    color: white;
    border: none;
    cursor: pointer;
}
button:hover { opacity: .88; }
button.delete { background: #dc2626; }
button.edit { background: #475569; }
button.export { background: #15803d; }

.table-wrap {
    overflow-x: auto;
    background: white;
    border-radius: 10px;
}

table {
    width: 100%;
    min-width: 1250px;
    border-collapse: collapse;
}

th, td {
    padding: 13px;
    text-align: left;
    border-bottom: 1px solid #e2e8f0;
    font-size: 13px;
}

th {
    background: #e2e8f0;
    color: #334155;
    white-space: nowrap;
}

tr:hover { background: #f8fafc; }

.status {
    padding: 5px 9px;
    border-radius: 20px;
    font-size: 11px;
    font-weight: bold;
    white-space: nowrap;
}

.operational { background: #dcfce7; color: #166534; }
.process { background: #fef3c7; color: #92400e; }
.down { background: #fee2e2; color: #991b1b; }

.actions { display: flex; gap: 5px; }

.modal {
    display: none;
    position: fixed;
    inset: 0;
    background: #0009;
    justify-content: center;
    align-items: center;
    padding: 15px;
    z-index: 10;
}

.modal-content {
    background: white;
    padding: 25px;
    border-radius: 10px;
    width: 100%;
    max-width: 520px;
    max-height: 90vh;
    overflow-y: auto;
}

.modal-content input,
.modal-content select {
    width: 100%;
    margin: 6px 0 14px;
}

.modal-content label {
    font-size: 13px;
    font-weight: bold;
}

.form-buttons {
    display: flex;
    gap: 10px;
    margin-top: 10px;
}

.form-buttons button { flex: 1; }

.footer {
    text-align: center;
    color: #64748b;
    font-size: 12px;
    padding: 25px;
}

@media(max-width:600px) {
    .container { padding: 12px; }
    header { padding: 20px; }
    header h1 { font-size: 21px; }
}
</style>
</head>

<body>

<header>
    <h1>CRANE FLEET MANAGEMENT DASHBOARD</h1>
    <p>Lifting and Cranage | Equipment, Operator and Activity Monitoring</p>
</header>

<div class="container">

    <!-- SUMMARY -->
    <div class="summary">
        <div class="card">
            <h3>Total Cranes</h3>
            <strong id="total">0</strong>
        </div>

        <div class="card">
            <h3>Operational</h3>
            <strong id="operational">0</strong>
        </div>

        <div class="card">
            <h3>Under Process</h3>
            <strong id="process">0</strong>
        </div>

        <div class="card">
            <h3>Down</h3>
            <strong id="down">0</strong>
        </div>
    </div>

    <!-- SEARCH AND CONTROLS -->
    <div class="toolbar">
        <input
            id="search"
            placeholder="Search crane, operator, rigger, location..."
            oninput="render()"
            style="flex:1;min-width:220px;"
        >

        <select id="filter" onchange="render()">
            <option value="">All Status</option>
            <option value="Operational">Operational</option>
            <option value="Process">Process</option>
            <option value="Down">Down</option>
        </select>

        <button onclick="openModal()">+ Add Crane</button>
        <button class="export" onclick="exportCSV()">Export CSV</button>
    </div>

    <!-- CRANE REGISTER -->
    <div class="table-wrap">
        <table>
            <thead>
                <tr>
                    <th>Crane ID</th>
                    <th>Model / Type</th>
                    <th>Capacity</th>
                    <th>Operator Name</th>
                    <th>Rigger Name</th>
                    <th>Current Location</th>
                    <th>Current Activity</th>
                    <th>Status</th>
                    <th>Actions</th>
                </tr>
            </thead>

            <tbody id="craneTable"></tbody>
        </table>
    </div>

</div>

<!-- ADD / EDIT FORM -->
<div class="modal" id="modal">
    <div class="modal-content">

        <h2 id="formTitle">Add Crane Information</h2>

        <form id="craneForm">

            <input type="hidden" id="editIndex">

            <label>Crane ID</label>
            <input id="craneId" placeholder="e.g. Crane-01" required>

            <label>Model / Type</label>
            <input id="model" placeholder="e.g. SANY SCC750E">

            <label>Capacity</label>
            <input id="capacity" placeholder="e.g. 75T">

            <label>Operator Name</label>
            <input id="operator" placeholder="Enter operator name">

            <label>Rigger Name</label>
            <input id="rigger" placeholder="Enter rigger name">

            <label>Current Location</label>
            <input id="location" placeholder="e.g. Matina Biao">

            <label>Current Activity</label>
            <input id="activity" placeholder="e.g. Girder Launching">

            <label>Operating Status</label>
            <select id="status">
                <option value="Operational">Operational</option>
                <option value="Process">Process</option>
                <option value="Down">Down</option>
            </select>

            <div class="form-buttons">
                <button type="submit">Save Record</button>
                <button type="button" class="delete"
                    onclick="closeModal()">Cancel</button>
            </div>

        </form>
    </div>
</div>

<div class="footer">
    Crane Fleet Monitoring System | Lifting and Cranage Department
</div>

<script>

// INITIAL SAMPLE DATA
const starterData = [
    {
        id: "Crane-01",
        model: "SANY Crawler Crane",
        capacity: "100T",
        operator: "Operator Name",
        rigger: "Rigger Name",
        location: "Matina Biao",
        activity: "Girder Launching",
        status: "Operational"
    },
    {
        id: "Crane-02",
        model: "Mobile Crane",
        capacity: "50T",
        operator: "Operator Name",
        rigger: "Rigger Name",
        location: "Bukidnon",
        activity: "Sheetpiling",
        status: "Process"
    }
];

// LOAD SAVED RECORDS
let cranes;

try {
    const saved = localStorage.getItem("craneFleetRecords");
    cranes = saved === null ? starterData : JSON.parse(saved);

    if (!Array.isArray(cranes)) cranes = starterData;
} catch (error) {
    cranes = starterData;
}

// SAVE RECORDS
function saveData() {
    localStorage.setItem(
        "craneFleetRecords",
        JSON.stringify(cranes)
    );
}

// SAFE DISPLAY
function escapeHTML(value) {
    return String(value ?? "").replace(/[&<>"']/g, char => ({
        "&": "&amp;",
        "<": "&lt;",
        ">": "&gt;",
        '"': "&quot;",
        "'": "&#39;"
    })[char]);
}

// DISPLAY DASHBOARD
function render() {

    const search = document.getElementById("search")
        .value.toLowerCase();

    const filter = document.getElementById("filter").value;

    const filtered = cranes.filter(c => {

        const searchable = [
            c.id,
            c.model,
            c.capacity,
            c.operator,
            c.rigger,
            c.location,
            c.activity,
            c.status
        ].join(" ").toLowerCase();

        return searchable.includes(search) &&
            (!filter || c.status === filter);
    });

    const table = document.getElementById("craneTable");

    if (filtered.length === 0) {
        table.innerHTML = `
            <tr>
                <td colspan="9" style="text-align:center;padding:25px;">
                    No crane records found.
                </td>
            </tr>
        `;
    } else {

        table.innerHTML = filtered.map(c => {

            const index = cranes.indexOf(c);

            return `
                <tr>
                    <td><b>${escapeHTML(c.id)}</b></td>
                    <td>${escapeHTML(c.model)}</td>
                    <td>${escapeHTML(c.capacity)}</td>
                    <td>${escapeHTML(c.operator)}</td>
                    <td>${escapeHTML(c.rigger)}</td>
                    <td>${escapeHTML(c.location)}</td>
                    <td>${escapeHTML(c.activity)}</td>

                    <td>
                        <span class="status ${c.status.toLowerCase()}">
                            ${escapeHTML(c.status)}
                        </span>
                    </td>

                    <td>
                        <div class="actions">
                            <button class="edit"
                                onclick="editCrane(${index})">
                                Edit
                            </button>

                            <button class="delete"
                                onclick="deleteCrane(${index})">
                                Delete
                            </button>
                        </div>
                    </td>
                </tr>
            `;
        }).join("");
    }

    // UPDATE SUMMARY
    document.getElementById("total").textContent =
        cranes.length;

    document.getElementById("operational").textContent =
        cranes.filter(c => c.status === "Operational").length;

    document.getElementById("process").textContent =
        cranes.filter(c => c.status === "Process").length;

    document.getElementById("down").textContent =
        cranes.filter(c => c.status === "Down").length;
}

// OPEN ADD FORM
function openModal() {

    document.getElementById("craneForm").reset();

    document.getElementById("editIndex").value = "";

    document.getElementById("formTitle").textContent =
        "Add Crane Information";

    document.getElementById("modal").style.display = "flex";
}

// CLOSE FORM
function closeModal() {
    document.getElementById("modal").style.display = "none";
}

// SAVE NEW OR UPDATED RECORD
document.getElementById("craneForm")
.addEventListener("submit", function(e) {

    e.preventDefault();

    const index = document.getElementById("editIndex").value;

    const record = {
        id: document.getElementById("craneId").value.trim(),
        model: document.getElementById("model").value.trim(),
        capacity: document.getElementById("capacity").value.trim(),
        operator: document.getElementById("operator").value.trim(),
        rigger: document.getElementById("rigger").value.trim(),
        location: document.getElementById("location").value.trim(),
        activity: document.getElementById("activity").value.trim(),
        status: document.getElementById("status").value
    };

    if (!record.id) return;

    // CHECK DUPLICATE CRANE ID
    const duplicate = cranes.some((c, i) =>
        c.id.toLowerCase() === record.id.toLowerCase() &&
        String(i) !== index
    );

    if (duplicate) {
        alert("This Crane ID already exists.");
        return;
    }

    if (index === "") {
        cranes.push(record);
    } else {
        cranes[Number(index)] = record;
    }

    saveData();
    render();
    closeModal();
});

// EDIT RECORD
function editCrane(index) {

    const c = cranes[index];

    document.getElementById("editIndex").value = index;
    document.getElementById("craneId").value = c.id;
    document.getElementById("model").value = c.model;
    document.getElementById("capacity").value = c.capacity;
    document.getElementById("operator").value = c.operator;
    document.getElementById("rigger").value = c.rigger;
    document.getElementById("location").value = c.location;
    document.getElementById("activity").value = c.activity;
    document.getElementById("status").value = c.status;

    document.getElementById("formTitle").textContent =
        "Edit Crane Information";

    document.getElementById("modal").style.display = "flex";
}

// DELETE RECORD
function deleteCrane(index) {

    if (confirm("Are you sure you want to delete this crane record?")) {

        cranes.splice(index, 1);

        saveData();
        render();
    }
}

// EXPORT TO EXCEL-COMPATIBLE CSV
function exportCSV() {

    const headers = [
        "Crane ID",
        "Model / Type",
        "Capacity",
        "Operator Name",
        "Rigger Name",
        "Current Location",
        "Current Activity",
        "Status"
    ];

    const rows = cranes.map(c => [
        c.id,
        c.model,
        c.capacity,
        c.operator,
        c.rigger,
        c.location,
        c.activity,
        c.status
    ]);

    const csv = [headers, ...rows].map(row =>
        row.map(value =>
            '"' + String(value ?? "").replace(/"/g, '""') + '"'
        ).join(",")
    ).join("\r\n");

    const blob = new Blob(
        ["\uFEFF" + csv],
        { type: "text/csv;charset=utf-8;" }
    );

    const link = document.createElement("a");

    const url = URL.createObjectURL(blob);

    link.href = url;
    link.download = "Crane_Fleet_Dashboard.csv";
    link.click();

    URL.revokeObjectURL(url);
}

// START DASHBOARD
render();

</script>

</body>
</html>
