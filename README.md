<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>💬 Chat App</title>
<style>
  * { box-sizing: border-box; font-family: "Segoe UI", sans-serif; }
  body { margin: 0; background: #e5ddd5; height: 100vh; display: flex; flex-direction: column; }
  header {
    background: #075E54; color: white; padding: 12px 16px;
    font-size: 20px; font-weight: bold; text-align: center;
  }
  #main {
    flex: 1; display: flex; height: calc(100vh - 50px);
    overflow: hidden;
  }
  #contacts {
    width: 35%; background: #fff; border-right: 1px solid #ccc;
    display: flex; flex-direction: column;
  }
  #contacts h3 { margin: 10px; color: #075E54; text-align: center; }
  #contactList {
    flex: 1; overflow-y: auto; padding: 0; margin: 0; list-style: none;
  }
  #contactList li {
    padding: 12px; border-bottom: 1px solid #eee; cursor: pointer;
  }
  #contactList li.active { background: #e0f2f1; }
  #contactList li:hover { background: #f5f5f5; }

  #contactAdd {
    display: flex; flex-direction: row; padding: 10px; border-top: 1px solid #ddd;
    background: #fafafa; gap: 6px;
  }
  #newNumber {
    flex: 1; padding: 8px; border: 1px solid #ccc; border-radius: 5px;
  }
  #saveBtn {
    background: #4CAF50; color: white; border: none; padding: 8px 12px; border-radius: 5px;
    cursor: pointer; font-size: 14px;
  }
  #saveBtn:hover { background: #45a049; }

  #contactBtns {
    display: flex; justify-content: space-around; padding: 10px; background: #fafafa;
    border-top: 1px solid #ddd;
  }
  button {
    border: none; border-radius: 5px; padding: 8px 12px;
    cursor: pointer; font-size: 14px;
  }
  #delBtn { background: #E53935; color: white; }
  #setBtn { background: #128C7E; color: white; }

  /* Chat Area */
  #chatArea {
    flex: 1; display: flex; flex-direction: column;
    background: #ece5dd; position: relative;
  }
  #chatHeader {
    background: #075E54; color: white; padding: 10px;
    font-weight: bold; display: flex; align-items: center;
  }
  #backBtn {
    display: none; margin-right: 8px; font-size: 18px; cursor: pointer;
  }
  #chatBox {
    flex: 1; padding: 10px; overflow-y: auto; display: flex; flex-direction: column;
  }
  .msg {
    margin: 6px 0; padding: 8px 10px; border-radius: 10px;
    max-width: 75%; word-wrap: break-word; display: inline-block;
  }
  .you { background: #DCF8C6; align-self: flex-end; }
  .them { background: #fff; align-self: flex-start; }
  .time { font-size: 10px; color: #666; text-align: right; margin-top: 3px; }

  #msgInputArea {
    display: flex; border-top: 1px solid #ccc;
    background: #f0f0f0; padding: 6px;
  }
  #msgInput {
    flex: 1; padding: 10px; border: 1px solid #ccc; border-radius: 20px;
    outline: none;
  }
  #sendBtn {
    background: #128C7E; color: white; border-radius: 50%;
    width: 45px; height: 45px; margin-left: 8px; font-size: 18px;
  }

  /* Settings Modal */
  #settingsModal {
    position: fixed; top: 0; left: 0; width: 100%; height: 100%;
    background: rgba(0,0,0,0.4); display: none;
    align-items: center; justify-content: center;
  }
  #settingsBox {
    background: white; padding: 20px; border-radius: 10px; width: 300px; text-align: center;
  }

  /* Mobile Responsive */
  @media (max-width: 768px) {
    #contacts { width: 100%; }
    #chatArea { width: 100%; position: absolute; left: 100%; top: 0; transition: left 0.3s; }
    #chatArea.active { left: 0; }
    #backBtn { display: inline; }
  }
</style>
</head>
<body>

<header>💬 CHAT</header>
<div id="main">
  <div id="contacts">
    <h3>Contacts</h3>
    <ul id="contactList"></ul>

    <div id="contactAdd">
      <input type="text" id="newNumber" placeholder="Enter Number (with country code)">
      <button id="saveBtn">Save</button>
    </div>

    <div id="contactBtns">
      <button id="delBtn">Delete</button>
      <button id="setBtn">⚙ Settings</button>
    </div>
  </div>

  <div id="chatArea">
    <div id="chatHeader">
      <span id="backBtn">⬅</span>
      <span id="chatTitle">Select a contact</span>
    </div>
    <div id="chatBox"></div>
    <div id="msgInputArea">
      <input type="text" id="msgInput" placeholder="Type a message...">
      <button id="sendBtn">➤</button>
    </div>
  </div>
