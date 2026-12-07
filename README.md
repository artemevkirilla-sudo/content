<!doctype html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Chat</title>
<style>
  :root { --bg: #f6f7f9; --panel: #fff; --text: #000; --border: #e5e7eb; --hover: #f0f4f8; --primary: #2b6cb0; --text-muted: #999; --bubble: #e0f0ff; }
  body.dark { --bg: #17212b; --panel: #232e3c; --text: #e2e8f0; --border: #101921; --hover: #2b3e50; --primary: #4299e1; --text-muted: #8b9eb0; --bubble: #2b5278; }
  body { margin: 0; font-family: system-ui; display: flex; height: 100vh; background: var(--bg); color: var(--text); transition: background 0.3s, color 0.3s; }
  #sidebar { width: 240px; border-right: 1px solid var(--border); padding: 10px; overflow-y: auto; background: var(--panel); display: none; }
  @media(min-width: 600px) { #sidebar { display: block; } }
  .room { display: flex; align-items: center; gap: 6px; padding: 8px; cursor: pointer; border-radius: 6px; margin-bottom: 4px; font-size: 14px; }
  .room:hover, .room.active { background: var(--hover); }
  .room .name { flex: 1; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
  .room .dot { width: 8px; height: 8px; border-radius: 50%; background: #cbd5e0; }
  .room .dot.online { background: #38a169; }
  .room .badge { background: var(--primary); color: #fff; border-radius: 10px; padding: 0 6px; font-size: 11px; }
  .section { font-size: 11px; color: var(--text-muted); margin: 10px 0 4px; text-transform: uppercase; }
  #main { flex: 1; display: flex; flex-direction: column; position: relative; }
  #header { padding: 10px 14px; background: var(--panel); border-bottom: 1px solid var(--border); display: flex; justify-content: space-between; align-items: center; }
  #menuBtn { background:none; border:0; font-size:24px; cursor:pointer; color: var(--text); padding: 0 10px 0 0; }
  #profileBtn { width: 36px; height: 36px; border-radius: 50%; background: var(--primary); color: #fff; display: flex; align-items: center; justify-content: center; font-size: 18px; font-weight: bold; cursor: pointer; border: none; }
  #messages { flex: 1; overflow-y: auto; padding: 14px; }
  .msg { margin: 8px 0; position: relative; }
  .msg .u { font-weight: 600; color: var(--primary); }
  .msg .premium-crown { font-size: 14px; margin-left: 4px; }
  .msg .t { color: var(--text-muted); font-size: 12px; margin-left: 6px; }
  .msg .b { display: block; margin-top: 2px; white-space: pre-wrap; word-wrap: break-word; background: var(--panel); padding: 8px 12px; border-radius: 12px; display: inline-block; max-width: 85%; }
  .msg[data-mine="1"] .b { background: var(--bubble); }
  .msg .media-content { margin-top: 5px; border-radius: 12px; overflow: hidden; display: inline-block; }
  .msg audio { outline: none; max-width: 100%; }
  .msg .video-note { width: 180px; height: 180px; border-radius: 50%; object-fit: cover; cursor: pointer; background: #000; }
  .msg .file { display:inline-block; margin-top:6px; padding: 6px 10px; background: var(--hover); border-radius: 6px; font-size: 13px; text-decoration:none; color: var(--primary); }
  .msg img.att { max-width: 200px; border-radius: 8px; display:block; }
  .msg .actions { opacity: 0; margin-left: 6px; font-size: 11px; }
  .msg:hover .actions { opacity: 1; }
  .msg .receipt { color: var(--text-muted); font-size: 12px; margin-left: 6px; }
  .msg .receipt.read { color: var(--primary); }
  .deleted-text { color: var(--text-muted); font-style: italic; }
  .gift-msg { background: linear-gradient(135deg, #fff5f5, #ffebeb); border: 1px solid #ffc9c9; padding: 15px; border-radius: 16px; display: inline-block; text-align: center; margin-top: 5px; color: #000; box-shadow: 0 4px 12px rgba(0,0,0,0.1); }
  .gift-emoji { font-size: 50px; display: block; margin-bottom: 5px; animation: pop 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275); }
  @keyframes pop { 0% { transform: scale(0.3) rotate(-20deg); } 100% { transform: scale(1) rotate(0deg); } }
  #composer { display: flex; padding: 10px; border-top: 1px solid var(--border); gap: 8px; background: var(--panel); align-items: center; }
  #text { flex: 1; padding: 10px; border: 1px solid var(--border); border-radius: 8px; background: var(--bg); color: var(--text); }
  #send { padding: 10px 18px; border: 0; border-radius: 8px; background: var(--primary); color:#fff; cursor: pointer; }
  .icon-btn { padding: 6px; border: 1px solid var(--border); border-radius: 8px; background: var(--bg); color: var(--text); cursor:pointer; font-size: 18px; display: flex; align-items: center; justify-content: center; transition: 0.2s; }
  .icon-btn.recording { background: #e53e3e; color: #fff; animation: pulse 1s infinite; }
  @keyframes pulse { 0% { opacity: 1; } 50% { opacity: 0.5; } 100% { opacity: 1; } }
  #file { display: none; }
  #status { color: #c00; font-size: 12px; padding: 0 14px; background: var(--panel); min-height: 16px; }
  #modal { position: fixed; inset: 0; background: rgba(0,0,0,.6); display: none; place-items: center; z-index: 10; backdrop-filter: blur(4px); }
  #modal.open { display: grid; }
  #modal .box { background: var(--panel); padding: 20px; border-radius: 16px; width: 340px; max-height: 85vh; overflow-y: auto; color: var(--text); box-shadow: 0 10px 25px rgba(0,0,0,0.2); }
  #modal .user { padding: 8px; border-radius: 6px; cursor: pointer; }
  #modal .user:hover { background: var(--hover); }
  #modal input { width: 100%; box-sizing: border-box; padding: 8px; margin-bottom: 10px; border: 1px solid var(--border); border-radius: 6px; background: var(--bg); color: var(--text); }
  #modal .btn { width: 100%; padding: 10px; border: 0; border-radius: 8px; background: var(--primary); color:#fff; cursor:pointer; margin-top: 10px; }
  .gift-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 12px; margin-top: 15px; }
  .gift-item { border: 1px solid var(--border); padding: 12px 5px; border-radius: 12px; text-align: center; cursor: pointer; transition: 0.2s; background: var(--panel); position: relative; overflow: hidden; }
  .gift-item:hover { background: var(--hover); transform: translateY(-3px); box-shadow: 0 4px 12px rgba(0,0,0,0.1); }
  .gift-item .g-emoji { font-size: 36px; display: block; margin-bottom: 5px; transition: 0.3s; }
  .gift-item:hover .g-emoji { transform: scale(1.2); }
  .gift-item .g-name { font-size: 13px; margin: 5px 0; color: var(--text); font-weight: 500; }
  .gift-item .g-price { font-size: 12px; color: #d97706; font-weight: bold; background: rgba(217, 119, 6, 0.1); display: inline-block; padding: 2px 8px; border-radius: 10px; }
  .gift-item.premium { border: 2px solid #fbbf24; background: linear-gradient(to bottom, var(--panel), rgba(251, 191, 36, 0.1)); }
  .gift-item.premium .g-price { color: #b45309; }
  #profileMenu { position: fixed; top: 0; left: -320px; width: 300px; height: 100vh; background: var(--panel); z-index: 20; transition: left 0.3s ease; box-shadow: 2px 0 10px rgba(0,0,0,0.1); display: flex; flex-direction: column; }
  #profileMenu.open { left: 0; }
  #profileHeader { padding: 20px; background: var(--bg); border-bottom: 1px solid var(--border); display: flex; align-items: center; gap: 15px; }
  #profileHeader .avatar { width: 60px; height: 60px; border-radius: 50%; background: var(--primary); color: #fff; display: flex; align-items: center; justify-content: center; font-size: 28px; font-weight: bold; position: relative;}
  #profileHeader .info h3 { margin: 0; font-size: 18px; }
  #profileHeader .info p { margin: 2px 0 0; font-size: 13px; color: var(--text-muted); }
  .menu-list { flex: 1; overflow-y: auto; padding: 10px 0; }
  .menu-item { display: flex; align-items: center; gap: 15px; padding: 12px 20px; cursor: pointer; font-size: 15px; color: var(--text); }
  .menu-item:hover { background: var(--hover); }
  .menu-item .icon { font-size: 18px; width: 24px; text-align: center; color: var(--text-muted); }
  .menu-item.danger { color: #e53e3e; }
  .menu-item .toggle { margin-left: auto; width: 40px; height: 22px; background: #ccc; border-radius: 11px; position: relative; transition: 0.3s; }
  .menu-item .toggle::after { content: ''; position: absolute; top: 2px; left: 2px; width: 18px; height: 18px; background: #fff; border-radius: 50%; transition: 0.3s; }
  body.dark .menu-item .toggle { background: var(--primary); }
  body.dark .menu-item .toggle::after { left: 20px; }
  #profileOverlay { position: fixed; inset: 0; background: rgba(0,0,0,0.5); z-index: 15; display: none; }
  #profileOverlay.open { display: block; }
  .tg-modal { text-align: center; color: #fff; background: #17212b; border-radius: 16px; padding: 30px 20px; }
  .tg-icon { font-size: 80px; margin-bottom: 20px; text-shadow: 0 0 30px rgba(255,255,255,0.3); }
  .tg-title { font-size: 22px; font-weight: bold; margin-bottom: 10px; }
  .tg-desc { font-size: 13px; color: #8b9eb0; margin-bottom: 20px; line-height: 1.4; }
  .tg-balance-box { background: #232e3c; border-radius: 12px; padding: 20px; margin-bottom: 20px; }
  .tg-balance-val { font-size: 32px; font-weight: bold; display: flex; align-items: center; justify-content: center; gap: 10px; }
  .tg-btn { background: #2ea6ff; color: #fff; border: none; padding: 15px; border-radius: 25px; width: 100%; font-size: 16px; font-weight: bold; cursor: pointer; }
  .tg-feature { display: flex; align-items: center; gap: 15px; text-align: left; margin-top: 15px; padding: 10px; border-radius: 8px; }
  .tg-feature:hover { background: rgba(255,255,255,0.05); }
  .tg-feature-icon { width: 40px; height: 40px; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-size: 20px; flex-shrink: 0; }
  .tg-feature-text b { display: block; font-size: 15px; margin-bottom: 3px; color: #fff;}
  .tg-feature-text span { font-size: 12px; color: #8b9eb0; }
  .tg-btn-premium { background: linear-gradient(90deg, #8b5cf6, #ec4899); }
  #videoPreviewContainer { display: none; position: fixed; inset: 0; background: rgba(0,0,0,0.9); z-index: 50; flex-direction: column; align-items: center; justify-content: center; color: #fff; }
  #videoPreviewContainer video { width: 250px; height: 250px; border-radius: 50%; object-fit: cover; transform: scaleX(-1); }
  #videoPreviewContainer .controls { margin-top: 20px; display: flex; gap: 20px; }
  #videoPreviewContainer button { padding: 15px 30px; border-radius: 30px; border: none; font-size: 16px; cursor: pointer; font-weight: bold; }
</style>
</head>
<body>

<div id="profileOverlay" onclick="toggleProfileMenu()"></div>
<div id="profileMenu">
  <div id="profileHeader">
    <div class="avatar" id="profAvatar">?</div>
    <div class="info"><h3 id="profName">...</h3><p id="profUsername">@...</p></div>
  </div>
  <div class="menu-list">
    <div class="menu-item" onclick="toggleProfileMenu(); showStars()"><span class="icon">⭐</span> Звёзды Telegram</div>
    <div class="menu-item" onclick="toggleProfileMenu(); showGrams()"><span class="icon">💎</span> Заработанные GRAM</div>
    <div class="menu-item" onclick="toggleProfileMenu(); showPremium()"><span class="icon">🌟</span> Telegram Premium</div>
    <div class="menu-item" onclick="toggleProfileMenu(); showBusiness()"><span class="icon">💼</span> Telegram для бизнеса</div>
    <hr style="border:0; border-top:1px solid var(--border); margin: 5px 0;">
    <div class="menu-item" onclick="toggleProfileMenu(); createRoomPrompt('group')"><span class="icon">👥</span> Создать группу</div>
    <div class="menu-item" onclick="toggleProfileMenu(); createRoomPrompt('channel')"><span class="icon">📢</span> Создать канал</div>
    <div class="menu-item" onclick="toggleProfileMenu(); openSavedMessages()"><span class="icon">📑</span> Избранное</div>
    <div class="menu-item" onclick="toggleTheme()"><span class="icon">🌙</span> Ночной режим<div class="toggle" id="themeToggle"></div></div>
    <div class="menu-item danger" onclick="logout()"><span class="icon">🚪</span> Выйти</div>
  </div>
</div>

<div id="sidebar">
  <div style="font-size: 11px; color: var(--text-muted); margin: 10px 0 4px;">ДИАЛОГИ 🔒</div>
  <div id="dialogsList"></div>
  <div class="section">ГРУППЫ</div>
  <div id="roomsList"></div>
  <div class="section">КАНАЛЫ</div>
  <div id="channelsList"></div>
</div>

<div id="main">
  <div id="header">
    <div style="display:flex; align-items:center;">
      <button id="menuBtn">☰</button>
      <b id="roomName">—</b>
    </div>
    <div style="display:flex; align-items:center; gap:10px;">
      <span style="font-size: 14px; font-weight: bold; color: #d97706; cursor:pointer;" onclick="showStars()">⭐ <span id="myBalance">0</span></span>
      <button id="profileBtn" onclick="toggleProfileMenu()">?</button>
    </div>
  </div>
  <div id="status"></div>
  <div id="messages"></div>
  
  <div id="composer">
    <button id="giftBtn" class="icon-btn" title="Подарок">🎁</button>
    <label id="attach" class="icon-btn">📎<input id="file" type="file"></label>
    <button id="voiceBtn" class="icon-btn" title="Голосовое">🎤</button>
    <button id="videoBtn" class="icon-btn" title="Видеокружок">📹</button>
    <input id="text" placeholder="Сообщение...">
    <button id="send">➤</button>
  </div>
</div>

<div id="modal"><div class="box" id="modalBox"></div></div>
<div id="videoPreviewContainer">
  <video id="videoPreview" autoplay muted playsinline></video>
  <div class="controls" id="videoControls">
    <button id="btnCancelVideo" style="background:#e53e3e; color:#fff;">Отмена</button>
    <button id="btnRecordVideo" style="background:#fff; color:#000;">Записать</button>
  </div>
</div>

<script src="/socket.io/socket.io.js"></script>
<script>
const token = localStorage.getItem('token');
const me = localStorage.getItem('username');
const myId = Number(localStorage.getItem('userId'));
const myName = localStorage.getItem('name') || me;
if (!token) location.href = '/';
const $ = (s) => document.querySelector(s);

$('#profName').textContent = myName;
$('#profUsername').textContent = '@' + me;
$('#profAvatar').textContent = myName.charAt(0).toUpperCase();
$('#profileBtn').textContent = myName.charAt(0).toUpperCase();

if (localStorage.getItem('theme') === 'dark') { document.body.classList.add('dark'); $('#themeToggle').style.background = 'var(--primary)'; }
function toggleTheme() { document.body.classList.toggle('dark'); const isDark = document.body.classList.contains('dark'); localStorage.setItem('theme', isDark ? 'dark' : 'light'); $('#themeToggle').style.background = isDark ? 'var(--primary)' : '#ccc'; }
function toggleProfileMenu() { $('#profileMenu').classList.toggle('open'); $('#profileOverlay').classList.toggle('open'); }
function logout() { localStorage.clear(); location.href = '/'; }

const socket = io({ auth: { token } });
const authHdr = { Authorization: 'Bearer ' + token };
const messagesEl = $('#messages'), textEl = $('#text');
const roomNameEl = $('#roomName'), statusEl = $('#status');

let onlineSet = new Set();
let currentRoom = null, roomsMeta = new Map(), dialogsMap = new Map();
const roomKeys = new Map(), peerReads = new Map();
let myPrivateKey = null;
let userStatus = { is_premium: 0, is_business: 0, grams: 0 };

async function loadStatus() {
  const res = await fetch('/api/user/status', { headers: authHdr }).then(r => r.json());
  userStatus = res;
  $('#myBalance').textContent = res.balance;
  if (res.is_premium) {
    $('#profName').innerHTML = myName + ' <span style="color:#fbbf24;">👑</span>';
    $('#profileBtn').style.background = 'linear-gradient(135deg, #8b5cf6, #ec4899)';
  }
}
loadStatus();

const fmt = (ts) => new Date(ts).toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' });
const b64e = (buf) => btoa(String.fromCharCode(...new Uint8Array(buf)));
const b64d = (s) => Uint8Array.from(atob(s), (c) => c.charCodeAt(0));

async function loadMyPrivateKey() {
  if (myPrivateKey) return myPrivateKey;
  const s = localStorage.getItem('privKey');
  if (!s) return null;
  myPrivateKey = await crypto.subtle.importKey('jwk', JSON.parse(s), { name: 'ECDH', namedCurve: 'P-256' }, true, ['deriveKey']);
  return myPrivateKey;
}
async function getRoomKey(roomId) {
  if (roomKeys.has(roomId)) return roomKeys.get(roomId);
  const d = dialogsMap.get(roomId);
  if (!d || !d.otherPublicKey) return null;
  try {
    const priv = await loadMyPrivateKey();
    if (!priv) return null;
    const pub = await crypto.subtle.importKey('raw', b64d(d.otherPublicKey), { name: 'ECDH', namedCurve: 'P-256' }, true, []);
    const key = await crypto.subtle.deriveKey({ name: 'ECDH', public: pub }, priv, { name: 'AES-GCM', length: 256 }, false, ['encrypt', 'decrypt']);
    roomKeys.set(roomId, key);
    return key;
  } catch { return null; }
}
async function encryptText(key, text) {
  const iv = crypto.getRandomValues(new Uint8Array(12));
  const ct = await crypto.subtle.encrypt({ name: 'AES-GCM', iv }, key, new TextEncoder().encode(text));
  return { iv: b64e(iv), ct: b64e(ct) };
}
async function decryptText(key, iv, ct) {
  return new TextDecoder().decode(await crypto.subtle.decrypt({ name: 'AES-GCM', iv: b64d(iv) }, key, b64d(ct)));
}

function refreshReceipts() {
  if (!currentRoom) return;
  const d = dialogsMap.get(currentRoom);
  const peerLast = d ? (peerReads.get(`${currentRoom}:${d.otherId}`) || 0) : 0;
  document.querySelectorAll(`.msg[data-mine="1"]`).forEach((node) => {
    const r = node.querySelector('.receipt');
    if (!r) return;
    if (d && peerLast >= Number(node.dataset.id)) { r.textContent = '✓✓'; r.classList.add('read'); }
    else { r.textContent = '✓'; r.classList.remove('read'); }
  });
}

function buildMsg(m) {
  const d = document.createElement('div');
  d.className = 'msg'; d.dataset.id = m.id;
  const mine = m.username === me;
  if (mine) d.dataset.mine = '1';
  
  if (m.isGift) {
    d.innerHTML = `<span class="u">${m.username}</span><span class="t">${fmt(m.created_at)}</span>
      <div class="gift-msg">
        <span class="gift-emoji">${m.giftData.emoji}</span>
        <b>${m.giftData.name}</b>
      </div>`;
  } else {
    d.innerHTML = '<span class="u"></span><span class="t"></span>';
    if (m.media_type) {
      d.innerHTML += `<div class="media-content" id="media-${m.id}">Загрузка...</div>`;
    } else {
      d.innerHTML += '<span class="b"></span>';
      d.querySelector('.b').textContent = m.deleted ? 'сообщение удалено' : (m.text || '');
      if (m.deleted) d.querySelector('.b').classList.add('deleted-text');
    }
    d.querySelector('.u').textContent = m.username; 
    if (m.is_premium) {
      const crown = document.createElement('span'); crown.className = 'premium-crown'; crown.textContent = '👑';
      d.querySelector('.u').appendChild(crown);
    }
    d.querySelector('.t').textContent = fmt(m.created_at);
    
    if (mine && !m.deleted) {
      d.innerHTML += '<span class="receipt">✓</span>';
      const acts = document.createElement('span'); acts.className = 'actions';
      acts.innerHTML = `<button onclick="delMsg(${m.id})" style="background:none;border:none;cursor:pointer;">🗑️</button>`;
      d.appendChild(acts);
    }
  }
  return d;
}

async function addMsg(m) {
  if (m.encrypted && m.text && !m.deleted) {
    const key = await getRoomKey(m.roomId);
    m.text = key ? (await decryptText(key, m.iv, m.text).catch(() => '[ошибка]')) : '[нет ключа]';
  }
  const node = buildMsg(m);
  messagesEl.appendChild(node);
  
  if (m.attachment && !m.isGift) {
    const key = await getRoomKey(m.roomId);
    try {
      const res = await fetch('/api/files/' + m.attachment.id, { headers: authHdr });
      let buf = await res.arrayBuffer();
      if (m.attachment.iv && key) buf = await crypto.subtle.decrypt({ name: 'AES-GCM', iv: b64d(m.attachment.iv) }, key, buf);
      const url = URL.createObjectURL(new Blob([buf], { type: m.attachment.type }));
      const cont = node.querySelector('#media-' + m.id);
      if (m.media_type === 'voice') cont.innerHTML = `<audio controls src="${url}" style="width: 220px;"></audio>`;
      else if (m.media_type === 'video_note') cont.innerHTML = `<video class="video-note" src="${url}" playsinline onclick="this.paused ? this.play() : this.pause()"></video>`;
      else if (m.attachment.type.startsWith('image/')) cont.innerHTML = `<img class="att" src="${url}">`;
      else cont.innerHTML = `<a class="file" href="${url}" download="${m.attachment.name}">📄 ${m.attachment.name}</a>`;
    } catch { 
      const c = node.querySelector('#media-' + m.id); if(c) c.innerHTML = '<i>[файл недоступен]</i>'; 
    }
  }
  messagesEl.scrollTop = messagesEl.scrollHeight;
  refreshReceipts();
}

window.delMsg = (id) => { if(confirm('Удалить?')) socket.emit('message:delete', { messageId: id }); };

function showStars() {
  const box = document.createElement('div'); box.className = 'tg-modal';
  box.innerHTML = `<div class="tg-icon" style="color:#fbbf24;">⭐</div><div class="tg-title">Звёзды Telegram</div><div class="tg-desc">Используй их для покупки подарков друзьям!</div><div class="tg-balance-box"><div class="tg-balance-val"><span style="color:#fbbf24;">⭐</span> ${$('#myBalance').textContent}</div><div style="color:#8b9eb0; font-size: 13px; margin-top:5px;">Ваш баланс</div></div><button class="tg-btn" onclick="buyItem('stars', this)">Купить звёзды</button>`;
  openModal(box);
}
function showGrams() {
  const box = document.createElement('div'); box.className = 'tg-modal';
  box.innerHTML = `<div class="tg-icon" style="color:#2ea6ff;">💎</div><div class="tg-title">Заработанные GRAM</div><div class="tg-balance-box"><div class="tg-balance-val"><span style="color:#2ea6ff;">💎</span> ${userStatus.grams}</div><div style="color:#8b9eb0; font-size: 13px; margin-top:5px;">Ваш баланс</div></div><button class="tg-btn" onclick="buyItem('grams', this)">Пополнить через Fragment</button>`;
  openModal(box);
}
function showPremium() {
  const box = document.createElement('div'); box.className = 'tg-modal';
  box.innerHTML = `<div class="tg-icon" style="color:#8b5cf6;">🌟</div><div class="tg-title">Telegram Premium</div><div class="tg-desc">Больше свободы и десятки эксклюзивных функций.</div><div class="tg-balance-box" style="text-align:left; padding: 15px;"><div class="tg-feature"><div class="tg-feature-icon" style="background:#8b5cf6;">👑</div><div class="tg-feature-text"><b>Корона в чате</b><span>Покажи свой статус</span></div></div></div><button class="tg-btn tg-btn-premium" onclick="buyItem('premium', this)">${userStatus.is_premium ? 'Уже подключено' : 'Подключить за 1 990 ₽ в год'}</button>`;
  openModal(box);
}
function showBusiness() {
  const box = document.createElement('div'); box.className = 'tg-modal';
  box.innerHTML = `<div class="tg-icon" style="color:#a855f7;">💼</div><div class="tg-title">Telegram для бизнеса</div><div class="tg-desc">Дополнительные функции для бизнес-профиля.</div><button class="tg-btn tg-btn-premium" onclick="buyItem('business', this)">${userStatus.is_business ? 'Уже подключено' : 'Подключить за 1 990 ₽ в год'}</button>`;
  openModal(box);
}
async function buyItem(type, btn) {
  if (btn.textContent.includes('Уже подключено')) return;
  btn.textContent = 'Обработка...';
  const res = await fetch('/api/buy/' + type, { method: 'POST', headers: authHdr }).then(r => r.json());
  if (res.ok) {
    await loadStatus();
    if (type === 'stars') showStars(); if (type === 'grams') showGrams();
    if (type === 'premium') showPremium(); if (type === 'business') showBusiness();
  }
}

const GIFTS = [
  { name: 'Сердечко', emoji: '❤️', price: 15 }, { name: 'Подарок', emoji: '🎁', price: 25 }, { name: 'Роза', emoji: '🌹', price: 25 }, { name: 'Ракета', emoji: '🚀', price: 50 }, { name: 'Огонь', emoji: '🔥', price: 50 }, { name: 'Мишка', emoji: '🧸', price: 100 }, { name: 'Бриллиант', emoji: '💎', price: 100 }, { name: 'Кольцо', emoji: '💍', price: 100 }, { name: 'Тортик', emoji: '🎂', price: 150 }, { name: 'Кубок', emoji: '🏆', price: 200 }, { name: 'Букет', emoji: '💐', price: 200 }, { name: 'Гитара', emoji: '🎸', price: 250 }, { name: 'Шампанское', emoji: '🍾', price: 300 }, { name: 'Молния', emoji: '⚡', price: 300 }, { name: 'Тачка', emoji: '🏎️', price: 500, premium: true }, { name: 'Самолет', emoji: '✈️', price: 500, premium: true }, { name: 'Замок', emoji: '🏰', price: 777, premium: true }, { name: 'Корона', emoji: '👑', price: 1000, premium: true }, { name: 'Планета', emoji: '🪐', price: 1000, premium: true }, { name: 'Единорог', emoji: '🦄', price: 1500, premium: true }, { name: 'Сокровище', emoji: '💰', price: 2000, premium: true }
];
$('#giftBtn').onclick = () => {
  if (!currentRoom) return;
  const box = document.createElement('div'); box.innerHTML = '<b>Магазин подарков</b>';
  const grid = document.createElement('div'); grid.className = 'gift-grid';
  GIFTS.forEach(g => {
    const el = document.createElement('div'); el.className = 'gift-item' + (g.premium ? ' premium' : '');
    el.innerHTML = `<span class="g-emoji">${g.emoji}</span><div class="g-name">${g.name}</div><div class="g-price">⭐ ${g.price}</div>`;
    el.onclick = () => {
      socket.emit('send_gift', { roomId: currentRoom, gift: g }, (res) => {
        if (res.error) return alert(res.error); $('#myBalance').textContent = res.newBalance; $('#modal').classList.remove('open');
      });
    };
    grid.appendChild(el);
  });
  box.appendChild(grid); openModal(box);
};

let voiceRecorder, voiceChunks = [];
$('#voiceBtn').onclick = async () => {
  if (voiceRecorder && voiceRecorder.state === 'recording') { voiceRecorder.stop(); return; }
  try {
    const stream = await navigator.mediaDevices.getUserMedia({ audio: true });
    voiceRecorder = new MediaRecorder(stream); voiceChunks = [];
    voiceRecorder.ondataavailable = e => voiceChunks.push(e.data);
    voiceRecorder.onstop = async () => {
      $('#voiceBtn').classList.remove('recording'); stream.getTracks().forEach(t => t.stop());
      const blob = new Blob(voiceChunks, { type: 'audio/webm' }); await sendMedia(blob, 'voice.webm', 'audio/webm', 'voice');
    };
    voiceRecorder.start(); $('#voiceBtn').classList.add('recording'); statusEl.textContent = 'Идет запись голоса... Нажмите еще раз, чтобы отправить.';
  } catch (e) { alert('Нет доступа к микрофону!'); }
};

let videoStream, videoRecorder, videoChunks = [];
$('#videoBtn').onclick = async () => {
  try {
    videoStream = await navigator.mediaDevices.getUserMedia({ video: { facingMode: 'user' }, audio: true });
    $('#videoPreview').srcObject = videoStream; $('#videoPreviewContainer').style.display = 'flex';
    $('#btnRecordVideo').style.display = 'block'; $('#btnRecordVideo').textContent = 'Записать'; $('#btnRecordVideo').style.background = '#fff'; $('#btnRecordVideo').style.color = '#000';
    $('#btnRecordVideo').onclick = () => {
      if (videoRecorder && videoRecorder.state === 'recording') { videoRecorder.stop(); }
      else {
        videoChunks = []; videoRecorder = new MediaRecorder(videoStream, { mimeType: 'video/webm' });
        videoRecorder.ondataavailable = e => videoChunks.push(e.data);
        videoRecorder.onstop = async () => {
          $('#videoPreviewContainer').style.display = 'none'; videoStream.getTracks().forEach(t => t.stop());
          const blob = new Blob(videoChunks, { type: 'video/webm' }); await sendMedia(blob, 'video.webm', 'video/webm', 'video_note');
        };
        videoRecorder.start(); $('#btnRecordVideo').textContent = 'Стоп (Отправить)'; $('#btnRecordVideo').style.background = '#e53e3e'; $('#btnRecordVideo').style.color = '#fff';
      }
    };
  } catch (e) { alert('Нет доступа к камере!'); }
};
$('#btnCancelVideo').onclick = () => {
  if (videoStream) videoStream.getTracks().forEach(t => t.stop());
  if (videoRecorder && videoRecorder.state === 'recording') videoRecorder.stop();
  $('#videoPreviewContainer').style.display = 'none';
};

async function sendMedia(blob, filename, mimeType, mediaType) {
  if (!currentRoom) return; statusEl.textContent = 'Отправка...';
  const key = await getRoomKey(currentRoom); let toUp = blob, iv = null;
  if (key) { iv = b64e(crypto.getRandomValues(new Uint8Array(12))); const buf = await blob.arrayBuffer(); toUp = new Blob([await crypto.subtle.encrypt({ name: 'AES-GCM', iv: b64d(iv) }, key, buf)]); }
  const form = new FormData(); form.append('file', toUp, filename);
  const res = await fetch('/api/upload', { method: 'POST', headers: authHdr, body: form }).then(r => r.json());
  if (res.error) { alert(res.error); statusEl.textContent = ''; return; }
  socket.emit('message', { roomId: currentRoom, text: '', encrypted: !!key, media_type: mediaType, attachment: { id: res.fileId, name: filename, type: mimeType, size: blob.size, iv } });
  statusEl.textContent = '';
}

async function loadAll() {
  const [dialogs, rooms] = await Promise.all([ fetch('/api/dialogs', { headers: authHdr }).then(r => r.json()), fetch('/api/rooms', { headers: authHdr }).then(r => r.json()) ]);
  roomsMeta.clear(); dialogsMap.clear();
  const dEl = $('#dialogsList'), rEl = $('#roomsList'), cEl = $('#channelsList');
  dEl.innerHTML = ''; rEl.innerHTML = ''; cEl.innerHTML = '';
  const makeRow = (roomId, label, item, otherId, isBot, type, is_premium) => {
    roomsMeta.set(roomId, { label, type, is_admin: item.is_admin });
    const el = document.createElement('div'); el.className = 'room'; el.dataset.id = roomId;
    if (otherId) el.dataset.userId = otherId;
    let icon = ''; if (type === 'channel') icon = '📢 '; if (type === 'group') icon = '👥 '; if (isBot) icon = '🤖 '; if (is_premium) icon += '👑 ';
    el.innerHTML = `<span class="dot ${otherId && onlineSet.has(otherId) ? 'online' : ''}"></span><span class="name">${icon}${label}</span><span class="badge">${item.unread > 0 ? item.unread : ''}</span>`;
    el.onclick = () => { switchRoom(roomId); if(window.innerWidth < 600) $('#sidebar').style.display = 'none'; };
    if (Number(currentRoom) === roomId) el.classList.add('active');
    return el;
  };
  for (const d of dialogs) { dialogsMap.set(d.roomId, d); const label = d.otherId === myId ? 'Избранное' : d.otherName; dEl.appendChild(makeRow(d.roomId, label, d, d.otherId, d.is_bot, 'direct', d.is_premium)); }
  for (const r of rooms) { if (r.type === 'group') rEl.appendChild(makeRow(r.id, r.name, r, null, false, 'group')); if (r.type === 'channel') cEl.appendChild(makeRow(r.id, r.name, r, null, false, 'channel')); }
  if (!currentRoom) { const first = dialogs[0]?.roomId ?? rooms[0]?.id; if (first) switchRoom(first); }
}

async function switchRoom(roomId) {
  currentRoom = Number(roomId);
  const meta = roomsMeta.get(currentRoom);
  roomNameEl.textContent = meta ? meta.label : '—';
  document.querySelectorAll('.room').forEach(el => el.classList.toggle('active', Number(el.dataset.id) === currentRoom));
  socket.emit('join', currentRoom); messagesEl.innerHTML = '';
  const canWrite = meta.type !== 'channel' || meta.is_admin;
  $('#composer').style.display = canWrite ? 'flex' : 'none';
  const msgs = await fetch('/api/messages?roomId=' + currentRoom).then(r => r.json());
  for (const m of msgs) await addMsg(m);
  socket.emit('read', { roomId: currentRoom });
  document.querySelector(`.room[data-id="${currentRoom}"] .badge`).textContent = '';
}

$('#send').onclick = async () => {
  const t = textEl.value.trim(); if (!t || !currentRoom) return;
  const key = await getRoomKey(currentRoom); let payload = { roomId: currentRoom, text: t };
  if (key) { const enc = await encryptText(key, t); payload.text = enc.ct; payload.iv = enc.iv; payload.encrypted = true; }
  socket.emit('message', payload, (res) => { if (res && res.error) alert(res.error); }); textEl.value = '';
};
textEl.addEventListener('keydown', e => { if (e.key === 'Enter') $('#send').click(); });

$('#attach').onclick = () => $('#file').click();
$('#file').onchange = async (e) => {
  const file = e.target.files[0]; if (!file || !currentRoom) return;
  statusEl.textContent = 'Загрузка...';
  const buf = await file.arrayBuffer(); const key = await getRoomKey(currentRoom); let toUp, iv = null;
  if (key) { iv = b64e(crypto.getRandomValues(new Uint8Array(12))); toUp = new Blob([await crypto.subtle.encrypt({ name: 'AES-GCM', iv: b64d(iv) }, key, buf)]); } else toUp = file;
  const form = new FormData(); form.append('file', toUp);
  const res = await fetch('/api/upload', { method: 'POST', headers: authHdr, body: form }).then(r => r.json());
  socket.emit('message', { roomId: currentRoom, text: '', encrypted: !!key, attachment: { id: res.fileId, name: file.name, type: file.type, size: file.size, iv } });
  statusEl.textContent = ''; e.target.value = '';
};

socket.on('message', async (m) => { if (m.roomId === currentRoom) { await addMsg(m); socket.emit('read', { roomId: currentRoom }); } });
socket.on('message:deleted', ({ id, roomId }) => {
  if (roomId === currentRoom) { const n = document.querySelector(`.msg[data-id="${id}"] .b`); if (n) { n.textContent = 'сообщение удалено'; n.classList.add('deleted-text'); } }
});
socket.on('room:updated', () => loadAll());
socket.on('read:update', ({ roomId, userId, lastReadId }) => { peerReads.set(`${roomId}:${userId}`, lastReadId); if (roomId === currentRoom) refreshReceipts(); });
socket.on('online:list', ids => { onlineSet = new Set(ids); loadAll(); });
socket.on('presence', ({ userId, online }) => { online ? onlineSet.add(userId) : onlineSet.delete(userId); loadAll(); });

function openModal(content) { $('#modalBox').innerHTML = ''; $('#modalBox').appendChild(content); $('#modal').classList.add('open'); }
$('#modal').onclick = e => { if (e.target.id === 'modal') e.currentTarget.classList.remove('open'); };

const createRoomPrompt = (type) => {
  const box = document.createElement('div'); box.innerHTML = `<b>Новый ${type === 'channel' ? 'канал' : 'группа'}</b><br><br>`;
  const name = document.createElement('input'); name.placeholder = 'Название';
  const btn = document.createElement('button'); btn.className = 'btn'; btn.textContent = 'Создать';
  btn.onclick = async () => {
    const res = await fetch('/api/create-room', { method: 'POST', headers: { 'Content-Type': 'application/json', ...authHdr }, body: JSON.stringify({ name: name.value, type }) }).then(r => r.json());
    if (res.error) return alert(res.error); $('#modal').classList.remove('open'); await loadAll(); switchRoom(res.roomId);
  };
  box.appendChild(name); box.appendChild(btn); openModal(box);
};

$('#menuBtn').onclick = () => {
  const s = $('#sidebar'); s.style.display = s.style.display === 'block' ? 'none' : 'block';
  if (window.innerWidth < 600) { s.style.position = 'absolute'; s.style.height = '100%'; s.style.zIndex = '100'; }
};

async function openSavedMessages() {
  const res = await fetch('/api/dialogs', { method: 'POST', headers: { 'Content-Type': 'application/json', ...authHdr }, body: JSON.stringify({ userId: myId }) }).then(r => r.json());
  await loadAll(); switchRoom(res.roomId);
}

loadMyPrivateKey().then(loadAll);
</script>
</body>
</html>
