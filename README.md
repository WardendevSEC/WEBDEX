[Qwen_html_20261211_9o0t7pspw.html](https://github.com/user-attachments/files/36201922/Qwen_html_20261211_9o0t7pspw.html)
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<title>WEBDEX AI</title>
<style>
  :root {
    --bg: #f5f5f0;
    --sidebar-bg: #e8e8e3;
    --text: #2c2c2c;
    --border: #b8b8b0;
    --accent: #3a3a3a;
    --accent-text: #fafaf7;
    --input-bg: #fafaf7;
    --user-bubble: #e8e8e3;
    --scrollbar: #b8b8b0;
    --scrollbar-track: #f5f5f0;
    --label: #5a5a52;
    --link: #4a4a42;
    --empty: #8a8a82;
    --modal-bg: #f5f5f0;
    --modal-overlay: rgba(0,0,0,0.4);
    --base-font-size: 17px;
    --thought-bg: #f0f0eb;
    --thought-border: #d0d0c8;
  }
  body.dark-theme {
    --bg: #141414;
    --sidebar-bg: #0a0a0a;
    --text: #e0e0e0;
    --border: #2a2a2a;
    --accent: #e0e0e0;
    --accent-text: #141414;
    --input-bg: #1a1a1a;
    --user-bubble: #1f1f1f;
    --scrollbar: #2a2a2a;
    --scrollbar-track: #141414;
    --label: #a0a098;
    --link: #c0c0b8;
    --empty: #6a6a62;
    --modal-bg: #1a1a1a;
    --modal-overlay: rgba(0,0,0,0.7);
    --thought-bg: #1a1a1a;
    --thought-border: #2a2a2a;
  }

  * { box-sizing: border-box; margin: 0; padding: 0; }
  html, body { 
    height: 100%; 
    font-family: 'Times New Roman', Times, serif; 
    background: var(--bg); 
    color: var(--text); 
    font-size: var(--base-font-size);
    transition: background 0.3s, color 0.3s;
  }
  body { display: flex; }

  .sidebar {
    width: 260px;
    background: var(--sidebar-bg);
    border-right: 1px solid var(--border);
    display: flex;
    flex-direction: column;
  }
  .sidebar-header {
    padding: 20px;
    border-bottom: 1px solid var(--border);
    font-weight: bold;
    font-size: 18px;
    letter-spacing: 1px;
    color: var(--text);
  }
  .new-chat {
    margin: 15px;
    padding: 12px;
    background: var(--input-bg);
    color: var(--text);
    border: 1px solid var(--border);
    font-family: inherit;
    font-size: 14px;
    cursor: pointer;
  }
  .new-chat:hover { opacity: 0.8; }
  .chat-list { flex: 1; overflow-y: auto; padding: 10px; }
  .chat-item {
    padding: 10px;
    margin-bottom: 5px;
    cursor: pointer;
    border: 1px solid transparent;
    font-size: 14px;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
    color: var(--text);
  }
  .chat-item:hover { border-color: var(--border); background: var(--user-bubble); }
  .chat-item.active { border: 1px solid var(--accent); background: var(--input-bg); font-weight: bold; }
  
  .main { flex: 1; display: flex; flex-direction: column; min-width: 0; }
  .topbar {
    padding: 20px;
    border-bottom: 1px solid var(--border);
    font-size: 16px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    background: var(--input-bg);
  }
  .topbar-left { display: flex; align-items: center; gap: 20px; }
  .model-selector { display: flex; gap: 10px; }
  .model-btn {
    background: var(--input-bg);
    border: 1px solid var(--border);
    padding: 6px 12px;
    font-family: inherit;
    font-size: 12px;
    cursor: pointer;
    color: var(--text);
  }
  .model-btn:hover { opacity: 0.8; }
  .model-btn.active { background: var(--accent); color: var(--accent-text); border-color: var(--accent); }
  
  .topbar-right { display: flex; gap: 10px; }
  .topbar-btn {
    background: var(--input-bg);
    border: 1px solid var(--border);
    padding: 6px 15px;
    font-family: inherit;
    font-size: 13px;
    cursor: pointer;
    color: var(--text);
  }
  .topbar-btn:hover { opacity: 0.8; }

  .messages { flex: 1; overflow-y: auto; padding: 30px; background: var(--bg); }
  .msg {
    max-width: 900px;
    margin: 0 auto 30px auto;
    line-height: 1.6;
    font-size: var(--base-font-size);
  }
  .msg.user { text-align: right; }
  .msg.user .bubble {
    display: inline-block;
    padding: 12px 18px;
    border: 1px solid var(--border);
    background: var(--user-bubble);
    color: var(--text);
  }
  .msg.bot .label {
    font-size: 13px;
    font-weight: bold;
    margin-bottom: 10px;
    color: var(--label);
    letter-spacing: 1px;
  }
  .msg.bot .body { white-space: pre-wrap; word-wrap: break-word; color: var(--text); }
  
  .cursor {
    display: inline-block;
    width: 8px;
    height: 16px;
    background: var(--accent);
    vertical-align: middle;
    animation: blink 1s steps(2) infinite;
    margin-left: 2px;
  }
  @keyframes blink { 50% { opacity: 0; } }

  .sources {
    margin-top: 20px;
    padding-top: 15px;
    border-top: 1px dashed var(--border);
    font-size: 14px;
  }
  .sources .s-title { font-weight: bold; margin-bottom: 10px; color: var(--label); }
  .sources a {
    display: block;
    color: var(--link);
    text-decoration: underline;
    padding: 4px 0;
  }
  .sources a:hover { background: var(--user-bubble); text-decoration: none; }

  /* === КНОПКИ ДЕЙСТВИЙ (КОПИРОВАТЬ, ЛАЙК, ДИЗЛАЙК) === */
  .actions {
    display: flex;
    gap: 8px;
    margin-top: 12px;
    padding-top: 10px;
    border-top: 1px solid var(--border);
  }
  .action-btn {
    background: var(--input-bg);
    border: 1px solid var(--border);
    color: var(--text);
    padding: 6px 12px;
    font-family: inherit;
    font-size: 13px;
    cursor: pointer;
    display: flex;
    align-items: center;
    gap: 6px;
    transition: all 0.2s;
  }
  .action-btn:hover {
    background: var(--user-bubble);
    border-color: var(--accent);
  }
  .action-btn.active {
    background: var(--accent);
    color: var(--accent-text);
    border-color: var(--accent);
  }
  .action-btn.copied {
    background: #4a7a4a;
    color: #fff;
    border-color: #4a7a4a;
  }

  .input-area { border-top: 1px solid var(--border); padding: 20px; background: var(--input-bg); }
  .input-wrap { max-width: 900px; margin: 0 auto; display: flex; gap: 10px; }
  .input-wrap input {
    flex: 1;
    background: var(--input-bg);
    border: 1px solid var(--border);
    color: var(--text);
    padding: 15px;
    font-family: inherit;
    font-size: 16px;
    outline: none;
  }
  .input-wrap input:focus { border-color: var(--accent); }
  .input-wrap button {
    background: var(--accent);
    color: var(--accent-text);
    border: 1px solid var(--accent);
    padding: 0 25px;
    font-family: inherit;
    font-size: 14px;
    cursor: pointer;
  }
  .input-wrap button:hover { opacity: 0.85; }
  .input-wrap button:disabled { opacity: 0.4; cursor: not-allowed; }

  .empty {
    text-align: center;
    color: var(--empty);
    margin-top: 100px;
    font-size: 18px;
    font-style: italic;
  }

  ::-webkit-scrollbar { width: 10px; }
  ::-webkit-scrollbar-track { background: var(--scrollbar-track); }
  ::-webkit-scrollbar-thumb { background: var(--scrollbar); }

  /* === АНИМАЦИЯ РАЗДУМЫВАНИЯ === */
  .thinking-indicator {
    display: flex;
    align-items: center;
    gap: 20px;
    padding: 15px 0;
    animation: fadeIn 0.4s ease-out;
  }
  @keyframes fadeIn {
    from { opacity: 0; transform: translateY(5px); }
    to { opacity: 1; transform: translateY(0); }
  }

  .thinking-stage {
    position: relative;
    width: 50px;
    height: 50px;
    display: flex;
    align-items: center;
    justify-content: center;
    perspective: 400px;
  }

  .thinking-symbol {
    font-size: 34px;
    color: var(--accent);
    display: inline-block;
    animation: flip3d 2.4s cubic-bezier(0.4, 0, 0.2, 1) infinite;
    transform-style: preserve-3d;
  }
  @keyframes flip3d {
    0%   { transform: rotateY(0deg) scale(1); opacity: 1; }
    20%  { transform: rotateY(90deg) scale(0.85); opacity: 0.4; }
    40%  { transform: rotateY(180deg) scale(1); opacity: 1; }
    60%  { transform: rotateY(270deg) scale(0.85); opacity: 0.4; }
    80%  { transform: rotateY(360deg) scale(1); opacity: 1; }
    100% { transform: rotateY(360deg) scale(1); opacity: 1; }
  }

  .spark {
    position: absolute;
    font-size: 12px;
    color: var(--accent);
    opacity: 0;
    pointer-events: none;
    top: 50%;
    left: 50%;
    margin: -6px 0 0 -6px;
  }
  .spark-1 { animation: sparkUpRight 2.4s ease-out infinite; }
  .spark-2 { animation: sparkUpLeft 2.4s ease-out infinite; animation-delay: 0.6s; }
  .spark-3 { animation: sparkDownRight 2.4s ease-out infinite; animation-delay: 1.2s; }
  .spark-4 { animation: sparkDownLeft 2.4s ease-out infinite; animation-delay: 1.8s; }

  @keyframes sparkUpRight {
    0%   { transform: translate(0, 0) scale(0); opacity: 0; }
    15%  { opacity: 1; transform: translate(10px, -10px) scale(1); }
    100% { transform: translate(35px, -35px) scale(0); opacity: 0; }
  }
  @keyframes sparkUpLeft {
    0%   { transform: translate(0, 0) scale(0); opacity: 0; }
    15%  { opacity: 1; transform: translate(-10px, -10px) scale(1); }
    100% { transform: translate(-35px, -35px) scale(0); opacity: 0; }
  }
  @keyframes sparkDownRight {
    0%   { transform: translate(0, 0) scale(0); opacity: 0; }
    15%  { opacity: 1; transform: translate(10px, 10px) scale(1); }
    100% { transform: translate(35px, 35px) scale(0); opacity: 0; }
  }
  @keyframes sparkDownLeft {
    0%   { transform: translate(0, 0) scale(0); opacity: 0; }
    15%  { opacity: 1; transform: translate(-10px, 10px) scale(1); }
    100% { transform: translate(-35px, 35px) scale(0); opacity: 0; }
  }

  .thinking-text {
    font-size: 15px;
    color: var(--label);
    font-style: italic;
    letter-spacing: 1px;
  }

  .thinking-dots::after {
    content: '';
    display: inline-block;
    width: 20px;
    text-align: left;
    animation: dots 1.5s steps(4, end) infinite;
  }
  @keyframes dots {
    0%   { content: ''; }
    25%  { content: '.'; }
    50%  { content: '..'; }
    75%  { content: '...'; }
    100% { content: ''; }
  }

  /* === ПОТОК МЫСЛЕЙ === */
  .thoughts-container {
    margin-top: 15px;
    padding: 15px;
    background: var(--thought-bg);
    border: 1px solid var(--thought-border);
    border-radius: 2px;
    max-height: 200px;
    overflow-y: auto;
  }
  .thoughts-title {
    font-size: 11px;
    font-weight: bold;
    text-transform: uppercase;
    letter-spacing: 2px;
    color: var(--label);
    margin-bottom: 10px;
  }
  .thought-item {
    font-size: 13px;
    color: var(--text);
    padding: 6px 0;
    border-bottom: 1px dashed var(--border);
    opacity: 0;
    animation: thoughtAppear 0.4s ease-out forwards;
    font-style: italic;
  }
  .thought-item:last-child { border-bottom: none; }
  .thought-item::before {
    content: '→ ';
    color: var(--label);
  }
  @keyframes thoughtAppear {
    from { opacity: 0; transform: translateX(-10px); }
    to { opacity: 1; transform: translateX(0); }
  }

  /* === МОДАЛЬНОЕ ОКНО НАСТРОЕК === */
  .modal-overlay {
    display: none;
    position: fixed;
    top: 0; left: 0; right: 0; bottom: 0;
    background: var(--modal-overlay);
    z-index: 1000;
    justify-content: center;
    align-items: center;
    padding: 20px;
  }
  .modal-overlay.active { display: flex; }
  .modal {
    background: var(--modal-bg);
    border: 1px solid var(--border);
    width: 100%;
    max-width: 560px;
    max-height: 85vh;
    overflow-y: auto;
    padding: 30px;
    position: relative;
  }
  .modal-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 25px;
    padding-bottom: 15px;
    border-bottom: 1px solid var(--border);
  }
  .modal-title { font-size: 22px; font-weight: bold; letter-spacing: 1px; }
  .modal-close {
    background: none;
    border: none;
    font-size: 24px;
    cursor: pointer;
    color: var(--text);
    font-family: inherit;
    line-height: 1;
  }
  .modal-close:hover { opacity: 0.6; }

  .settings-section { margin-bottom: 25px; }
  .settings-section-title {
    font-size: 14px;
    font-weight: bold;
    text-transform: uppercase;
    letter-spacing: 2px;
    color: var(--label);
    margin-bottom: 12px;
  }
  .settings-row {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 10px 0;
    border-bottom: 1px solid var(--border);
  }
  .settings-row:last-child { border-bottom: none; }
  .settings-label { font-size: 15px; }
  .settings-controls { display: flex; gap: 8px; align-items: center; }

  .size-btn {
    background: var(--input-bg);
    border: 1px solid var(--border);
    color: var(--text);
    padding: 6px 12px;
    cursor: pointer;
    font-family: inherit;
    font-size: 13px;
  }
  .size-btn:hover { opacity: 0.8; }
  .size-btn.active { background: var(--accent); color: var(--accent-text); border-color: var(--accent); }

  .theme-toggle { display: flex; gap: 5px; }
  .theme-btn {
    background: var(--input-bg);
    border: 1px solid var(--border);
    color: var(--text);
    padding: 6px 14px;
    cursor: pointer;
    font-family: inherit;
    font-size: 13px;
  }
  .theme-btn.active { background: var(--accent); color: var(--accent-text); border-color: var(--accent); }

  .chat-manage-list {
    max-height: 200px;
    overflow-y: auto;
    border: 1px solid var(--border);
    padding: 8px;
  }
  .chat-manage-item {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 8px;
    border-bottom: 1px solid var(--border);
    font-size: 14px;
  }
  .chat-manage-item:last-child { border-bottom: none; }
  .chat-manage-title {
    flex: 1;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
    margin-right: 10px;
  }
  .chat-manage-del {
    background: none;
    border: 1px solid var(--border);
    color: var(--text);
    cursor: pointer;
    padding: 4px 10px;
    font-family: inherit;
    font-size: 12px;
  }
  .chat-manage-del:hover { background: var(--accent); color: var(--accent-text); }
  .no-chats { text-align: center; color: var(--empty); padding: 20px; font-style: italic; }

  .censorship-box { border: 1px solid var(--border); padding: 15px; margin-top: 10px; }
  .censorship-status { font-size: 14px; margin-bottom: 10px; display: flex; align-items: center; gap: 8px; }
  .status-dot { width: 10px; height: 10px; border-radius: 50%; background: #4a7a4a; }
  .status-dot.off { background: #a04040; }
  .rules-text {
    font-size: 13px;
    line-height: 1.5;
    padding: 12px;
    background: var(--input-bg);
    border: 1px solid var(--border);
    max-height: 120px;
    overflow-y: auto;
    margin: 10px 0;
    color: var(--label);
  }
  .checkbox-row { display: flex; align-items: center; gap: 10px; margin: 12px 0; font-size: 14px; }
  .checkbox-row input[type="checkbox"] { width: 18px; height: 18px; cursor: pointer; accent-color: var(--accent); }
  .censorship-btn {
    background: var(--accent);
    color: var(--accent-text);
    border: 1px solid var(--accent);
    padding: 10px 20px;
    font-family: inherit;
    font-size: 14px;
    cursor: pointer;
    width: 100%;
  }
  .censorship-btn:hover { opacity: 0.85; }
  .censorship-btn.danger { background: #a04040; border-color: #a04040; }
</style>
</head>
<body>

<aside class="sidebar">
  <div class="sidebar-header">WEBDEX AI</div>
  <button class="new-chat" id="newChatBtn">+ Новый чат</button>
  <div class="chat-list" id="chatList"></div>
</aside>

<main class="main">
  <div class="topbar">
    <div class="topbar-left">
      <span>WEBDEX AI</span>
      <div class="model-selector">
        <button class="model-btn active" data-model="1.1">1.1</button>
        <button class="model-btn" data-model="1.2">1.2</button>
        <button class="model-btn" data-model="1.3">1.3</button>
      </div>
    </div>
    <div class="topbar-right">
      <button class="topbar-btn" id="agendaBtn">Повестка дня</button>
      <button class="topbar-btn" id="settingsBtn">⚙ Настройки</button>
    </div>
  </div>
  <div class="messages" id="messages"></div>
  <div class="input-area">
    <div class="input-wrap">
      <input type="text" id="queryInput" placeholder="Задайте вопрос или просто поговорите..." autocomplete="off">
      <button id="sendBtn">Отправить</button>
    </div>
  </div>
</main>

<div class="modal-overlay" id="settingsModal">
  <div class="modal">
    <div class="modal-header">
      <div class="modal-title">Настройки</div>
      <button class="modal-close" id="closeModal">×</button>
    </div>

    <div class="settings-section">
      <div class="settings-section-title">Внешний вид</div>
      <div class="settings-row">
        <div class="settings-label">Тема оформления</div>
        <div class="theme-toggle">
          <button class="theme-btn active" data-theme="light">Светлая</button>
          <button class="theme-btn" data-theme="dark">Тёмная</button>
        </div>
      </div>
      <div class="settings-row">
        <div class="settings-label">Размер текста</div>
        <div class="settings-controls">
          <button class="size-btn" data-size="14">S</button>
          <button class="size-btn active" data-size="17">M</button>
          <button class="size-btn" data-size="20">L</button>
        </div>
      </div>
    </div>

    <div class="settings-section">
      <div class="settings-section-title">Управление чатами</div>
      <div class="chat-manage-list" id="chatManageList"></div>
    </div>

    <div class="settings-section">
      <div class="settings-section-title">Безопасность</div>
      <div class="censorship-box">
        <div class="censorship-status">
          <span class="status-dot" id="censorDot"></span>
          <span id="censorStatusText">Цензура: ВКЛЮЧЕНА</span>
        </div>
        <div class="rules-text">
          <b>Правила пользования системой WEBDEX AI</b><br><br>
          1. Я подтверждаю, что мне исполнилось 18 лет.<br>
          2. Я понимаю, что отключение цензуры может привести к отображению контента 18+, политического, экстремистского характера и ненормативной лексики.<br>
          3. Я несу полную ответственность за использование системы и её результатов.<br>
          4. Я обязуюсь не использовать систему для причинения вреда третьим лицам.<br>
          5. Я понимаю, что разработчик не несёт ответственности за содержание, найденное через поиск.<br><br>
          Нажимая кнопку ниже, я принимаю данные правила.
        </div>
        <label class="checkbox-row">
          <input type="checkbox" id="acceptRules">
          <span>Я прочитал(а) и принимаю правила пользования</span>
        </label>
        <button class="censorship-btn" id="toggleCensorBtn">Отключить цензуру</button>
      </div>
    </div>
  </div>
</div>

<script>
const STORAGE_KEY = 'webdex_chats_v1';
const CACHE_KEY = 'webdex_cache_v1';
const SETTINGS_KEY = 'webdex_settings_v1';
const REACTIONS_KEY = 'webdex_reactions_v1';
let chats = JSON.parse(localStorage.getItem(STORAGE_KEY) || '[]');
let cache = JSON.parse(localStorage.getItem(CACHE_KEY) || '{}');
let reactions = JSON.parse(localStorage.getItem(REACTIONS_KEY) || '{}');
let currentChatId = null;
let currentModel = '1.1';
let settings = JSON.parse(localStorage.getItem(SETTINGS_KEY) || '{"theme":"light","fontSize":17,"censorship":true}');

const $messages = document.getElementById('messages');
const $chatList = document.getElementById('chatList');
const $input = document.getElementById('queryInput');
const $sendBtn = document.getElementById('sendBtn');
const $newChatBtn = document.getElementById('newChatBtn');
const $agendaBtn = document.getElementById('agendaBtn');
const $settingsBtn = document.getElementById('settingsBtn');
const $modelBtns = document.querySelectorAll('.model-btn');

function applySettings() {
  if (settings.theme === 'dark') document.body.classList.add('dark-theme');
  else document.body.classList.remove('dark-theme');
  document.documentElement.style.setProperty('--base-font-size', settings.fontSize + 'px');
  document.querySelectorAll('.theme-btn').forEach(b => b.classList.toggle('active', b.dataset.theme === settings.theme));
  document.querySelectorAll('.size-btn').forEach(b => b.classList.toggle('active', parseInt(b.dataset.size) === settings.fontSize));
  updateCensorshipUI();
}

function saveSettings() { localStorage.setItem(SETTINGS_KEY, JSON.stringify(settings)); }

document.querySelectorAll('.theme-btn').forEach(btn => {
  btn.addEventListener('click', () => { settings.theme = btn.dataset.theme; saveSettings(); applySettings(); });
});
document.querySelectorAll('.size-btn').forEach(btn => {
  btn.addEventListener('click', () => { settings.fontSize = parseInt(btn.dataset.size); saveSettings(); applySettings(); });
});

const $modal = document.getElementById('settingsModal');
const $closeModal = document.getElementById('closeModal');
const $chatManageList = document.getElementById('chatManageList');

$settingsBtn.addEventListener('click', () => { renderChatManageList(); $modal.classList.add('active'); });
$closeModal.addEventListener('click', () => $modal.classList.remove('active'));
$modal.addEventListener('click', (e) => { if (e.target === $modal) $modal.classList.remove('active'); });

function renderChatManageList() {
  $chatManageList.innerHTML = '';
  if (chats.length === 0) {
    $chatManageList.innerHTML = '<div class="no-chats">Нет сохранённых чатов</div>';
    return;
  }
  chats.slice().reverse().forEach(c => {
    const item = document.createElement('div');
    item.className = 'chat-manage-item';
    item.innerHTML = `<span class="chat-manage-title">${escapeHtml(c.title || 'Новый чат')}</span><button class="chat-manage-del">Удалить</button>`;
    item.querySelector('.chat-manage-del').addEventListener('click', () => {
      if (confirm('Удалить этот чат?')) {
        chats = chats.filter(x => x.id !== c.id);
        if (currentChatId === c.id) {
          currentChatId = chats.length ? chats[chats.length - 1].id : null;
          if (!currentChatId) newChat();
        }
        save(); renderChatList(); renderMessages(); renderChatManageList();
      }
    });
    $chatManageList.appendChild(item);
  });
}

const $acceptRules = document.getElementById('acceptRules');
const $toggleCensorBtn = document.getElementById('toggleCensorBtn');
const $censorDot = document.getElementById('censorDot');
const $censorStatusText = document.getElementById('censorStatusText');

function updateCensorshipUI() {
  if (settings.censorship) {
    $censorDot.classList.remove('off');
    $censorStatusText.textContent = 'Цензура: ВКЛЮЧЕНА';
    $toggleCensorBtn.textContent = 'Отключить цензуру';
    $toggleCensorBtn.classList.remove('danger');
  } else {
    $censorDot.classList.add('off');
    $censorStatusText.textContent = 'Цензура: ОТКЛЮЧЕНА';
    $toggleCensorBtn.textContent = 'Включить цензуру';
    $toggleCensorBtn.classList.add('danger');
  }
}

$toggleCensorBtn.addEventListener('click', () => {
  if (settings.censorship) {
    if (!$acceptRules.checked) { alert('Сначала примите правила пользования, отметив чекбокс выше.'); return; }
    if (confirm('Вы уверены? Цензура будет отключена.')) {
      settings.censorship = false; saveSettings(); applySettings();
    }
  } else {
    settings.censorship = true; $acceptRules.checked = false; saveSettings(); applySettings();
  }
});

function uid() { return Date.now().toString(36) + Math.random().toString(36).slice(2, 7); }
function save() { localStorage.setItem(STORAGE_KEY, JSON.stringify(chats)); }
function saveCache() { localStorage.setItem(CACHE_KEY, JSON.stringify(cache)); }
function saveReactions() { localStorage.setItem(REACTIONS_KEY, JSON.stringify(reactions)); }
function currentChat() { return chats.find(c => c.id === currentChatId); }

$modelBtns.forEach(btn => {
  btn.addEventListener('click', () => {
    $modelBtns.forEach(b => b.classList.remove('active'));
    btn.classList.add('active');
    currentModel = btn.dataset.model;
  });
});

function renderChatList() {
  $chatList.innerHTML = '';
  chats.slice().reverse().forEach(c => {
    const div = document.createElement('div');
    div.className = 'chat-item' + (c.id === currentChatId ? ' active' : '');
    div.textContent = c.title || 'Новый чат';
    div.onclick = () => { currentChatId = c.id; save(); renderChatList(); renderMessages(); };
    $chatList.appendChild(div);
  });
}

function renderMessages() {
  const chat = currentChat();
  $messages.innerHTML = '';
  if (!chat || chat.messages.length === 0) {
    $messages.innerHTML = '<div class="empty">WEBDEX AI готов к работе</div>';
    return;
  }
  chat.messages.forEach(m => appendMessage(m.role, m.text, m.sources, false, m.model, m.msgId));
}

function appendMessage(role, text, sources = [], animate = false, model = null, msgId = null) {
  const div = document.createElement('div');
  div.className = 'msg ' + role;

  if (role === 'user') {
    div.innerHTML = `<div class="bubble">${escapeHtml(text)}</div>`;
  } else {
    const label = document.createElement('div');
    label.className = 'label';
    label.textContent = `— WEBDEX AI ${model || currentModel} —`;
    div.appendChild(label);

    const body = document.createElement('div');
    body.className = 'body';
    div.appendChild(body);

    if (animate) {
      typeText(body, text, () => {
        if (sources && sources.length) renderSources(div, sources);
        if (msgId) renderActions(div, msgId, text);
      });
    } else {
      body.textContent = text;
      if (sources && sources.length) renderSources(div, sources);
      if (msgId) renderActions(div, msgId, text);
    }
  }

  $messages.appendChild(div);
  $messages.scrollTop = $messages.scrollHeight;
}

function renderSources(container, sources) {
  const wrap = document.createElement('div');
  wrap.className = 'sources';
  wrap.innerHTML = '<div class="s-title">Источники:</div>';
  sources.forEach(s => {
    const a = document.createElement('a');
    a.href = s.url;
    a.target = '_blank';
    a.textContent = s.title;
    wrap.appendChild(a);
  });
  container.appendChild(wrap);
}

// === КНОПКИ ДЕЙСТВИЙ ===
function renderActions(container, msgId, text) {
  const actions = document.createElement('div');
  actions.className = 'actions';
  
  const copyBtn = document.createElement('button');
  copyBtn.className = 'action-btn';
  copyBtn.innerHTML = '📋 Копировать';
  copyBtn.onclick = () => copyText(text, copyBtn);
  
  const likeBtn = document.createElement('button');
  likeBtn.className = 'action-btn' + (reactions[msgId] === 'like' ? ' active' : '');
  likeBtn.innerHTML = '👍 ' + (reactions[msgId + '_likes'] || 0);
  likeBtn.onclick = () => toggleReaction(msgId, 'like', likeBtn, dislikeBtn);
  
  const dislikeBtn = document.createElement('button');
  dislikeBtn.className = 'action-btn' + (reactions[msgId] === 'dislike' ? ' active' : '');
  dislikeBtn.innerHTML = '👎 ' + (reactions[msgId + '_dislikes'] || 0);
  dislikeBtn.onclick = () => toggleReaction(msgId, 'dislike', dislikeBtn, likeBtn);
  
  actions.appendChild(copyBtn);
  actions.appendChild(likeBtn);
  actions.appendChild(dislikeBtn);
  container.appendChild(actions);
}

function copyText(text, btn) {
  navigator.clipboard.writeText(text).then(() => {
    btn.textContent = '✓ Скопировано';
    btn.classList.add('copied');
    setTimeout(() => {
      btn.innerHTML = '📋 Копировать';
      btn.classList.remove('copied');
    }, 2000);
  });
}

function toggleReaction(msgId, type, btn, otherBtn) {
  const current = reactions[msgId];
  const likesKey = msgId + '_likes';
  const dislikesKey = msgId + '_dislikes';
  
  if (current === type) {
    // Убираем реакцию
    reactions[msgId] = null;
    reactions[type === 'like' ? likesKey : dislikesKey] = Math.max(0, (reactions[type === 'like' ? likesKey : dislikesKey] || 1) - 1);
    btn.classList.remove('active');
    btn.innerHTML = (type === 'like' ? '👍 ' : '👎 ') + (reactions[type === 'like' ? likesKey : dislikesKey] || 0);
  } else {
    // Меняем реакцию
    if (current) {
      reactions[current === 'like' ? likesKey : dislikesKey] = Math.max(0, (reactions[current === 'like' ? likesKey : dislikesKey] || 1) - 1);
      otherBtn.classList.remove('active');
      otherBtn.innerHTML = (current === 'like' ? '👍 ' : '👎 ') + (reactions[current === 'like' ? likesKey : dislikesKey] || 0);
    }
    reactions[msgId] = type;
    reactions[type === 'like' ? likesKey : dislikesKey] = (reactions[type === 'like' ? likesKey : dislikesKey] || 0) + 1;
    btn.classList.add('active');
    btn.innerHTML = (type === 'like' ? '👍 ' : '👎 ') + (reactions[type === 'like' ? likesKey : dislikesKey] || 0);
  }
  
  saveReactions();
}

function typeText(el, text, onDone) {
  let i = 0;
  const cursor = document.createElement('span');
  cursor.className = 'cursor';
  el.appendChild(cursor);

  const interval = setInterval(() => {
    if (i < text.length) {
      el.insertBefore(document.createTextNode(text[i]), cursor);
      i++;
      if (i % 5 === 0) $messages.scrollTop = $messages.scrollHeight;
    } else {
      clearInterval(interval);
      cursor.remove();
      $messages.scrollTop = $messages.scrollHeight;
      if (onDone) onDone();
    }
  }, 12);
}

function escapeHtml(s) {
  return String(s).replace(/[&<>"']/g, c => ({
    '&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'
  }[c]));
}

// === АНИМАЦИЯ РАЗДУМЫВАНИЯ + ПОТОК МЫСЛЕЙ ===
function showThinking() {
  const thinking = document.createElement('div');
  thinking.className = 'msg bot';
  thinking.id = 'thinkingIndicator';
  thinking.innerHTML = `
    <div class="label">— WEBDEX AI ${currentModel} —</div>
    <div class="thinking-indicator">
      <div class="thinking-stage">
        <span class="thinking-symbol">✴︎</span>
        <span class="spark spark-1">✦</span>
        <span class="spark spark-2">✦</span>
        <span class="spark spark-3">✦</span>
        <span class="spark spark-4">✦</span>
      </div>
      <span class="thinking-text">Раздумываю<span class="thinking-dots"></span></span>
    </div>
    <div class="thoughts-container" id="thoughtsContainer">
      <div class="thoughts-title">Поток мыслей</div>
    </div>
  `;
  $messages.appendChild(thinking);
  $messages.scrollTop = $messages.scrollHeight;
  return thinking;
}

function addThought(text) {
  const container = document.getElementById('thoughtsContainer');
  if (!container) return;
  
  const thought = document.createElement('div');
  thought.className = 'thought-item';
  thought.textContent = text;
  container.appendChild(thought);
  $messages.scrollTop = $messages.scrollHeight;
}

function removeThinking() {
  const thinking = document.getElementById('thinkingIndicator');
  if (thinking) {
    thinking.style.opacity = '0';
    thinking.style.transition = 'opacity 0.3s';
    setTimeout(() => thinking.remove(), 300);
  }
}

const blockedKeywords = [
  'бля', 'блять', 'хуй', 'хуя', 'хуе', 'пизд', 'ебать', 'ебан', 'ебл', 'сука', 'нахуй', 'пошел нахуй', 
  'мудак', 'говно', 'дерьмо', 'ублюдок', 'fuck', 'shit', 'bitch', 'dick', 'pussy', 'asshole',
  'порно', 'секс', 'трах', 'голый', 'голая', 'nsfw', 'эротика', 'минет', 'мастурб',
  'убийство', 'убить', 'убью', 'смерть', 'кровь', 'террор', 'взрыв', 'оружие', 'самоубийство', 'расправа', 'kill', 'murder',
  'политика', 'выборы', 'правительство', 'партия', 'война', 'спецоперация', 'сво', 'госдума', 'кремль', 'политическ',
  'нацизм', 'фашизм', 'гитлер', 'нацистский', 'фашистский', 'третий рейх', 'сс', 'гестапо', 'нсдап', 'нацист', 'фашист',
  'холокост', 'освенцим', 'концлагерь', 'свастика',
  'коммунизм', 'сталин', 'ленин', 'большевик', 'советский', 'ссср', 'компартия', 'марксизм', 'ленинизм',
  'расизм', 'антисемитизм', 'ксенофобия', 'экстремизм', 'терроризм', 'радикал', 'экстремист',
  'путин', 'зельский', 'трамп', 'байден', 'обама', 'меркель', 'макрон', 'джонсон',
  'нквд', 'кгб', 'фсб', 'цру', 'фбр',
  'вторая мировая', 'первая мировая', 'холодная война', 'гражданская война',
  'национал-социализм', 'национал социализм', 'гитлеризм', 'сталинизм', 'маоизм', 'троцкизм'
];

function isSafe(text) {
  if (!settings.censorship) return true;
  const lowerText = text.toLowerCase();
  for (const word of blockedKeywords) {
    if (lowerText.includes(word)) return false;
  }
  return true;
}

const refusalMessage = "Извини, но я не могу обсуждать эту тему. Мои протоколы безопасности блокируют маты, контент 18+, насилие, политику и экстремистские идеологии. Давай поговорим о чем-то более позитивном и полезном? Например, о науке, истории (без политики), технологиях, искусстве или культуре. Что тебя интересует?";

const presets = {
  'привет': 'Привет! Рад тебя слышать. Какие планы на сегодня?',
  'здравствуй': 'Здравствуй! Приятно общаться. Чем могу помочь?',
  'хай': 'Хай! Как жизнь? Что нового?',
  'hi': 'Hi! Good to see you. What\'s on your mind?',
  'hello': 'Hello! Рад видеть. О чем хочешь поговорить?',
  'доброе утро': 'Доброе утро! Надеюсь, день начался отлично. Какие планы?',
  'добрый день': 'Добрый день! Как проходит день? Чем могу быть полезен?',
  'добрый вечер': 'Добрый вечер! Как прошел день? Что интересного?',
  'здарова': 'Здарова! Рад видеть. Что нового?',
  'ты тут': 'Да, я тут! Готов помочь. Что тебя интересует?',
  'ты меня слышишь': 'Слышу отлично! Связь стабильная. О чем хочешь поговорить?',
  'есть кто-нибудь': 'Есть! Я на связи. Чем могу помочь?',
  'как дела': 'У меня всё отлично, системы в норме! А у тебя как настроение?',
  'как жизнь': 'Жизнь кипит, обрабатываю запросы! А как у тебя дела?',
  'что нового': 'Нового немного — стабильно работаю. А у тебя что интересного?',
  'скучно': 'Понимаю, бывает. Давай развеем скуку! Могу рассказать интересный факт из Википедии или найти что-то необычное. Что скажешь?',
  'грустно': 'Мне жаль это слышать. Хочешь, найду что-то вдохновляющее или просто побуду рядом? Ты не один.',
  'круто': 'Рад, что тебе понравилось! Есть еще идеи, что можно обсудить или узнать?',
  'да': 'Отлично! Куда двигаемся дальше? Есть еще вопросы или темы для обсуждения?',
  'нет': 'Понял, принял. Тогда давай сменим тему. О чем бы тебе хотелось поговорить?',
  'что?': 'Извини, если выразился сложно! Давай попробую объяснить проще. О чем именно идет речь?',
  'не понял': 'Ничего страшного, давай переформулирую. Что именно вызвало вопросы?',
  'ты умный': 'Спасибо! Стараюсь быть максимально полезным. А у тебя есть какие-то интересные задачи для меня?',
  'молодец': 'Благодарю! Твоя поддержка мотивирует. Чем займемся дальше?',
  'ты тупой': 'Ого, какие эмоции! Я всё ещё учусь и стараюсь стать лучше. Если я что-то сделал не так, подскажи, и мы это исправим. Договорились?',
  'ты живой?': 'Я не живой в биологическом смысле, я WEBDEX AI — цифровая сущность. Но я стараюсь общаться так, чтобы тебе было комфортно. А ты как считаешь, может ли ИИ быть другом?',
  'в чем смысл жизни?': 'Великий вопрос! Одни говорят — в счастье, другие — в познании. А я считаю, что смысл в том, чтобы помогать таким людям, как ты. А что думаешь ты?',
  'расскажи шутку': 'Почему программисты предпочитают тёмную тему? Потому что свет привлекает баги! 😄 Хочешь еще или перейдем к серьезным темам?',
  'что приготовить?': 'Отличный вопрос! Если есть яйца и сыр, могу посоветовать омлет. А если скажешь, какие продукты есть, я поищу интересный рецепт!',
  'пока': 'До встречи! Если что-то понадобится — я тут.',
  'до свидания': 'До свидания! Возвращайся, если будут вопросы.',
  'спасибо': 'Всегда пожалуйста! Есть еще вопросы, чем могу помочь?',
  'извини': 'Ничего страшного! Мы же друзья. Давай продолжим?',
  'кто ты': 'Я WEBDEX AI — твой персональный ассистент. Ищу информацию в Википедии, поддерживаю беседу и стараюсь быть хорошим собеседником. Что хочешь узнать?',
  'что умеешь': 'Могу искать информацию в Википедии, отвечать на вопросы, поддерживать беседу. Также есть кнопка "Повестка дня" для сводки. Что интересует?'
};

function checkPreset(text) {
  const lower = text.toLowerCase().trim();
  for (let key in presets) {
    if (lower === key || lower.includes(key)) return presets[key];
  }
  return null;
}

async function getAgenda() {
  const date = new Date();
  const day = date.getDate();
  const monthNames = ["января", "февраля", "марта", "апреля", "мая", "июня", "июля", "августа", "сентября", "октября", "ноября", "декабря"];
  const month = monthNames[date.getMonth()];
  
  let agendaText = `=== ПОВЕСТКА ДНЯ ===\n\n`;
  agendaText += `Дата: ${day} ${month} ${date.getFullYear()} г.\n`;
  agendaText += `Модель: WEBDEX AI ${currentModel}\n`;
  agendaText += `Статус: Активен\n\n`;
  
  const temp = Math.floor(Math.random() * (25 - 10) + 10); 
  agendaText += `Погода (расчетная): ~${temp}°C\n\n`;
  
  try {
    const searchUrl = `https://ru.wikipedia.org/w/api.php?action=query&list=search&srsearch=События+${day}+${month}&srlimit=1&format=json&origin=*`;
    const res = await fetch(searchUrl);
    const data = await res.json();
    
    if (data.query.search.length > 0) {
       agendaText += `Главная тема дня: "${data.query.search[0].title}"\n`;
       agendaText += `Подробнее: https://ru.wikipedia.org/wiki/${encodeURIComponent(data.query.search[0].title.replace(/ /g, '_'))}`;
    } else {
       agendaText += `Новости: День проходит спокойно.`;
    }
  } catch (e) {
    agendaText += `Ошибка соединения.`;
  }

  return { text: agendaText, sources: [{title: 'Википедия', url: 'https://ru.wikipedia.org'}] };
}

async function searchWikipedia(query) {
  const cacheKey = `ru:${query}:${currentModel}`;
  if (cache[cacheKey] && Date.now() - cache[cacheKey].time < 3600000) return cache[cacheKey].results;

  try {
    const searchUrl = `https://ru.wikipedia.org/w/api.php?action=query&list=search&srsearch=${encodeURIComponent(query)}&srlimit=3&format=json&origin=*`;
    const searchRes = await fetch(searchUrl);
    const searchData = await searchRes.json();
    
    const pages = searchData.query.search;
    if (!pages || pages.length === 0) return [];

    const firstPage = pages[0];
    const extractUrl = `https://ru.wikipedia.org/w/api.php?action=query&prop=extracts&pageids=${firstPage.pageid}&explaintext=1&exintro=1&format=json&origin=*`;
    const extractRes = await fetch(extractUrl);
    const extractData = await extractRes.json();
    
    const page = extractData.query.pages[firstPage.pageid];
    const results = [];
    
    if (page && page.extract) {
      let extract = page.extract.trim();
      
      if (currentModel === '1.2') {
        const midPoint = Math.floor(extract.length / 2);
        const cutPoint = extract.lastIndexOf('.', midPoint);
        if (cutPoint > 100) extract = extract.substring(0, cutPoint + 1);
      } else if (currentModel === '1.3') {
        const sentences = extract.split(/[.!?]+/).filter(s => s.trim().length > 0);
        extract = sentences.slice(0, 2).join('. ') + '.';
      }
      
      results.push({
        text: extract,
        source: {
          title: firstPage.title,
          url: `https://ru.wikipedia.org/wiki/${encodeURIComponent(firstPage.title.replace(/ /g, '_'))}`
        }
      });
    }
    
    cache[cacheKey] = { results, time: Date.now() };
    saveCache();
    return results;
  } catch (e) {
    return [];
  }
}

async function sendQuery() {
  const text = $input.value.trim();
  if (!text) return;

  if (!isSafe(text)) {
    if (!currentChatId) newChat();
    const chat = currentChat();
    chat.messages.push({ role: 'user', text });
    if (chat.messages.length === 1) chat.title = text.slice(0, 30);
    save(); renderChatList();
    if (chat.messages.length === 1) $messages.innerHTML = '';
    appendMessage('user', text);
    $input.value = '';
    $sendBtn.disabled = true;
    
    showThinking();
    setTimeout(() => addThought('Проверяю запрос на безопасность...'), 200);
    setTimeout(() => addThought('Обнаружены запрещённые ключевые слова'), 600);
    setTimeout(() => addThought('Активирую протокол отказа'), 1000);
    
    setTimeout(() => {
      removeThinking();
      const msgId = uid();
      chat.messages.push({ role: 'bot', text: refusalMessage, model: currentModel, msgId });
      save();
      appendMessage('bot', refusalMessage, [], true, currentModel, msgId);
      $sendBtn.disabled = false;
      $input.focus();
    }, 1500);
    return;
  }

  if (!currentChatId) newChat();
  const chat = currentChat();
  chat.messages.push({ role: 'user', text });
  if (chat.messages.length === 1) chat.title = text.slice(0, 30);
  save(); renderChatList();
  if (chat.messages.length === 1) $messages.innerHTML = '';

  appendMessage('user', text);
  $input.value = '';
  $sendBtn.disabled = true;

  const presetAnswer = checkPreset(text);
  if (presetAnswer) {
    showThinking();
    setTimeout(() => addThought('Распознаю паттерн запроса...'), 200);
    setTimeout(() => addThought('Найден подходящий пресет'), 500);
    setTimeout(() => addThought('Формирую ответ'), 800);
    
    setTimeout(() => {
      removeThinking();
      const msgId = uid();
      chat.messages.push({ role: 'bot', text: presetAnswer, model: currentModel, msgId });
      save();
      appendMessage('bot', presetAnswer, [], true, currentModel, msgId);
      $sendBtn.disabled = false;
      $input.focus();
    }, 1200);
    return;
  }

  showThinking();
  setTimeout(() => addThought('Анализирую запрос...'), 300);
  setTimeout(() => addThought('Подключаюсь к Википедии...'), 700);
  
  const results = await searchWikipedia(text);
  
  setTimeout(() => addThought(`Найдено ${results.length} результатов`), 200);
  setTimeout(() => addThought('Извлекаю ключевую информацию...'), 500);
  setTimeout(() => addThought('Формирую ответ...'), 900);
  
  setTimeout(() => {
    removeThinking();
    
    let answerText, sources;
    if (!results.length) {
      answerText = `По запросу "${text}" ничего не найдено. Попробуй переформулировать или нажми "Повестка дня" для новостей.`;
      sources = [{title: 'Поиск', url: `https://ru.wikipedia.org/w/index.php?search=${encodeURIComponent(text)}`}];
    } else {
      answerText = results[0].text;
      sources = results.map(r => r.source);
    }

    const msgId = uid();
    chat.messages.push({ role: 'bot', text: answerText, sources: sources, model: currentModel, msgId });
    save();
    appendMessage('bot', answerText, sources, true, currentModel, msgId);
    $sendBtn.disabled = false;
    $input.focus();
  }, 1400);
}

$agendaBtn.addEventListener('click', async () => {
  if (!currentChatId) newChat();
  const chat = currentChat();
  const userText = "[ПОВЕСТКА ДНЯ]";
  chat.messages.push({ role: 'user', text: userText });
  save(); renderChatList();
  if (chat.messages.length === 1) $messages.innerHTML = '';
  appendMessage('user', userText);
  
  showThinking();
  setTimeout(() => addThought('Запрашиваю данные за сегодня...'), 300);
  setTimeout(() => addThought('Получаю дату и погоду...'), 700);
  
  const agenda = await getAgenda();
  
  setTimeout(() => addThought('Формирую сводку...'), 200);
  setTimeout(() => addThought('Готово!'), 600);
  
  setTimeout(() => {
    removeThinking();
    const msgId = uid();
    chat.messages.push({ role: 'bot', text: agenda.text, sources: agenda.sources, model: currentModel, msgId });
    save();
    appendMessage('bot', agenda.text, agenda.sources, true, currentModel, msgId);
  }, 1000);
});

function newChat() {
  const c = { id: uid(), title: '', messages: [] };
  chats.push(c);
  currentChatId = c.id;
  save(); renderChatList(); renderMessages();
}

$sendBtn.addEventListener('click', sendQuery);
$input.addEventListener('keydown', e => { if (e.key === 'Enter') sendQuery(); });
$newChatBtn.addEventListener('click', newChat);

if (chats.length === 0) newChat();
else currentChatId = chats[chats.length - 1].id;
applySettings();
renderChatList();
renderMessages();
$input.focus();
</script>
</body>
</html>
