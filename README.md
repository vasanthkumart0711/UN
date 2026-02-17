<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>University Portal | GitHub Edition</title>
    <!-- Tailwind CSS for Styling -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <style>
        body { font-family: 'Inter', sans-serif; background: #f8fafc; color: #1e293b; }
        .hidden { display: none; }
        .card { background: white; border-radius: 24px; box-shadow: 0 10px 25px rgba(0,0,0,0.03); }
        .fade { animation: fade .4s ease; }
        @keyframes fade { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; } }
        
        /* Navigation Sidebar Styles */
        .nav-btn { transition: all 0.2s; border-radius: 16px; padding: 1rem; width: 100%; text-align: left; font-weight: 600; margin-bottom: 0.5rem; }
        .nav-btn:hover { background: #eff6ff; color: #2563eb; }
        .nav-btn.active { background: #2563eb; color: white; box-shadow: 0 10px 15px -3px rgba(37, 99, 235, 0.2); }

        /* Timer Specific UI (Matching your image) */
        .timer-well { background-color: #f8fafc; border: 1px solid #f1f5f9; border-radius: 20px; width: 90px; height: 90px; display: flex; flex-direction: column; align-items: center; justify-content: center; position: relative; }
        .timer-num-input { background: transparent; border: none; width: 100%; text-align: center; font-size: 2.25rem; font-weight: 700; outline: none; color: #1e293b; }
        /* Hide arrows in number inputs */
        input::-webkit-outer-spin-button, input::-webkit-inner-spin-button { -webkit-appearance: none; margin: 0; }
        
        .btn-focus { background: #2d66f4; color: white; padding: 1.25rem; border-radius: 24px; font-weight: 700; font-size: 1.125rem; transition: all 0.2s; box-shadow: 0 10px 20px rgba(45, 102, 244, 0.2); }
        .btn-focus:hover { background: #1e4fd7; transform: translateY(-1px); }
        .btn-reset { background: #f1f5f9; color: #64748b; padding: 1.25rem; border-radius: 24px; font-weight: 700; font-size: 1.125rem; transition: all 0.2s; }
        .btn-reset:hover { background: #e2e8f0; }

        /* Table Styling */
        th { color: #94a3b8; text-transform: uppercase; font-size: 0.75rem; letter-spacing: 0.05em; padding-bottom: 1rem; }
        td { padding: 1rem 0; border-bottom: 1px solid #f1f5f9; }
    </style>
</head>
<body class="min-h-screen">

<!-- 1. LOGIN SECTION -->
<section id="loginSection" class="min-h-screen flex items-center justify-center p-4">
    <div class="card p-10 w-full max-w-md text-center fade">
        <h1 class="text-3xl font-extrabold text-blue-600 mb-2">UniPortal</h1>
        <p class="text-slate-500 mb-8 font-medium">Academic Management System</p>
        <form id="loginForm" class="space-y-4 text-left">
            <div>
                <label class="text-xs font-bold text-slate-400 uppercase ml-1">Username</label>
                <input id="username" type="text" class="w-full p-4 mt-1 border border-slate-100 bg-slate-50 rounded-xl focus:ring-2 ring-blue-500 outline-none transition" placeholder="student / admin" required>
            </div>
            <div>
                <label class="text-xs font-bold text-slate-400 uppercase ml-1">Password</label>
                <input id="password" type="password" class="w-full p-4 mt-1 border border-slate-100 bg-slate-50 rounded-xl focus:ring-2 ring-blue-500 outline-none transition" placeholder="1234" required>
            </div>
            <p id="loginError" class="text-red-500 text-sm hidden text-center font-medium"></p>
            <button type="submit" class="w-full bg-blue-600 text-white py-4 rounded-xl font-bold shadow-lg shadow-blue-100 hover:bg-blue-700 transition transform active:scale-95">Sign In</button>
        </form>
    </div>
</section>

<!-- 2. DASHBOARD SECTION -->
<section id="dashboard" class="hidden min-h-screen flex">
    <!-- SIDEBAR -->
    <aside class="w-72 bg-white border-r border-slate-100 p-8 flex flex-col fixed h-full">
        <div class="mb-10">
            <h2 class="text-2xl font-black text-blue-600 tracking-tight">UNIPORTAL</h2>
        </div>
        <nav class="flex-1">
            <button data-view="home" class="nav-btn active">🏠 Home</button>
            <button data-view="analyzer" class="nav-btn">📊 Analyzer</button>
            <button data-view="todo" class="nav-btn">📝 Tasks</button>
            <button data-view="products" class="nav-btn">📚 Book Store</button>
            <button data-view="timer" class="nav-btn">⏳ Timer</button>
            <button data-view="oop" class="nav-btn">🏗 OOP Role</button>
        </nav>
        <button id="logoutBtn" class="text-rose-500 font-bold p-4 hover:bg-rose-50 rounded-2xl transition text-left mt-auto">Logout</button>
    </aside>

    <!-- MAIN CONTENT -->
    <main class="flex-1 ml-72 p-12">
        
        <!-- HOME -->
        <section id="home" class="view fade">
            <h1 id="welcome" class="text-4xl font-extrabold text-slate-800 tracking-tight"></h1>
            <p class="text-slate-500 mt-2 text-lg">Welcome to your central university workspace.</p>
        </section>

        <!-- ANALYZER -->
        <section id="analyzer" class="view hidden fade card p-8">
            <h2 class="text-2xl font-bold mb-6">Student Grade Analyzer</h2>
            <form id="anForm" class="grid grid-cols-6 gap-4">
                <input id="stuName" class="col-span-2 p-4 border rounded-xl bg-slate-50 outline-none" placeholder="Student Name" required>
                <input class="mark p-4 border rounded-xl bg-slate-50 text-center outline-none" type="number" placeholder="S1" min="0" max="100" required>
                <input class="mark p-4 border rounded-xl bg-slate-50 text-center outline-none" type="number" placeholder="S2" min="0" max="100" required>
                <input class="mark p-4 border rounded-xl bg-slate-50 text-center outline-none" type="number" placeholder="S3" min="0" max="100" required>
                <input class="mark p-4 border rounded-xl bg-slate-50 text-center outline-none" type="number" placeholder="S4" min="0" max="100" required>
                <input class="mark p-4 border rounded-xl bg-slate-50 text-center outline-none" type="number" placeholder="S5" min="0" max="100" required>
                <button type="submit" class="col-span-6 bg-blue-600 text-white p-4 rounded-xl font-bold hover:bg-blue-700 transition">Analyze Marks</button>
            </form>
            <div class="mt-8 overflow-x-auto">
                <table class="w-full">
                    <thead><tr><th>Name</th><th>Total</th><th>Avg</th><th>Grade</th></tr></thead>
                    <tbody id="resultTable"></tbody>
                </table>
            </div>
        </section>

        <!-- TODO -->
        <section id="todo" class="view hidden fade card p-8">
            <h2 class="text-2xl font-bold mb-6">Task Management</h2>
            <div class="flex gap-4">
                <input id="taskInput" class="flex-1 p-4 border rounded-xl bg-slate-50 outline-none" placeholder="Type a new task...">
                <button id="addTask" class="bg-blue-600 text-white px-8 rounded-xl font-bold hover:bg-blue-700 transition">Add</button>
            </div>
            <ul id="taskList" class="mt-8 space-y-3"></ul>
        </section>

        <!-- BOOK STORE (PRODUCTS) -->
        <section id="products" class="view hidden fade">
            <h2 class="text-2xl font-bold mb-6">University Library & Books</h2>
            <input id="search" class="p-4 border rounded-2xl w-full mb-8 bg-white outline-none focus:ring-2 ring-blue-500 shadow-sm" placeholder="Search by book title or author...">
            <div id="productGrid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6"></div>
        </section>

        <!-- TIMER (EXACT IMAGE REPLICA) -->
        <section id="timer" class="view hidden fade flex justify-center py-6">
            <div class="card p-12 w-full max-w-lg text-center flex flex-col items-center">
                <h2 class="text-3xl font-bold text-slate-800 mb-1">Study Timer</h2>
                <p class="text-slate-400 font-medium mb-10">Boost your productivity</p>
                
                <div class="flex items-center gap-6 mb-12">
                    <div class="text-center">
                        <label class="text-[10px] font-black text-slate-400 uppercase tracking-widest block mb-3">Minutes</label>
                        <div class="timer-well">
                            <input type="number" id="timerMin" value="0" min="0" max="99" class="timer-num-input">
                        </div>
                    </div>
                    <div class="text-4xl font-bold text-slate-200 mt-8">:</div>
                    <div class="text-center">
                        <label class="text-[10px] font-black text-slate-400 uppercase tracking-widest block mb-3">Seconds</label>
                        <div class="timer-well">
                            <input type="number" id="timerSec" value="0" min="0" max="59" class="timer-num-input">
                        </div>
                    </div>
                </div>

                <h1 id="clock" class="text-[110px] font-bold text-blue-600 leading-none tracking-tight mb-12">00:00</h1>
                
                <div class="flex gap-4 w-full">
                    <button id="startTimer" class="btn-focus flex-1">Start Focus Session</button>
                    <button id="stopTimer" class="btn-reset px-12">Reset</button>
                </div>
            </div>
        </section>

        <!-- OOP SYSTEM -->
        <section id="oop" class="view hidden fade card p-8">
            <h2 class="text-2xl font-bold mb-6">OOP Role Implementation</h2>
            <div class="space-y-4">
                <input id="oopName" class="p-4 border rounded-xl w-full bg-slate-50 outline-none" placeholder="Name">
                <select id="oopRole" class="p-4 border rounded-xl w-full bg-slate-50 outline-none">
                    <option value="student">Student</option>
                    <option value="admin">Admin</option>
                </select>
                <button id="createObj" class="bg-blue-600 text-white p-4 rounded-xl w-full font-bold shadow-lg hover:bg-blue-700 transition">Create Class Instance</button>
                <pre id="oopOut" class="mt-6 bg-slate-900 text-emerald-400 p-6 rounded-2xl text-sm font-mono overflow-x-auto"></pre>
            </div>
        </section>
    </main>
</section>

<script>
/** 1. AUTHENTICATION **/
const users = [
    {id:1, username:'student', password:'1234', role:'student'},
    {id:2, username:'admin', password:'1234', role:'admin'}
];

const loginForm = document.getElementById('loginForm');
const loginError = document.getElementById('loginError');

loginForm.addEventListener('submit', e => {
    e.preventDefault();
    const u = document.getElementById('username').value.trim();
    const p = document.getElementById('password').value.trim();
    const user = users.find(x => x.username === u && x.password === p);

    if(user) {
        localStorage.setItem('session', JSON.stringify(user));
        initDashboard(user);
    } else {
        loginError.textContent = 'Invalid username or password';
        loginError.classList.remove('hidden');
    }
});

function initDashboard(user) {
    document.getElementById('loginSection').classList.add('hidden');
    document.getElementById('dashboard').classList.remove('hidden');
    document.getElementById('welcome').textContent = `Hello, ${user.username}`;
}

// Auto-login if session exists
if(localStorage.session) initDashboard(JSON.parse(localStorage.session));

document.getElementById('logoutBtn').onclick = () => {
    localStorage.clear();
    location.reload();
};

/** 2. NAVIGATION **/
document.querySelectorAll('[data-view]').forEach(btn => {
    btn.onclick = () => {
        document.querySelectorAll('.view').forEach(v => v.classList.add('hidden'));
        document.getElementById(btn.dataset.view).classList.remove('hidden');
        document.querySelectorAll('[data-view]').forEach(b => b.classList.remove('active'));
        btn.classList.add('active');
    };
});

/** 3. STUDENT ANALYZER **/
const students = [];
const anForm = document.getElementById('anForm');
const resultTable = document.getElementById('resultTable');

anForm.onsubmit = e => {
    e.preventDefault();
    const name = document.getElementById('stuName').value;
    const marks = [...document.querySelectorAll('.mark')].map(m => +m.value);
    const total = marks.reduce((a, b) => a + b, 0);
    const avg = total / 5;
    
    // Correct JS logic for fail check
    let grade = marks.some(m => m < 40) ? 'Fail' : 
                avg >= 90 ? 'O' : 
                avg >= 80 ? 'A+' : 
                avg >= 70 ? 'A' : 'B';

    students.push({name, total, avg: avg.toFixed(1), grade});
    renderTable();
    anForm.reset();
};

function renderTable() {
    resultTable.innerHTML = students.sort((a,b) => b.total - a.total).map(s => `
        <tr>
            <td class="font-semibold">${s.name}</td>
            <td>${s.total}</td>
            <td>${s.avg}</td>
            <td class="font-bold ${s.grade === 'Fail' ? 'text-red-500' : 'text-blue-600'}">${s.grade}</td>
        </tr>`).join('');
}

/** 4. TODO LIST **/
let tasks = JSON.parse(localStorage.getItem('portal_tasks') || '[]');
const taskList = document.getElementById('taskList');

function saveTasks() {
    localStorage.setItem('portal_tasks', JSON.stringify(tasks));
    taskList.innerHTML = tasks.map(t => `
        <li class="bg-white border border-slate-100 p-5 rounded-2xl flex justify-between items-center fade shadow-sm">
            <span class="font-medium text-slate-700">${t.title}</span>
            <button onclick="delTask(${t.id})" class="text-rose-500 font-bold hover:bg-rose-50 px-3 py-1 rounded-lg">Delete</button>
        </li>`).join('');
}

document.getElementById('addTask').onclick = () => {
    const input = document.getElementById('taskInput');
    if(!input.value) return;
    tasks.push({id: Date.now(), title: input.value});
    input.value = '';
    saveTasks();
};

window.delTask = (id) => {
    tasks = tasks.filter(t => t.id !== id);
    saveTasks();
};
saveTasks();

/** 5. BOOK STORE (REAL NAMES) **/
const bookDB = [
    { name: "The Pragmatic Programmer", price: 45 },
    { name: "Clean Code", price: 38 },
    { name: "Structure and Interpretation of Computer Programs", price: 55 },
    { name: "Design Patterns (GoF)", price: 50 },
    { name: "Eloquent JavaScript", price: 30 },
    { name: "Introduction to Algorithms (CLRS)", price: 85 },
    { name: "You Don't Know JS", price: 25 },
    { name: "Cracking the Coding Interview", price: 40 },
    { name: "Operating System Concepts", price: 70 },
    { name: "Database System Concepts", price: 65 },
    { name: "Artificial Intelligence: A Modern Approach", price: 90 },
    { name: "The Mythical Man-Month", price: 35 }
];

function renderBooks(list) {
    const grid = document.getElementById('productGrid');
    grid.innerHTML = list.map(b => `
        <div class="card p-6 text-center hover:shadow-xl transition-all cursor-pointer border border-transparent hover:border-blue-100 group">
            <div class="w-16 h-20 bg-blue-50 text-blue-400 rounded-lg mx-auto mb-4 flex items-center justify-center text-xl font-bold border border-blue-100 group-hover:bg-blue-600 group-hover:text-white transition">📖</div>
            <h3 class="font-bold text-slate-800 text-xs h-10 overflow-hidden mb-2">${b.name}</h3>
            <p class="text-blue-600 font-black">$${b.price}</p>
        </div>`).join('');
}

document.getElementById('search').oninput = (e) => {
    const filtered = bookDB.filter(b => b.name.toLowerCase().includes(e.target.value.toLowerCase()));
    renderBooks(filtered);
};
renderBooks(bookDB);

/** 6. TIMER LOGIC (IMAGE MATCH) **/
let timerSeconds = 0;
let timerInt = null;
let timerRunning = false;

const clockDisplay = document.getElementById('clock');
const startBtn = document.getElementById('startTimer');
const tMin = document.getElementById('timerMin');
const tSec = document.getElementById('timerSec');

function updateTimerUI() {
    const m = Math.floor(timerSeconds / 60);
    const s = timerSeconds % 60;
    clockDisplay.textContent = `${String(m).padStart(2, '0')}:${String(s).padStart(2, '0')}`;
}

// Sync inputs to clock instantly
[tMin, tSec].forEach(input => {
    input.oninput = () => {
        if (timerRunning) return;
        timerSeconds = (parseInt(tMin.value) || 0) * 60 + (parseInt(tSec.value) || 0);
        updateTimerUI();
    };
});

startBtn.onclick = () => {
    if (!timerRunning) {
        // Start Logic
        if (timerSeconds <= 0) {
            timerSeconds = (parseInt(tMin.value) || 0) * 60 + (parseInt(tSec.value) || 0);
        }
        if (timerSeconds <= 0) return;

        timerRunning = true;
        startBtn.textContent = "Pause Session";
        startBtn.style.backgroundColor = "#f59e0b"; // Amber color for pause

        timerInt = setInterval(() => {
            timerSeconds--;
            updateTimerUI();
            if (timerSeconds <= 0) {
                clearInterval(timerInt);
                timerRunning = false;
                alert("Study Session Complete!");
                resetTimer();
            }
        }, 1000);
    } else {
        // Pause Logic
        clearInterval(timerInt);
        timerRunning = false;
        startBtn.textContent = "Resume Session";
        startBtn.style.backgroundColor = "#2d66f4";
    }
};

function resetTimer() {
    clearInterval(timerInt);
    timerRunning = false;
    timerSeconds = 0;
    tMin.value = 0;
    tSec.value = 0;
    startBtn.textContent = "Start Focus Session";
    startBtn.style.backgroundColor = "#2d66f4";
    updateTimerUI();
}

document.getElementById('stopTimer').onclick = resetTimer;

/** 7. OOP ROLE SYSTEM **/
class User { constructor(n) { this.name = n; } getRole() { return 'Standard User'; } }
class Student extends User { getRole() { return 'University Student'; } }
class Admin extends User { getRole() { return 'System Administrator'; } }

document.getElementById('createObj').onclick = () => {
    const name = document.getElementById('oopName').value;
    const role = document.getElementById('oopRole').value;
    if(!name) return;

    const obj = role === 'admin' ? new Admin(name) : new Student(name);
    
    document.getElementById('oopOut').textContent = JSON.stringify({
        className: obj.constructor.name,
        instanceName: obj.name,
        roleTitle: obj.getRole(),
        timestamp: new Date().toISOString()
    }, null, 4);
};
</script>

</body>
</html>
