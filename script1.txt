const COLUMNS = [
  { id: 'todo', name: 'To Do' },
  { id: 'progress', name: 'In Progress' },
  { id: 'done', name: 'Done' }
];
const $ = (id) => document.getElementById(id);

// ---------- Storage ----------
function load(key, fallback) {
  try { return JSON.parse(localStorage.getItem(key)) ?? fallback; }
  catch { return fallback; }
}
function store(key, value) {
  try { localStorage.setItem(key, JSON.stringify(value)); } catch {}
}

// Local date as YYYY-MM-DD
function dateString(offsetDays = 0) {
  const d = new Date();
  d.setDate(d.getDate() + offsetDays);
  const pad = (n) => String(n).padStart(2, '0');
  return `${d.getFullYear()}-${pad(d.getMonth() + 1)}-${pad(d.getDate())}`;
}

const sampleTasks = [
  { id: 't1', title: 'Plan the project', desc: 'List the features for version 1', priority: 'high', due: dateString(2), column: 'todo' },
  { id: 't2', title: 'Design the layout', desc: '', priority: 'medium', due: dateString(-1), column: 'progress' },
  { id: 't3', title: 'Set up the folder', desc: 'HTML, CSS and JS files', priority: 'low', due: '', column: 'done' }
];

let tasks = load('kanban-tasks', sampleTasks);
let editingId = null;
let deleted = null;
let toastTimer;

const save = () => store('kanban-tasks', tasks);

// Create an element with a class and text (textContent keeps user input safe)
function el(tag, className, text) {
  const node = document.createElement(tag);
  if (className) node.className = className;
  if (text !== undefined) node.textContent = text;
  return node;
}

function button(text, className, label, onClick) {
  const b = el('button', className, text);
  b.type = 'button';
  b.setAttribute('aria-label', label);
  b.addEventListener('click', onClick);
  return b;
}

// ---------- Rendering ----------
function render() {
  const query = $('search').value.trim().toLowerCase();
  const priority = $('filter').value;
  const filtering = query || priority !== 'all';
  $('board').replaceChildren();

  COLUMNS.forEach((col, index) => {
    const all = tasks.filter((t) => t.column === col.id);
    const shown = all.filter((t) =>
      (priority === 'all' || t.priority === priority) &&
      `${t.title} ${t.desc}`.toLowerCase().includes(query));

    const section = el('section', 'column');
    section.dataset.column = col.id;
    const heading = el('h2', '', col.name);
    heading.append(el('span', 'count', filtering ? `${shown.length}/${all.length}` : all.length));
    const list = el('div', 'list');
    shown.forEach((task) => list.append(createCard(task, index)));
    if (!shown.length) list.append(el('div', 'empty', filtering ? 'No matching tasks' : 'No tasks here'));
    section.append(heading, list);
    $('board').append(section);
  });

  const done = tasks.filter((t) => t.column === 'done').length;
  const percent = tasks.length ? Math.round((done / tasks.length) * 100) : 0;
  $('bar').style.width = `${percent}%`;
  $('progressText').textContent = `${done}/${tasks.length} done (${percent}%)`;
}

function createCard(task, columnIndex) {
  const overdue = task.due && task.column !== 'done' && task.due < dateString();
  const card = el('article', overdue ? 'card overdue' : 'card');
  card.dataset.id = task.id;

  const top = el('div', 'top');
  const label = task.priority[0].toUpperCase() + task.priority.slice(1);
  top.append(el('span', `badge ${task.priority}`, label), el('span', 'handle', '⠿'));
  card.append(top, el('h3', '', task.title));
  if (task.desc) card.append(el('p', '', task.desc));
  if (task.due) {
    const nice = new Date(`${task.due}T00:00`).toLocaleDateString('en-IN', { day: 'numeric', month: 'short', year: 'numeric' });
    card.append(el('div', 'date', `${overdue ? 'Overdue' : 'Due'}: ${nice}`));
  }

  const actions = el('div', 'actions');
  const left = button('←', 'left', 'Move left', () => shift(task.id, -1));
  const right = button('→', 'right', 'Move right', () => shift(task.id, 1));
  left.disabled = columnIndex === 0;
  right.disabled = columnIndex === COLUMNS.length - 1;
  actions.append(left, right,
    button('Edit', 'edit', 'Edit task', () => openForm(task)),
    button('Delete', 'delete', 'Delete task', () => removeTask(task.id)));
  card.append(actions);

  card.addEventListener('pointerdown', (e) => startDrag(e, card));
  return card;
}

// ---------- Add, edit, delete ----------
COLUMNS.forEach((c) => $('column').add(new Option(c.name, c.id)));

function openForm(task) {
  editingId = task ? task.id : null;
  $('form').reset();
  $('formTitle').textContent = task ? 'Edit task' : 'Add task';
  if (task) ['title', 'desc', 'priority', 'due', 'column'].forEach((k) => ($(k).value = task[k]));
  $('dialog').showModal();
}

