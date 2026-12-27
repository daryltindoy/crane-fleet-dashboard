
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Crane Fleet Dashboard</title>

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
    padding: 22px 30px;
}
header h1 { margin: 0; }
header p { margin-bottom: 0; color: #cbd5e1; }

.container { padding: 25px; max-width: 1500px; margin: auto; }

.summary {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
    gap: 15px;
    margin-bottom: 25px;
}
.card {
    background: white;
    padding: 20px;
    border-radius: 10px;
    box-shadow: 0 2px 8px #00000010;
}
.card h3 { margin: 0; color: #64748b; font-size: 14px; }
.card strong { display: block; font-size: 30px; margin-top: 10px; }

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
button:hover { opacity: .9; }
button.delete { background: #dc2626; }
button.edit { background: #475569; }

.table-wrap {
    overflow-x: auto;
    background: white;
    border-radius: 10px;
}
table { width: 100%; border-collapse: collapse; min-width: 850px; }
th, td {
    padding: 14px;
    text-align: left;
    border-bottom: 1px solid #e2e8f0;
}
th { background: #e2e8f0; color: #334155; }
tr:hover { background: #f8fafc; }

.status {
    padding: 5px 9px;
    border-radius: 20px;
    font-size: 12px;
    font-weight: bold;
}
.operational { background: #dcfce7; color: #166534; }
.down { background: #fee2e2; color: #991b1b; }
.process { background: #fef3c7; color: #92400e; }

.modal {
    display: none;
    position: fixed;
    inset: 0;
    background: #0008;
    justify-content: center;
    align-items: center;
    padding: 15px;
}
.modal-content {
    background: white;
    padding: 25px;
    border-radius: 10px;
    width: 100%;
    max-width: 500px;
    max-height: 90vh;
    overflow-y: auto;
}
.modal-content input, .modal-content select {
    width: 100%;
    margin: 6px 0 14px;
}
.modal-content label { font-size: 13px; font-weight: bold; }
.actions { display: flex; gap: 6px; }

@media(max-width:600px) {
    .container { padding: 15px; }
    header { padding: 20px; }
}
</style>
</head>

<body>

<header>
    <h1>CRANE FLEET DASHBOARD</h1>
    <p>Lifting and Cranage | Equipment Monitoring System</p>
</header>

<div class="container">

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
            <h3>Under Repair / Process</h3>
            <strong id="process">0</strong>
        </div>
        <div class="card">
            <h3>Down</h3>
            <strong id="down">0</strong>
        </div>
    </div>

    <div class="toolbar">
        <input id="search" placeholder="Search crane, operator, location..."
               oninput="render()">
        <select id="filter" onchange="render()">
            <option value="">All Status</option>
            <option>Operational</option>
            <option>Process</option>
            <option>Down</option>
        </select>
        <button onclick="openModal()">+ Add Crane</button>
        <button onclick="exportCSV()">Export CSV</button>
    </div>

    <div class="table-wrap">
        <table>
            <thead>
                <tr>
                    <th>Crane ID</th>
                    <th>Model / Type</th>
                    <th>Capacity</th>
                    <th>Operator Name</th>
                    <th>Current Location</th>
                    <th>Status</th>
                    <th>Action</th>
                </tr>
            </thead>
            <tbody id="craneTable"></tbody>
        </table>
    </div>

</div>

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

            <label>Current Location</label>
            <input id="location" placeholder="Enter project / site location">

            <label>Operating Status</label>
            <select id="status">
                <option>Operational</option>
                <option>Process</option>
                <option>Down</option>
            </select>

            <button type="submit">Save Record</button>
            <button type="button" class="delete"
                    onclick="closeModal()">Cancel</button>
        </form>
    </div>
</div>

<script>
const starterData = [
    {
        id: "Crane-01",
        model: "SANY Crawler Crane",
        capacity: "100T",
        operator: "Operator Name",
        location: "Matina Biao",
        status: "Operational"
    },
    {
        id: "Crane-02",
        model: "Mobile Crane",
        capacity: "50T",
        operator: "Operator Name",
        location: "Davao Project",
        status: "Process"
    }
];

let cranes = JSON.parse(localStorage.getItem("cranes")) || starterData;

function saveData() {
    localStorage.setItem("cranes", JSON.stringify(cranes));
}

function render() {
    const search = document.getElementById("search").value.toLowerCase();
    const filter = document.getElementById("filter").value;

    const filtered = cranes.filter(c => {
        const text = [c.id, c.model, c.operator, c.location, c.capacity]
            .join(" ").toLowerCase();

        return text.includes(search) && (!filter || c.status === filter);
    });

    document.getElementById("craneTable").innerHTML =
        filtered.map(c => {
            const index = cranes.indexOf(c);
            return `
            <tr>
                <td><b>${escapeHTML(c.id)}</b></td>
                <td>${escapeHTML(c.model)}</td>
                <td>${escapeHTML(c.capacity)}</td>
                <td>${escapeHTML(c.operator)}</td>
                <td>${escapeHTML(c.location)}</td>
                <td><span class="status ${c.status.toLowerCase()}">
                    ${escapeHTML(c.status)}
                </span></td>
                <td>
                    <div class="actions">
                        <button class="edit" onclick="editCrane(${index})">Edit</button>
                        <button class="delete" onclick="deleteCrane(${index})">Delete</button>
                    </div>
                </td>
            </tr>`;
        }).join("");

    document.getElementById("total").textContent = cranes.length;
    document.getElementById("operational").textContent =
        cranes.filter(c => c.status === "Operational").length;
    document.getElementById("process").textContent =
        cranes.filter(c => c.status === "Process").length;
    document.getElementById("down").textContent =
        cranes.filter(c => c.status === "Down").length;
}

function escapeHTML(value) {
    return String(value ?? "").replace(/[&<>"']/g, char => ({
        "&": "&amp;", "<": "&lt;", ">": "&gt;",
        '"': "&quot;", "'": "&#39;"
    })[char]);
}

function openModal() {
    document.getElementById("craneForm").reset();
    document.getElementById("editIndex").value = "";
    document.getElementById("formTitle").textContent = "Add Crane Information";
    document.getElementById("modal").style.display = "flex";
}

function closeModal() {
    document.getElementById("modal").style.display = "none";
}

document.getElementById("craneForm").addEventListener("submit", function(e) {
    e.preventDefault();

    const index = document.getElementById("editIndex").value;

    const record = {
        id: document.getElementById("craneId").value.trim(),
        model: document.getElementById("model").value.trim(),
        capacity: document.getElementById("capacity").value.trim(),
        operator: document.getElementById("operator").value.trim(),
        location: document.getElementById("location").value.trim(),
        status: document.getElementById("status").value
    };

    if (!record.id) return;

    if (index === "") {
        cranes.push(record);
    } else {
        cranes[Number(index)] = record;
    }

    saveData();
    render();
    closeModal();
});

function editCrane(index) {
    const c = cranes[index];
    document.getElementById("editIndex").value = index;
    document.getElementById("craneId").value = c.id;
    document.getElementById("model").value = c.model;
    document.getElementById("capacity").value = c.capacity;
    document.getElementById("operator").value = c.operator;
    document.getElementById("location").value = c.location;
    document.getElementById("status").value = c.status;
    document.getElementById("formTitle").textContent = "Edit Crane Information";
    document.getElementById("modal").style.display = "flex";
}

function deleteCrane(index) {
    if (confirm("Delete this crane record?")) {
        cranes.splice(index, 1);
        saveData();
        render();
    }
}

function exportCSV() {
    const headers = ["Crane ID", "Model", "Capacity", "Operator",
                     "Current Location", "Status"];

    const rows = cranes.map(c =>
        [c.id, c.model, c.capacity, c.operator, c.location, c.status]
    );

    const csv = [headers, ...rows].map(row =>
        row.map(value => `"${String(value ?? "").replace(/"/g, '""')}"`).join(",")
    ).join("\n");

    const blob = new Blob(["\uFEFF" + csv], {type: "text/csv;charset=utf-8;"});
    const link = document.createElement("a");
    link.href = URL.createObjectURL(blob);
    link.download = "Crane_Fleet_Register.csv";
    link.click();
    URL.revokeObjectURL(link.href);
}

render();
</script>

</body>
</html>
