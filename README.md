<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Mind Map - Cleaning & Customize</title>
  <style>
    :root {
      --bg: #f4f6f9;
      --grid: #e2e8f0;
      --node-bg: #ffffff;
      --node-text: #1e293b;
      --node-border: #cbd5e1;
      --toolbar-bg: rgba(255, 255, 255, 0.95);
      --line: #94a3b8;
      --accent: #2563eb;
      --danger: #ef4444;
      --success: #10b981;
      --shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
    }

    body.dark {
      --bg: #0f172a;
      --grid: #1e293b;
      --node-bg: #1e293b;
      --node-text: #f8fafc;
      --node-border: #334155;
      --toolbar-bg: rgba(30, 41, 59, 0.95);
      --line: #475569;
      --shadow: 0 4px 14px rgba(0, 0, 0, 0.4);
    }

    * {
      box-sizing: border-box;
      user-select: none;
      -webkit-tap-highlight-color: transparent;
    }

    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background-color: var(--bg);
      color: var(--node-text);
      touch-action: none;
    }

    /* Top Toolbar */
    .toolbar {
      position: fixed;
      top: 12px;
      left: 50%;
      transform: translateX(-50%);
      z-index: 100;
      display: flex;
      gap: 6px;
      padding: 6px 10px;
      background: var(--toolbar-bg);
      border: 1px solid var(--node-border);
      border-radius: 14px;
      box-shadow: var(--shadow);
      backdrop-filter: blur(8px);
      max-width: 95vw;
      overflow-x: auto;
    }

    .toolbar button {
      border: none;
      background: transparent;
      color: var(--node-text);
      padding: 7px 10px;
      border-radius: 8px;
      font-size: 13px;
      font-weight: 600;
      cursor: pointer;
      white-space: nowrap;
      transition: background 0.15s;
    }

    .toolbar button:hover, .toolbar button:active {
      background: var(--grid);
    }

    /* Canvas */
    #viewport {
      width: 100%;
      height: 100%;
      position: relative;
      cursor: grab;
      background-image: radial-gradient(var(--grid) 1.5px, transparent 1.5px);
      background-size: 24px 24px;
    }

    #viewport:active {
      cursor: grabbing;
    }

    #world {
      position: absolute;
      top: 0;
      left: 0;
      transform-origin: 0 0;
    }

    #connections {
      position: absolute;
      top: 0;
      left: 0;
      overflow: visible;
      pointer-events: none;
    }

    path.connector {
      fill: none;
      stroke: var(--line);
      stroke-width: 2.5px;
      transition: stroke 0.2s;
    }

    /* Nodes */
    .node {
      position: absolute;
      min-width: 120px;
      max-width: 220px;
      padding: 10px 14px;
      background: var(--node-bg);
      border: 2px solid var(--node-border);
      border-radius: 12px;
      box-shadow: var(--shadow);
      cursor: pointer;
      transform: translate(-50%, -50%);
      text-align: center;
      font-size: 14px;
      font-weight: 600;
      word-wrap: break-word;
      transition: box-shadow 0.15s, border-color 0.15s;
    }

    .node.selected {
      border-color: var(--accent) !important;
      box-shadow: 0 0 0 4px rgba(37, 99, 235, 0.25);
      z-index: 10;
    }

    .node.done .node-text {
      text-decoration: line-through;
      opacity: 0.6;
    }

    .node.root {
      font-size: 16px;
      font-weight: 700;
      padding: 14px 20px;
      border-radius: 16px;
    }

    /* Bottom Action Bar (Mobile-Friendly) */
    .action-bar {
      position: fixed;
      bottom: 18px;
      left: 50%;
      transform: translateX(-50%) translateY(120px);
      z-index: 100;
      display: flex;
      gap: 8px;
      padding: 8px 12px;
      background: var(--toolbar-bg);
      border: 1px solid var(--node-border);
      border-radius: 16px;
      box-shadow: var(--shadow);
      backdrop-filter: blur(8px);
      transition: transform 0.2s ease;
      max-width: 95vw;
      overflow-x: auto;
    }

    .action-bar.visible {
      transform: translateX(-50%) translateY(0);
    }

    .action-bar button {
      border: none;
      padding: 8px 12px;
      border-radius: 10px;
      font-size: 13px;
      font-weight: 600;
      cursor: pointer;
      white-space: nowrap;
      color: #fff;
    }

    .btn-add { background: var(--accent); }
    .btn-edit { background: #64748b; }
    .btn-done { background: var(--success); }
    .btn-color { background: #8b5cf6; }
    .btn-del { background: var(--danger); }

    /* Modal */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(0, 0, 0, 0.5);
      display: none;
      align-items: center;
      justify-content: center;
      z-index: 200;
      padding: 16px;
    }

    .modal-backdrop.open {
      display: flex;
    }

    .modal {
      background: var(--node-bg);
      color: var(--node-text);
      padding: 20px;
      border-radius: 16px;
      width: 100%;
      max-width: 340px;
      box-shadow: var(--shadow);
    }

    .modal h3 {
      margin: 0 0 12px;
      font-size: 16px;
    }

    .modal input {
      width: 100%;
      padding: 10px 12px;
      border: 1px solid var(--node-border);
      border-radius: 10px;
      background: var(--bg);
      color: var(--node-text);
      font-size: 15px;
      outline: none;
      margin-bottom: 14px;
    }

    .modal-actions {
      display: flex;
      justify-content: flex-end;
      gap: 8px;
    }

    .modal-actions button {
      border: none;
      padding: 8px 14px;
      border-radius: 8px;
      font-weight: 600;
      cursor: pointer;
    }

    .btn-cancel {
      background: var(--grid);
      color: var(--node-text);
    }

    .btn-save {
      background: var(--accent);
      color: #fff;
    }
  </style>
</head>
<body>

  <!-- Top Toolbar -->
  <div class="toolbar">
    <button onclick="autoLayout()">✨ Auto-Layout</button>
    <button onclick="zoomBy(0.15)">➕</button>
    <button onclick="zoomBy(-0.15)">➖</button>
    <button onclick="centerView()">🎯 Center</button>
    <button onclick="toggleDark()">🌓 Theme</button>
    <button onclick="exportData()">💾 Export</button>
    <button onclick="resetData()">🔄 Reset</button>
  </div>

  <!-- Interactive Canvas -->
  <div id="viewport">
    <div id="world">
      <svg id="connections"></svg>
      <div id="nodes"></div>
    </div>
  </div>

  <!-- Bottom Action Bar for Selected Node -->
  <div id="actionBar" class="action-bar">
    <button class="btn-add" onclick="openAddModal()">+ Branch</button>
    <button class="btn-edit" onclick="openEditModal()">✏️ Edit</button>
    <button class="btn-done" onclick="toggleDone()">✓ Done</button>
    <button class="btn-color" onclick="cycleColor()">🎨 Color</button>
    <button class="btn-del" id="btnDelete" onclick="deleteSelected()">🗑️ Delete</button>
  </div>

  <!-- Add / Edit Modal -->
  <div id="modalBackdrop" class="modal-backdrop">
    <div class="modal">
      <h3 id="modalTitle">Edit Node</h3>
      <input type="text" id="nodeInput" placeholder="Enter text..." />
      <div class="modal-actions">
        <button class="btn-cancel" onclick="closeModal()">Cancel</button>
        <button class="btn-save" onclick="saveModal()">Save</button>
      </div>
    </div>
  </div>

  <script>
    const STORAGE_KEY = "cleaning_customize_mindmap_v2";
    const COLORS = ["#cbd5e1", "#3b82f6", "#10b981", "#f59e0b", "#ef4444", "#8b5cf6", "#ec4899"];

    const DEFAULT_NODES = [
      { id: "root", parentId: null, text: "My Routine", x: 0, y: 0, color: "#3b82f6", done: false },
      { id: "c1", parentId: "root", text: "Cleaning", x: -200, y: -80, color: "#10b981", done: false },
      { id: "c1a", parentId: "c1", text: "Desk & Workspace", x: -400, y: -140, color: "#10b981", done: false },
      { id: "c1b", parentId: "c1", text: "Room & Floor", x: -400, y: -20, color: "#10b981", done: false },
      { id: "c2", parentId: "root", text: "Customize", x: 200, y: 80, color: "#f59e0b", done: false },
      { id: "c2a", parentId: "c2", text: "Setup & Tools", x: 400, y: 20, color: "#f59e0b", done: false },
      { id: "c2b", parentId: "c2", text: "Personal Tweaks", x: 400, y: 140, color: "#f59e0b", done: false }
    ];

    let nodes = [];
    let selectedId = null;
    let modalMode = "edit"; // "add" or "edit"

    // Camera state
    let panX = window.innerWidth / 2;
    let panY = window.innerHeight / 2;
    let scale = 1;

    // Drag state
    let isPanning = false;
    let draggingNodeId = null;
    let dragStartX = 0;
    let dragStartY = 0;
    let initialNodeX = 0;
    let initialNodeY = 0;
    let hasMoved = false;

    const viewport = document.getElementById("viewport");
    const world = document.getElementById("world");
    const nodesContainer = document.getElementById("nodes");
    const svg = document.getElementById("connections");
    const actionBar = document.getElementById("actionBar");
    const btnDelete = document.getElementById("btnDelete");
    const modalBackdrop = document.getElementById("modalBackdrop");
    const modalTitle = document.getElementById("modalTitle");
    const nodeInput = document.getElementById("nodeInput");

    function init() {
      const saved = localStorage.getItem(STORAGE_KEY);
      if (saved) {
        try {
          nodes = JSON.parse(saved);
        } catch {
          nodes = structuredClone(DEFAULT_NODES);
        }
      } else {
        nodes = structuredClone(DEFAULT_NODES);
      }

      if (localStorage.getItem("mindmap_dark") === "1") {
        document.body.classList.add("dark");
      }

      updateTransform();
      render();
    }

    function save() {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(nodes));
    }

    function updateTransform() {
      world.style.transform = `translate(${panX}px, ${panY}px) scale(${scale})`;
    }

    function render() {
      nodesContainer.innerHTML = "";
      svg.innerHTML = "";

      // Draw curved connectors
      nodes.forEach(node => {
        if (!node.parentId) return;
        const parent = nodes.find(n => n.id === node.parentId);
        if (!parent) return;

        const path = document.createElementNS("http://www.w3.org/2000/svg", "path");
        const midX = (parent.x + node.x) / 2;
        const d = `M ${parent.x} ${parent.y} C ${midX} ${parent.y}, ${midX} ${node.y}, ${node.x} ${node.y}`;
        path.setAttribute("d", d);
        path.setAttribute("class", "connector");
        if (node.color && node.color !== "#cbd5e1") {
          path.style.stroke = node.color;
        }
        svg.appendChild(path);
      });

      // Draw nodes
      nodes.forEach(node => {
        const el = document.createElement("div");
        el.className = "node";
        if (!node.parentId) el.classList.add("root");
        if (node.id === selectedId) el.classList.add("selected");
        if (node.done) el.classList.add("done");

        el.style.left = `${node.x}px`;
        el.style.top = `${node.y}px`;
        el.style.borderColor = node.color || "#cbd5e1";
        el.dataset.id = node.id;

        const span = document.createElement("span");
        span.className = "node-text";
        span.textContent = node.text;
        el.appendChild(span);

        el.addEventListener("pointerdown", e => onNodePointerDown(e, node.id));
        nodesContainer.appendChild(el);
      });

      // Show/hide bottom bar
      if (selectedId) {
        actionBar.classList.add("visible");
        const sel = nodes.find(n => n.id === selectedId);
        btnDelete.style.display = sel && sel.parentId ? "inline-block" : "none";
      } else {
        actionBar.classList.remove("visible");
      }
    }

    // Pointer Events (Works on both Touch & Mouse)
    viewport.addEventListener("pointerdown", e => {
      if (e.target.closest(".node")) return;
      isPanning = true;
      hasMoved = false;
      dragStartX = e.clientX - panX;
      dragStartY = e.clientY - panY;
      viewport.setPointerCapture(e.pointerId);
    });

    function onNodePointerDown(e, id) {
      e.stopPropagation();
      draggingNodeId = id;
      hasMoved = false;
      const node = nodes.find(n => n.id === id);
      dragStartX = e.clientX;
      dragStartY = e.clientY;
      initialNodeX = node.x;
      initialNodeY = node.y;
      e.currentTarget.setPointerCapture(e.pointerId);
    }

    window.addEventListener("pointermove", e => {
      if (isPanning) {
        hasMoved = true;
        panX = e.clientX - dragStartX;
        panY = e.clientY - dragStartY;
        updateTransform();
      } else if (draggingNodeId) {
        const dx = (e.clientX - dragStartX) / scale;
        const dy = (e.clientY - dragStartY) / scale;
        if (Math.abs(dx) > 3 || Math.abs(dy) > 3) hasMoved = true;

        const node = nodes.find(n => n.id === draggingNodeId);
        if (node) {
          node.x = initialNodeX + dx;
          node.y = initialNodeY + dy;
          render();
        }
      }
    });

    window.addEventListener("pointerup", () => {
      if (isPanning && !hasMoved) {
        selectedId = null;
        render();
      }
      if (draggingNodeId) {
        if (!hasMoved) {
          selectedId = draggingNodeId;
          render();
        } else {
          save();
        }
      }
      isPanning = false;
      draggingNodeId = null;
    });

    // Mouse Wheel Zoom
    viewport.addEventListener("wheel", e => {
      e.preventDefault();
      const delta = e.deltaY < 0 ? 0.1 : -0.1;
      zoomBy(delta);
    }, { passive: false });

    function zoomBy(delta) {
      scale = Math.min(2.2, Math.max(0.35, scale + delta));
      updateTransform();
    }

    function centerView() {
      const root = nodes.find(n => !n.parentId) || { x: 0, y: 0 };
      scale = 1;
      panX = window.innerWidth / 2 - root.x;
      panY = window.innerHeight / 2 - root.y;
      updateTransform();
    }

    // Node Actions
    function openAddModal() {
      if (!selectedId) return;
      modalMode = "add";
      modalTitle.textContent = "Add New Branch";
      nodeInput.value = "";
      modalBackdrop.classList.add("open");
      setTimeout(() => nodeInput.focus(), 50);
    }

    function openEditModal() {
      if (!selectedId) return;
      const node = nodes.find(n => n.id === selectedId);
      modalMode = "edit";
      modalTitle.textContent = "Edit Node";
      nodeInput.value = node.text;
      modalBackdrop.classList.add("open");
      setTimeout(() => nodeInput.focus(), 50);
    }

    function closeModal() {
      modalBackdrop.classList.remove("open");
    }

    function saveModal() {
      const text = nodeInput.value.trim();
      if (!text) return;

      if (modalMode === "add") {
        const parent = nodes.find(n => n.id === selectedId);
        const angle = Math.random() * Math.PI * 2;
        const newNode = {
          id: "n_" + Date.now(),
          parentId: parent.id,
          text,
          x: parent.x + Math.cos(angle) * 180,
          y: parent.y + Math.sin(angle) * 110,
          color: parent.color || "#3b82f6",
          done: false
        };
        nodes.push(newNode);
        selectedId = newNode.id;
      } else if (modalMode === "edit") {
        const node = nodes.find(n => n.id === selectedId);
        if (node) node.text = text;
      }

      save();
      render();
      closeModal();
    }

    nodeInput.addEventListener("keydown", e => {
      if (e.key === "Enter") saveModal();
      if (e.key === "Escape") closeModal();
    });

    function toggleDone() {
      const node = nodes.find(n => n.id === selectedId);
      if (!node) return;
      node.done = !node.done;
      save();
      render();
    }

    function cycleColor() {
      const node = nodes.find(n => n.id === selectedId);
      if (!node) return;
      const idx = COLORS.indexOf(node.color);
      node.color = COLORS[(idx + 1) % COLORS.length];
      save();
      render();
    }

    function deleteSelected() {
      if (!selectedId) return;
      const node = nodes.find(n => n.id === selectedId);
      if (!node || !node.parentId) return;

      // Collect node and all descendants
      const toDelete = new Set([selectedId]);
      let added = true;
      while (added) {
        added = false;
        nodes.forEach(n => {
          if (n.parentId && toDelete.has(n.parentId) && !toDelete.has(n.id)) {
            toDelete.add(n.id);
            added = true;
          }
        });
      }

      nodes = nodes.filter(n => !toDelete.has(n.id));
      selectedId = null;
      save();
      render();
    }

    // Simple Radial / Tree Auto-Layout
    function autoLayout() {
      const root = nodes.find(n => !n.parentId);
      if (!root) return;
      root.x = 0;
      root.y = 0;

      const childrenMap = {};
      nodes.forEach(n => {
        if (n.parentId) {
          if (!childrenMap[n.parentId]) childrenMap[n.parentId] = [];
          childrenMap[n.parentId].push(n);
        }
      });

      const topBranches = childrenMap[root.id] || [];
      topBranches.forEach((branch, i) => {
        const side = i % 2 === 0 ? -1 : 1;
        const row = Math.floor(i / 2);
        branch.x = side * 210;
        branch.y = (row - (Math.ceil(topBranches.length / 2) - 1) / 2) * 140;
        layoutSubtree(branch, side, childrenMap, 1);
      });

      save();
      centerView();
      render();
    }

    function layoutSubtree(parent, side, childrenMap, depth) {
      const kids = childrenMap[parent.id] || [];
      kids.forEach((kid, idx) => {
        kid.x = parent.x + side * 200;
        kid.y = parent.y + (idx - (kids.length - 1) / 2) * 85;
        layoutSubtree(kid, side, childrenMap, depth + 1);
      });
    }

    function toggleDark() {
      document.body.classList.toggle("dark");
      localStorage.setItem("mindmap_dark", document.body.classList.contains("dark") ? "1" : "0");
    }

    function exportData() {
      const blob = new Blob([JSON.stringify(nodes, null, 2)], { type: "application/json" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = "mindmap-backup.json";
      a.click();
      URL.revokeObjectURL(url);
    }

    function resetData() {
      if (!confirm("Reset mind map to default?")) return;
      nodes = structuredClone(DEFAULT_NODES);
      selectedId = null;
      save();
      centerView();
      render();
    }

    init();
  </script>
</body>
</html>