$('form').addEventListener('submit', (e) => {
  e.preventDefault();
  const data = {
    title: $('title').value.trim(), desc: $('desc').value.trim(),
    priority: $('priority').value, due: $('due').value, column: $('column').value
  };
  if (!data.title) { $('title').value = ''; $('form').reportValidity(); return; }
  if (editingId) Object.assign(tasks.find((t) => t.id === editingId), data);
  else tasks.push({ id: `t${Date.now()}`, ...data });
  $('dialog').close();
  save(); render();
});

function removeTask(id) {
  const index = tasks.findIndex((t) => t.id === id);
  deleted = { task: tasks[index], index };
  tasks.splice(index, 1);
  save(); render();
  $('toast').hidden = false;
  clearTimeout(toastTimer);
  toastTimer = setTimeout(() => ($('toast').hidden = true), 5000);
}

$('undoBtn').addEventListener('click', () => {
  if (!deleted) return;
  tasks.splice(deleted.index, 0, deleted.task);
  deleted = null;
  $('toast').hidden = true;
  save(); render();
});

// ---------- Moving ----------
function moveTask(id, column, beforeId) {
  const [task] = tasks.splice(tasks.findIndex((t) => t.id === id), 1);
  task.column = column;
  const at = tasks.findIndex((t) => t.id === beforeId);
  tasks.splice(at === -1 ? tasks.length : at, 0, task);
  save(); render();
}

function shift(id, step) {
  const task = tasks.find((t) => t.id === id);
  const next = COLUMNS[COLUMNS.findIndex((c) => c.id === task.column) + step];
  if (next) moveTask(id, next.id);
}

// ---------- Drag and drop (Pointer Events: works with mouse and touch) ----------
function startDrag(event, card) {
  if (event.button !== 0 || event.target.closest('button')) return;
  // On touch screens drag only by the handle, so the page can still scroll
  if (event.pointerType === 'touch' && !event.target.closest('.handle')) return;
  event.preventDefault();

  const rect = card.getBoundingClientRect();
  const dx = event.clientX - rect.left;
  const dy = event.clientY - rect.top;
  let ghost = null;
  let target = null;

  function onMove(e) {
    if (e.pointerId !== event.pointerId) return;
    if (!ghost) {
      if (Math.hypot(e.clientX - event.clientX, e.clientY - event.clientY) < 5) return;
      ghost = card.cloneNode(true);
      ghost.classList.add('ghost');
      ghost.style.width = `${rect.width}px`;
      document.body.append(ghost);
      card.classList.add('dragging');
    }
    ghost.style.left = `${e.clientX - dx}px`;
    ghost.style.top = `${e.clientY - dy}px`;

    // Scroll the page when dragging near the top or bottom edge
    if (e.clientY < 60) scrollBy(0, -12);
    if (e.clientY > innerHeight - 60) scrollBy(0, 12);

    const column = document.elementFromPoint(e.clientX, e.clientY)?.closest('.column');
    document.querySelectorAll('.column').forEach((c) => c.classList.toggle('over', c === column));
    target = null;
    if (column) {
      const before = [...column.querySelectorAll('.card')].filter((c) => c !== card).find((c) => {
        const r = c.getBoundingClientRect();
        return e.clientY < r.top + r.height / 2;
      });
      target = { column: column.dataset.column, beforeId: before?.dataset.id };
    }
  }

  function onEnd(e) {
    if (e.pointerId !== event.pointerId) return;
    removeEventListener('pointermove', onMove);
    removeEventListener('pointerup', onEnd);
    removeEventListener('pointercancel', onEnd);
    if (!ghost) return;
    ghost.remove();
    if (e.type === 'pointerup' && target) moveTask(card.dataset.id, target.column, target.beforeId);
    else render();
  }

  addEventListener('pointermove', onMove);
  addEventListener('pointerup', onEnd);
  addEventListener('pointercancel', onEnd);
}

// ---------- Theme and controls ----------
function setTheme(theme) {
  document.documentElement.dataset.theme = theme;
  $('themeBtn').textContent = theme === 'dark' ? 'Light mode' : 'Dark mode';
}
setTheme(load('kanban-theme', matchMedia('(prefers-color-scheme: dark)').matches ? 'dark' : 'light'));

$('themeBtn').addEventListener('click', () => {
  const next = document.documentElement.dataset.theme === 'dark' ? 'light' : 'dark';
  setTheme(next);
  store('kanban-theme', next);
});
$('addBtn').addEventListener('click', () => openForm());
$('cancelBtn').addEventListener('click', () => $('dialog').close());
$('search').addEventListener('input', render);
$('filter').addEventListener('change', render);

render();