</div>

<!-- Settings Modal -->
<div id="settingsModal">
  <div id="settingsBox">
    <h3>Settings</h3>
    <label><input type="checkbox" id="autoReplyChk"> Enable Auto Reply</label>
    <div style="margin-top:15px;">
      <button id="saveSettings" style="background:#128C7E;color:white;">Save</button>
      <button id="closeSettings">Cancel</button>
    </div>
  </div>
</div>

<script>
const dbKey = "chat_contacts_numbers_v2";
let db = JSON.parse(localStorage.getItem(dbKey) || '{"contacts":{},"settings":{"notifications":true}}');
let current = null;

const contactList = document.getElementById("contactList");
const chatBox = document.getElementById("chatBox");
const chatHeader = document.getElementById("chatTitle");
const msgInput = document.getElementById("msgInput");

function saveDB() {
  localStorage.setItem(dbKey, JSON.stringify(db));
}

function renderContacts() {
  contactList.innerHTML = "";
  for (let num in db.contacts) {
    const li = document.createElement("li");
    li.textContent = num;
    if (num === current) li.classList.add("active");
    li.onclick = () => selectContact(num);
    contactList.appendChild(li);
  }
}

function selectContact(num) {
  current = num;
  chatHeader.textContent = num;
  renderContacts();
  renderChat();
  document.getElementById("chatArea").classList.add("active");
}

function renderChat() {
  chatBox.innerHTML = "";
  if (!current) {
    chatBox.innerHTML = "<p style='color:#777;'>Select a contact to start chatting.</p>";
    return;
  }
  db.contacts[current].chats.forEach(m => {
    const div = document.createElement("div");
    div.classList.add("msg", m.sender === "You" ? "you" : "them");
    div.innerHTML = `${m.text}<div class='time'>${m.time}</div>`;
    chatBox.appendChild(div);
  });
  chatBox.scrollTop = chatBox.scrollHeight;
}

// Save number
document.getElementById("saveBtn").onclick = () => {
  const num = document.getElementById("newNumber").value.trim();
  if (!num) return alert("Please enter a number!");
  if (db.contacts[num]) return alert("This number already exists!");
  db.contacts[num] = { chats: [] };
  saveDB();
  document.getElementById("newNumber").value = "";
  renderContacts();
};

// Delete contact
document.getElementById("delBtn").onclick = () => {
  if (!current) return alert("Select a contact to delete!");
  if (confirm(`Delete ${current}?`)) {
    delete db.contacts[current];
    current = null;
    saveDB(); renderContacts(); renderChat();
  }
};

// Send message
document.getElementById("sendBtn").onclick = sendMsg;
msgInput.addEventListener("keypress", e => { if (e.key === "Enter") sendMsg(); });

function sendMsg() {
  if (!current) return alert("Select a contact first!");
  const text = msgInput.value.trim();
  if (!text) return;
  const time = new Date().toLocaleTimeString([], {hour: '2-digit', minute: '2-digit'});
  db.contacts[current].chats.push({ time, sender: "You", text });
  saveDB(); msgInput.value = "";
  renderChat();

  // ✅ Open WhatsApp chat automatically
  window.open(`https://wa.me/${current}?text=${encodeURIComponent(text)}`, "_blank");

  if (db.settings.notifications) setTimeout(autoReply, 1500);
}

function autoReply() {
  if (!current) return;
  const time = new Date().toLocaleTimeString([], {hour: '2-digit', minute: '2-digit'});
  db.contacts[current].chats.push({ time, sender: "Contact", text: "✔ Got your message!" });
  saveDB(); renderChat();
}

// Settings
const modal = document.getElementById("settingsModal");
const autoChk = document.getElementById("autoReplyChk");
document.getElementById("setBtn").onclick = () => {
  autoChk.checked = db.settings.notifications;
  modal.style.display = "flex";
};
document.getElementById("saveSettings").onclick = () => {
  db.settings.notifications = autoChk.checked;
  saveDB();
  modal.style.display = "none";
};
document.getElementById("closeSettings").onclick = () => modal.style.display = "none";
document.getElementById("backBtn").onclick = () => {
  document.getElementById("chatArea").classList.remove("active");
  current = null; renderContacts(); renderChat();
};

// Init
renderContacts();
renderChat();
</script>
</body>
</html>
