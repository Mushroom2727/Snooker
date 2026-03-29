<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Snooker Pro - Firebase Online</title>
    <script src="https://www.gstatic.com/firebasejs/10.8.0/firebase-app-compat.js"></script>
    <script src="https://www.gstatic.com/firebasejs/10.8.0/firebase-auth-compat.js"></script>
    <script src="https://www.gstatic.com/firebasejs/10.8.0/firebase-database-compat.js"></script>
    
    <style>
        :root { --bg: #121212; --panel: #1e1e1e; --green: #076324; --accent: #2ecc71; --gold: #ffd700; --wood: #3d2a1d; --red: #e74c3c; --blue: #2980b9; }
        * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; user-select: none; margin: 0; padding: 0; }
        body { background: var(--bg); color: white; font-family: sans-serif; overflow: hidden; height: 100dvh; display: flex; flex-direction: column; }
        
        .screen { position: absolute; inset: 0; display: none; flex-direction: column; align-items: center; padding: 20px; z-index: 10; background: var(--bg); }
        .active { display: flex; }

        .auth-box { background: var(--panel); padding: 25px; border-radius: 20px; width: 100%; max-width: 350px; border: 1px solid #333; margin-top: 40px; text-align: center; }
        input, select { width: 100%; padding: 15px; margin: 10px 0; border-radius: 10px; border: 1px solid #444; background: #111; color: white; font-size: 16px; }
        .btn { background: var(--accent); color: black; border: none; padding: 15px; border-radius: 10px; font-weight: bold; width: 100%; cursor: pointer; font-size: 16px; transition: 0.2s; }
        .btn:active { transform: scale(0.98); opacity: 0.9; }
        .btn-alt { background: #444; color: white; margin-top: 10px; }

        #game-screen { flex: 1; display: none; flex-direction: column; }
        #turn-banner { background: #1b3d2b; color: var(--accent); padding: 10px; text-align: center; font-weight: bold; margin: 5px auto; width: 95%; border-radius: 8px; border: 1px solid #2a5a3a; font-size: 14px; }
        
        #scoreboard { display: grid; grid-template-columns: 1fr 1fr; width: 95%; gap: 10px; margin: 0 auto; }
        .score-box { background: var(--panel); border-radius: 12px; padding: 12px; text-align: center; border: 2px solid transparent; transition: 0.3s; }
        .active-p { border-color: var(--accent); box-shadow: 0 0 15px rgba(46,204,113,0.15); }
        .type-tag { font-size: 10px; color: var(--gold); font-weight: bold; margin-bottom: 4px; letter-spacing: 1px; }
        .score-val { font-size: 22px; font-weight: bold; color: var(--accent); transition: 0.2s; display: inline-block; }

        .potted-bar { display: flex; flex-wrap: wrap; gap: 4px; justify-content: center; min-height: 22px; margin-top: 8px; background: rgba(0,0,0,0.4); padding: 6px; border-radius: 8px; border: 1px solid #333; }
        .mini-ball { width: 14px; height: 14px; border-radius: 50%; border: 1px solid rgba(255,255,255,0.2); box-shadow: inset -2px -2px 4px rgba(0,0,0,0.3); }
        .mini-striped { border: 3px solid white; box-sizing: content-box; width: 8px; height: 8px; }

        #table-container { flex: 1; position: relative; width: 100%; display: flex; justify-content: center; align-items: center; padding: 10px; }
        canvas { background: var(--green); border: 8px solid var(--wood); border-radius: 15px; touch-action: none; box-shadow: inset 0 0 40px rgba(0,0,0,0.5); }
        
        #power-ui { position: absolute; right: 10px; top: 50%; transform: translateY(-50%); width: 10px; height: 160px; background: #222; border-radius: 5px; overflow: hidden; border: 1px solid #444; }
        #power-fill { width: 100%; height: 0%; position: absolute; bottom: 0; background: linear-gradient(to top, #2ecc71, #f1c40f, #e74c3c); }

        #modal-overlay { position: fixed; inset: 0; background: rgba(0,0,0,0.9); display: none; justify-content: center; align-items: center; z-index: 100; padding: 20px; }
        .modal-content { background: var(--panel); padding: 35px; border-radius: 25px; text-align: center; width: 100%; max-width: 320px; border: 1px solid var(--accent); }

        .online-modal { position: fixed; inset: 0; background: rgba(0, 0, 0, 0.85); backdrop-filter: blur(10px); display: none; justify-content: center; align-items: center; z-index: 200; }
        .online-container { background: var(--panel); width: 90%; max-width: 450px; height: 80dvh; border-radius: 20px; border: 1px solid var(--accent); display: flex; flex-direction: column; padding: 20px; }
        .room-search-bar { background: #111; border: 1px solid #444; border-radius: 10px; padding: 12px; color: white; width: 100%; margin-bottom: 15px; }
        .room-list { flex: 1; overflow-y: auto; background: #151515; border-radius: 12px; padding: 10px; border: 1px solid #333; }
        .room-item { background: #222; border-radius: 8px; padding: 12px; margin-bottom: 10px; display: flex; justify-content: space-between; align-items: center; border: 1px solid #333; }
        .room-item:hover { border-color: #555; }
        .room-info h4 { color: var(--gold); font-size: 14px; }
        .room-info p { color: #888; font-size: 12px; }
        .btn-join { background: var(--accent); color: black; border: none; padding: 8px 15px; border-radius: 6px; font-weight: bold; cursor: pointer; font-size: 12px; }
        .create-room-modal { position: fixed; inset: 0; background: rgba(0, 0, 0, 0.9); display: none; justify-content: center; align-items: center; z-index: 210; }
        .create-box { background: var(--panel); padding: 25px; border-radius: 15px; width: 85%; max-width: 350px; border: 1px solid var(--gold); }

        #admin-screen { padding: 20px; overflow-y: auto; }
        .admin-table { width: 100%; border-collapse: collapse; margin-top: 15px; background: #1a1a1a; font-size: 14px; }
        .admin-table th, .admin-table td { border: 1px solid #333; padding: 12px; text-align: left; }
        .admin-table th { background: #111; color: var(--gold); }
        .btn-sm { padding: 5px 10px; font-size: 12px; border-radius: 5px; cursor: pointer; border: none; font-weight: bold; margin-right: 5px; }
        .btn-edit { background: var(--blue); color: white; }
        .btn-ban { background: var(--red); color: white; }
        .btn-unban { background: var(--accent); color: black; }
        .banned-row { color: #555; background: #0d0d0d; }
    </style>
</head>
<body>

    <div id="auth-screen" class="screen active">
        <h2 style="color:var(--accent); margin-bottom:20px; letter-spacing:3px">SNOOKER PRO</h2>
        <div class="auth-box">
            <input type="text" id="username" placeholder="กรอกไอดีผู้เล่น" autocomplete="off">
            <input type="password" id="password" placeholder="กรอกรหัสผ่าน">
            
            <button class="btn" onclick="handleLogin()" style="margin-bottom: 10px;">เข้าสู่ระบบ (LOGIN)</button>
            <button class="btn btn-alt" onclick="handleRegister()" style="background: var(--blue); margin-top: 0;">สมัครไอดีใหม่ (REGISTER)</button>
            
            <p style="font-size: 12px; color: #888; margin-top: 15px;">รหัสผ่านต้องมีความยาว 6 ตัวอักษรขึ้นไป</p>
        </div>
    </div>

    <div id="lobby-screen" class="screen">
        <div style="position: absolute; top: 20px; right: 20px; background: rgba(0,0,0,0.5); padding: 8px 15px; border-radius: 10px; border: 1px solid var(--gold);">
            💰 <span id="user-money" style="color: var(--gold); font-weight: bold;">0</span>
        </div>

        <h3>LOBBY</h3>
        <p style="margin:10px 0">Player: <span id="display-name" style="color:var(--accent)"></span></p>
        
        <div style="width: 100%; max-width: 350px; margin-bottom: 10px;">
            <label style="font-size: 12px; color: #888;">SELECT BOT DIFFICULTY:</label>
            <select id="bot-difficulty">
                <option value="easy">EASY (ยิงเบี้ยวบ่อย)</option>
                <option value="medium" selected>MEDIUM (ระดับกลาง)</option>
                <option value="hard">HARD (แชมป์โลกมาเอง)</option>
            </select>
        </div>

        <div id="lb-content" style="background:#1a1a1a; width:100%; border-radius:15px; padding:15px; flex:1; overflow-y:auto; border:1px solid #333; margin-bottom:15px;"></div>
        
        <button class="btn" style="width:100%; max-width:350px; margin-bottom:10px;" onclick="startGame()">PLAY WITH BOT</button>
        <button class="btn btn-alt" style="width:100%; max-width:350px; background: var(--blue);" onclick="openOnlineLobby()">🌐 PLAY ONLINE</button>
        <button class="btn btn-alt" style="width:100%; max-width:350px; background: #333;" onclick="logout()">LOGOUT</button>
    </div>

    <div id="game-screen">
        <div id="turn-banner">YOUR TURN</div>
        <div id="scoreboard">
            <div id="p1-ui" class="score-box active-p">
                <div class="type-tag" id="p1-type">OPEN TABLE</div>
                <div style="display: flex; justify-content: space-between; align-items: baseline;">
                    <span style="font-size:11px; color: #888;">PLAYER</span>
                    <span id="p1-score-val" class="score-val">0</span>
                </div>
                <div class="potted-bar" id="p1-balls"></div>
            </div>
            <div id="p2-ui" class="score-box">
                <div class="type-tag" id="p2-type">OPEN TABLE</div>
                <div style="display: flex; justify-content: space-between; align-items: baseline;">
                    <span style="font-size:11px; color: #888;">BOT</span>
                    <span id="p2-score-val" class="score-val">0</span>
                </div>
                <div class="potted-bar" id="p2-balls"></div>
            </div>
        </div>
        <div id="table-container">
            <canvas id="gameCanvas"></canvas>
            <div id="power-ui"><div id="power-fill"></div></div>
        </div>
    </div>

    <div id="modal-overlay">
        <div class="modal-content">
            <div id="result-text" style="font-size:28px; margin-bottom:10px">YOU WIN!</div>
            <div id="reason-text" style="color:#888; margin-bottom:30px">Reason message here</div>
            <button class="btn" onclick="startGame()">PLAY AGAIN</button>
            <button class="btn btn-alt" onclick="goLobby()">BACK TO LOBBY</button>
        </div>
    </div>

    <div id="online-lobby" class="online-modal">
        <div class="online-container">
            <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 15px;">
                <h3 style="color: var(--accent);">🌐 ONLINE LOBBY</h3>
                <button onclick="closeOnlineLobby()" style="background:none; border:none; color:#888; font-size:24px; cursor:pointer;">&times;</button>
            </div>
            <input type="text" id="search-room" class="room-search-bar" placeholder="🔍 ค้นหาชื่อห้องที่ต้องการ..." oninput="filterRooms()">
            <div class="room-list" id="room-list-container"></div>
            <button class="btn" style="margin-top: 15px; background: var(--gold); color: black;" onclick="openCreateRoom()">➕ สร้างห้องใหม่</button>
        </div>
    </div>

    <div id="create-room-window" class="create-room-modal">
        <div class="create-box">
            <h3 style="color: var(--gold); margin-bottom: 15px;">สร้างห้องเล่นเกม</h3>
            <label style="font-size: 12px; color: #aaa;">ชื่อห้อง (จำเป็น):</label>
            <input type="text" id="new-room-name" placeholder="ระบุชื่อห้อง...">
            
            <label style="font-size: 12px; color: #aaa;">ค่าเดิมพัน (แต้ม):</label>
            <input type="number" id="new-room-bet" value="100">
            
            <div style="display: flex; gap: 10px; margin-top: 10px;">
                <button class="btn btn-alt" style="flex: 1;" onclick="closeCreateRoom()">ยกเลิก</button>
                <button class="btn" style="flex: 1;" onclick="confirmCreateRoom()">ยืนยันสร้างห้อง</button>
            </div>
        </div>
    </div>

    <div id="admin-screen" class="screen">
        <div style="width: 100%; max-width: 800px;">
            <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 20px;">
                <h2 style="color: var(--gold);">🚨 ADMIN PANEL</h2>
                <button class="btn btn-alt" style="padding: 10px 20px;" onclick="logout()">LOGOUT</button>
            </div>
            <table class="admin-table">
                <thead>
                    <tr>
                        <th>ชื่อผู้ใช้</th>
                        <th>จำนวนเงิน (แต้ม)</th>
                        <th>จำนวนครั้งที่ชนะ</th>
                        <th>สถานะบัญชี</th>
                        <th>การจัดการ</th>
                    </tr>
                </thead>
                <tbody id="admin-user-list"></tbody>
            </table>
        </div>
    </div>

<script>
// --- 🔗 1. FIREBASE CONFIG ---
const firebaseConfig = {
  apiKey: "AIzaSyCWYctVPp1v1XoS7R4-J7QOmnK6BzOBh2w",
  authDomain: "snooker-pro-f8427.firebaseapp.com",
  projectId: "snooker-pro-f8427",
  storageBucket: "snooker-pro-f8427.firebasestorage.app",
  messagingSenderId: "966493909736",
  appId: "1:966493909736:web:0a90cdca2979d9e76d8f5d",
  measurementId: "G-1V94002VL3",
  databaseURL: "https://snooker-pro-f8427-default-rtdb.asia-southeast1.firebasedatabase.app"
};

if (!firebase.apps.length) firebase.initializeApp(firebaseConfig);
const auth = firebase.auth();
const rtdb = firebase.database();

let currentUser = null, currentUserId = null, gameActive = false, currentPlayer = 1;
let ballsMoving = false, pottedThisTurn = false, tableAssigned = false, playerType = null;
let botLevel = 'medium';

const canvas = document.getElementById('gameCanvas');
const ctx = canvas.getContext('2d');
let balls = [], cueBall, isDragging = false, dragStart = null, currentTouch = null, power = 0;
let tableW, tableH, ballR = 8;

// เก็บการเชื่อมต่อเพื่อสั่งยกเลิกตอนเล่นเกม (แก้ปัญหาเกมค้าง)
let roomsRef = null;

// --- 🛠️ 2. AUTH SYSTEM ---
function handleLogin() {
    const u = document.getElementById('username').value.trim();
    const p = document.getElementById('password').value;
    if(!u || !p) { alert("กรุณากรอกข้อมูลให้ครบ!"); return; }
    const email = `${u.replace(/[^a-zA-Z0-9]/g, "")}@snookerpro.com`;
    
    auth.signInWithEmailAndPassword(email, p)
    .then((userCredential) => { loginSuccess(u, userCredential.user.uid); })
    .catch(err => { alert("เข้าสู่ระบบไม่สำเร็จ: รหัสผ่านไม่ถูกต้อง หรือยังไม่ได้สมัครสมาชิก"); });
}

function handleRegister() {
    const u = document.getElementById('username').value.trim();
    const p = document.getElementById('password').value;
    if(!u || !p) { alert("กรุณากรอกข้อมูลให้ครบ!"); return; }
    if(p.length < 6) { alert("รหัสผ่านต้องยาวอย่างน้อย 6 ตัวอักษร"); return; }
    const email = `${u.replace(/[^a-zA-Z0-9]/g, "")}@snookerpro.com`;
    
    auth.createUserWithEmailAndPassword(email, p)
    .then((userCredential) => {
        const uid = userCredential.user.uid;
        let role = (u.toLowerCase() === "admin") ? "admin" : "user";
        rtdb.ref('users/' + uid).set({ username: u, wins: 0, money: 1000, banned: false, role: role })
        .then(() => { alert("สมัครสมาชิกสำเร็จ!"); loginSuccess(u, uid); });
    })
    .catch((error) => {
        if (error.code === 'auth/email-already-in-use') alert("ชื่อนี้ถูกใช้ไปแล้ว กรุณากดปุ่ม เข้าสู่ระบบ");
        else alert("เกิดข้อผิดพลาด: " + error.message);
    });
}

function loginSuccess(username, uid) {
    currentUser = username; currentUserId = uid;
    rtdb.ref('users/' + uid).once('value').then((snapshot) => {
        const data = snapshot.val();
        if (data.banned) { alert("บัญชีของคุณถูกระงับ"); auth.signOut(); return; }
        
        if (data.role === "admin") {
            switchScreen('admin-screen'); listenAdminData();
        } else {
            document.getElementById('display-name').innerText = username;
            document.getElementById('user-money').innerText = data.money;
            switchScreen('lobby-screen'); listenLobbyData();
        }
    });
}

function switchScreen(id) {
    document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
    document.getElementById('game-screen').style.display = (id === 'game-screen' ? 'flex' : 'none');
    if(id !== 'game-screen') document.getElementById(id).classList.add('active');
}

function logout() { 
    if(roomsRef) roomsRef.off(); // ยกเลิกดึงข้อมูล
    auth.signOut(); currentUser = null; currentUserId = null; switchScreen('auth-screen'); 
}
function goLobby() { document.getElementById('modal-overlay').style.display = 'none'; switchScreen('lobby-screen'); listenLobbyData(); }

// --- 🌐 3. DATABASE LISTENERS ---
function listenLobbyData() {
    // 1. ดึงข้อมูลตาราง Ranking
    rtdb.ref('users').orderByChild('wins').limitToLast(10).on('value', (snapshot) => {
        const lb = document.getElementById('lb-content');
        lb.innerHTML = "<h4 style='color:#555; margin-bottom:10px'>RANKING</h4>";
        let list = []; snapshot.forEach(child => { list.push(child.val()); });
        list.reverse();
        
        list.forEach((d, i) => {
            if(d.role === "admin") return;
            lb.innerHTML += `<div style="display:flex; justify-content:space-between; padding:8px 0; border-bottom:1px solid #222">
                <span>${i+1}. ${d.username}</span>
                <span>💰 ${d.money || 0} | 🏆 ${d.wins || 0} Wins</span>
            </div>`;
        });
    });
    
    // 2. ดึงเงินปัจจุบัน
    rtdb.ref('users/' + currentUserId + '/money').on('value', (snapshot) => {
        if(snapshot.exists()) document.getElementById('user-money').innerText = snapshot.val();
    });
    
    // 3. ดึงห้องออนไลน์
    roomsRef = rtdb.ref('rooms');
    roomsRef.on('value', (snapshot) => {
        const container = document.getElementById('room-list-container');
        container.innerHTML = "";
        if(!snapshot.exists()) { container.innerHTML = "<p style='color:#555; text-align:center; margin-top:20px;'>ยังไม่มีห้องออนไลน์</p>"; return; }
        
        snapshot.forEach(child => {
            const room = child.val();
            const div = document.createElement('div');
            div.className = "room-item";
            div.setAttribute('data-name', room.name);
            div.innerHTML = `
                <div class="room-info"><h4>${room.name}</h4><p>Host: ${room.owner}</p><p style="color:var(--gold);">Bet: ${room.bet}</p></div>
                <button class="btn-join" onclick="joinRoom('${child.key}', ${room.bet})">JOIN</button>
            `;
            container.appendChild(div);
        });
    });
}

function listenAdminData() {
    rtdb.ref('users').on('value', (snapshot) => {
        const tbody = document.getElementById('admin-user-list');
        tbody.innerHTML = "";
        snapshot.forEach(child => {
            const uId = child.key; const data = child.val();
            if(data.role === "admin") return;
            const tr = document.createElement('tr');
            if(data.banned) tr.className = "banned-row";
            tr.innerHTML = `
                <td>${data.username}</td><td>💰 ${data.money}</td><td>🏆 ${data.wins}</td>
                <td style="color:${data.banned ? 'var(--red)':'var(--accent)'}">${data.banned ? 'Banned':'Normal'}</td>
                <td>
                    <button class="btn-sm btn-edit" onclick="adminEditMoney('${uId}', ${data.money})">Edit Money</button>
                    ${data.banned ? `<button class="btn-sm btn-unban" onclick="adminSetBan('${uId}', false)">Unban</button>` : `<button class="btn-sm btn-ban" onclick="adminSetBan('${uId}', true)">Ban</button>`}
                </td>
            `;
            tbody.appendChild(tr);
        });
    });
}

function adminEditMoney(uId, currentMoney) {
    const newMoney = prompt("ระบุจำนวนเงินแต้มใหม่:", currentMoney);
    if(newMoney !== null && !isNaN(newMoney)) rtdb.ref('users/' + uId).update({ money: parseInt(newMoney) });
}
function adminSetBan(uId, isBan) {
    if(confirm(`คุณแน่ใจหรือไม่ที่จะทำการนี้?`)) rtdb.ref('users/' + uId).update({ banned: isBan });
}

// UI Controls
function openOnlineLobby() { document.getElementById('online-lobby').style.display = 'flex'; }
function closeOnlineLobby() { document.getElementById('online-lobby').style.display = 'none'; }
function openCreateRoom() { document.getElementById('create-room-window').style.display = 'flex'; }
function closeCreateRoom() { document.getElementById('create-room-window').style.display = 'none'; }

function confirmCreateRoom() {
    const name = document.getElementById('new-room-name').value.trim();
    const bet = parseInt(document.getElementById('new-room-bet').value);
    if(!name) { alert("กรุณากรอกชื่อห้อง!"); return; }
    
    rtdb.ref('users/' + currentUserId + '/money').once('value').then(snap => {
        if(snap.val() < bet) { alert("คุณมีแต้มเงินไม่พอวางเดิมพัน!"); return; }
        rtdb.ref('rooms').push().set({ name: name, bet: bet, owner: currentUser, ownerId: currentUserId })
        .then(() => { alert(`สร้างห้องสำเร็จ!`); closeCreateRoom(); });
    });
}
function joinRoom(roomId, bet) {
    alert("ระบบห้องแข่งขันออนไลน์กำลังอัปเกรดเพื่อป้องกันบั๊กเต็มรูปแบบในเวอร์ชันหน้า!");
}

// --- 🎮 4. GAME LOGIC (แก้ปัญหาค้างและบอลหาย) ---
function startGame() {
    // ตัดการฟังข้อมูล Firebase ทันทีเพื่อลดการประมวลผล (แก้เกมค้าง)
    if(roomsRef) roomsRef.off();
    
    document.getElementById('modal-overlay').style.display = 'none';
    botLevel = document.getElementById('bot-difficulty').value;
    switchScreen('game-screen');
    
    gameActive = true; currentPlayer = 1; tableAssigned = false; playerType = null;
    document.getElementById('p1-type').innerText = "OPEN TABLE";
    document.getElementById('p2-type').innerText = "OPEN TABLE";
    document.getElementById('p1-score-val').innerText = "0";
    document.getElementById('p2-score-val').innerText = "0";
    document.getElementById('p1-balls').innerHTML = "";
    document.getElementById('p2-balls').innerHTML = "";
    
    resize(); createBalls(); updateTurnUI(); requestAnimationFrame(loop);
}

function resize() {
    const container = document.getElementById('table-container');
    const w = container.clientWidth, h = container.clientHeight;
    if (w * 2 < h) { tableW = w * 0.95; tableH = tableW * 2; } 
    else { tableH = h * 0.95; tableW = tableH / 2; }
    canvas.width = tableW; canvas.height = tableH;
    ballR = tableW / 36;
}

class Ball {
    constructor(x, y, color, type, group) {
        this.x = x; this.y = y; this.color = color; this.type = type; this.group = group;
        this.vx = 0; this.vy = 0; this.inPocket = false;
    }
    draw() {
        if(this.inPocket) return;
        ctx.beginPath(); ctx.arc(this.x, this.y, ballR, 0, Math.PI*2);
        ctx.fillStyle = this.color; ctx.fill();
        if(this.group === 'striped') {
            ctx.fillStyle = "white"; ctx.fillRect(this.x-ballR, this.y-ballR/2, ballR*2, ballR);
            ctx.beginPath(); ctx.arc(this.x, this.y, ballR, 0, Math.PI*2); ctx.strokeStyle = "rgba(0,0,0,0.2)"; ctx.stroke();
        }
        ctx.strokeStyle = "rgba(0,0,0,0.4)"; ctx.stroke();
        ctx.beginPath(); ctx.arc(this.x-ballR/3, this.y-ballR/3, ballR/4, 0, Math.PI*2); ctx.fillStyle="rgba(255,255,255,0.2)"; ctx.fill();
    }
    update() {
        if(this.inPocket) return;
        this.x += this.vx; this.y += this.vy;
        this.vx *= 0.985; this.vy *= 0.985; // แรงเสียดทาน
        
        if(Math.hypot(this.vx, this.vy) < 0.15) { this.vx = 0; this.vy = 0; }
        
        // Anti-Tunneling: ระบบป้องกันขอบโต๊ะดูดบอลหาย
        if (this.x < ballR) { this.x = ballR; this.vx = Math.abs(this.vx) * 0.7; }
        if (this.x > tableW - ballR) { this.x = tableW - ballR; this.vx = -Math.abs(this.vx) * 0.7; }
        if (this.y < ballR) { this.y = ballR; this.vy = Math.abs(this.vy) * 0.7; }
        if (this.y > tableH - ballR) { this.y = tableH - ballR; this.vy = -Math.abs(this.vy) * 0.7; }
        
        // ตรวจสอบลงหลุม
        const pkts = [{x:0,y:0},{x:tableW/2,y:0},{x:tableW,y:0},{x:0,y:tableH},{x:tableW/2,y:tableH},{x:tableW,y:tableH}];
        pkts.forEach(p => {
            if(Math.hypot(this.x - p.x, this.y - p.y) < ballR * 2.2) { this.inPocket = true; this.vx = 0; this.vy = 0; processPocket(this); }
        });
    }
}

function processPocket(ball) {
    if(ball.type === 'cue') { 
        setTimeout(() => { ball.inPocket = false; ball.x = tableW/2; ball.y = tableH*0.75; ball.vx=0; ball.vy=0; }, 1000); 
        return; 
    }
    
    let awardTo = currentPlayer;
    if(tableAssigned) {
        const myType = (currentPlayer === 1) ? playerType : (playerType === 'solid' ? 'striped' : 'solid');
        if(ball.group !== 'black' && ball.group !== myType) awardTo = (currentPlayer === 1) ? 2 : 1;
    }
    
    const scoreEl = document.getElementById(`p${awardTo}-score-val`);
    scoreEl.innerText = parseInt(scoreEl.innerText) + 10;
    
    const bar = document.getElementById(`p${awardTo}-balls`);
    const dot = document.createElement('div');
    dot.className = `mini-ball ${ball.group === 'striped' ? 'mini-striped' : ''}`;
    dot.style.background = ball.color;
    bar.appendChild(dot);

    if(ball.group === 'black') {
        if(!tableAssigned) { endGame(currentPlayer === 1 ? 2 : 1, "Potted Black too early!"); return; }
        const myType = (currentPlayer === 1) ? playerType : (playerType === 'solid' ? 'striped' : 'solid');
        const remainingMyBalls = balls.filter(b => !b.inPocket && b.group === myType);
        if(remainingMyBalls.length > 0) endGame(currentPlayer === 1 ? 2 : 1, "Potted Black too early!");
        else endGame(currentPlayer, "Cleared the table! You win!");
        return;
    }
    
    if(!tableAssigned) {
        tableAssigned = true;
        playerType = (currentPlayer === 1) ? ball.group : (ball.group === 'solid' ? 'striped' : 'solid');
        document.getElementById('p1-type').innerText = playerType.toUpperCase();
        document.getElementById('p2-type').innerText = (playerType === 'solid' ? 'STRIPED' : 'SOLID');
        pottedThisTurn = true;
    } else {
        const myType = (currentPlayer === 1) ? playerType : (playerType === 'solid' ? 'striped' : 'solid');
        if(ball.group === myType) pottedThisTurn = true;
    }
}

function endGame(winner, reason) {
    gameActive = false;
    const overlay = document.getElementById('modal-overlay');
    if(winner === 1) {
        document.getElementById('result-text').innerText = "YOU WIN!";
        document.getElementById('result-text').style.color = "var(--accent)";
        rtdb.ref('users/' + currentUserId + '/wins').transaction(current => (current || 0) + 1);
    } else {
        document.getElementById('result-text').innerText = "YOU LOSE!";
        document.getElementById('result-text').style.color = "var(--red)";
    }
    document.getElementById('reason-text').innerText = reason;
    overlay.style.display = 'flex';
}

function createBalls() {
    balls = []; cueBall = new Ball(tableW/2, tableH * 0.75, 'white', 'cue', 'cue'); balls.push(cueBall);
    const colors = ['#f1c40f','#2980b9','#e74c3c','#8e44ad','#e67e22','#27ae60','#c0392b'];
    let data = []; colors.forEach(c => data.push({c, g:'solid'})); colors.forEach(c => data.push({c, g:'striped'}));
    data.sort(() => Math.random() - 0.5); data.splice(7, 0, {c:'black', g:'black'}); 
    const centerX = tableW / 2, centerY = tableH * 0.28, step = ballR * 2.1; let idx = 0;
    for(let r=0; r<5; r++) { for(let c=0; c<=r; c++) { let b = data[idx++]; balls.push(new Ball(centerX - (r*ballR) + (c*step), centerY + (r*ballR*1.9), b.c, 'target', b.g)); } }
}

// Controls
canvas.addEventListener('touchstart', (e) => { if(ballsMoving || currentPlayer !== 1) return; dragStart = { x: e.touches[0].clientX, y: e.touches[0].clientY }; isDragging = true; }, {passive:false});
canvas.addEventListener('touchmove', (e) => { if(!isDragging) return; currentTouch = { x: e.touches[0].clientX, y: e.touches[0].clientY }; const dist = Math.hypot(currentTouch.x - dragStart.x, currentTouch.y - dragStart.y); power = Math.min(dist / 6, 22); document.getElementById('power-fill').style.height = (power * 4.5) + '%'; }, {passive:false});
canvas.addEventListener('touchend', () => { if(!isDragging || !currentTouch) return; const angle = Math.atan2(dragStart.y - currentTouch.y, dragStart.x - currentTouch.x); cueBall.vx = Math.cos(angle) * power; cueBall.vy = Math.sin(angle) * power; isDragging = false; power = 0; document.getElementById('power-fill').style.height = '0%'; ballsMoving = true; pottedThisTurn = false; });

// Loop หลักของเกม
function loop() {
    if(!gameActive) return;
    ctx.clearRect(0,0,tableW,tableH); 
    ctx.fillStyle = '#111';
    
    // วาดหลุม
    [{x:0,y:0},{x:tableW/2,y:0},{x:tableW,y:0},{x:0,y:tableH},{x:tableW/2,y:tableH},{x:tableW,y:tableH}].forEach(p => { ctx.beginPath(); ctx.arc(p.x, p.y, ballR*1.8, 0, Math.PI*2); ctx.fill(); });
    
    if(isDragging && currentTouch) { 
        const angle = Math.atan2(dragStart.y - currentTouch.y, dragStart.x - currentTouch.x); 
        ctx.beginPath(); ctx.moveTo(cueBall.x, cueBall.y); ctx.lineTo(cueBall.x + Math.cos(angle)*100, cueBall.y + Math.sin(angle)*100); ctx.strokeStyle = "rgba(255,255,255,0.3)"; ctx.setLineDash([5,5]); ctx.stroke(); ctx.setLineDash([]); 
    }
    
    balls.forEach(b => { 
        b.update(); 
        b.draw(); 
        
        // Physics การชน
        balls.forEach(t => { 
            if(b === t || b.inPocket || t.inPocket) return; 
            const dist = Math.hypot(b.x - t.x, b.y - t.y); 
            
            if(dist < ballR * 2) { 
                const angle = Math.atan2(t.y-b.y, t.x-b.x);
                const overlap = ballR*2-dist; 
                
                // แยกบอลออกไม่ให้ซ้อนกัน (แก้บั๊ก overlap เด้งทะลุโต๊ะ)
                b.x -= Math.cos(angle)*overlap*0.5; b.y -= Math.sin(angle)*overlap*0.5; 
                t.x += Math.cos(angle)*overlap*0.5; t.y += Math.sin(angle)*overlap*0.5; 
                
                const v1 = b.vx*Math.cos(angle) + b.vy*Math.sin(angle), v2 = t.vx*Math.cos(angle) + t.vy*Math.sin(angle); 
                b.vx += (v2-v1)*Math.cos(angle); b.vy += (v2-v1)*Math.sin(angle); 
                t.vx += (v1-v2)*Math.cos(angle); t.vy += (v1-v2)*Math.sin(angle); 
            } 
        }); 
    });
    
    // เช็คบอลหยุดวิ่ง
    if(ballsMoving && !balls.some(b => b.vx !== 0 || b.vy !== 0)) { 
        ballsMoving = false; 
        if(!pottedThisTurn) { 
            currentPlayer = (currentPlayer === 1 ? 2 : 1); 
            if(currentPlayer === 2) botPlay(); 
        } else if(currentPlayer === 2) {
            botPlay(); 
        }
        updateTurnUI(); 
    }
    requestAnimationFrame(loop);
}

function botPlay() { 
    setTimeout(() => { 
        const myType = playerType === 'solid' ? 'striped' : 'solid'; 
        const targets = balls.filter(b => !b.inPocket && (b.group === myType || (tableAssigned && b.group === 'black'))); 
        if(targets.length > 0) { 
            const target = targets[Math.floor(Math.random()*targets.length)]; 
            let angle = Math.atan2(target.y - cueBall.y, target.x - cueBall.x); 
            
            if (botLevel === 'easy') angle += (Math.random() - 0.5) * 0.35; 
            else if (botLevel === 'medium') angle += (Math.random() - 0.5) * 0.12; 
            
            const shotPower = botLevel === 'hard' ? 18 : 10 + Math.random()*6; 
            cueBall.vx = Math.cos(angle) * shotPower; cueBall.vy = Math.sin(angle) * shotPower; 
            ballsMoving = true; pottedThisTurn = false; 
        } 
    }, 1200); 
}

function updateTurnUI() { 
    document.getElementById('turn-banner').innerText = currentPlayer === 1 ? "YOUR TURN" : "BOT'S TURN"; 
    document.getElementById('p1-ui').classList.toggle('active-p', currentPlayer === 1); 
    document.getElementById('p2-ui').classList.toggle('active-p', currentPlayer === 2); 
}
</script>
</body>
</html>
