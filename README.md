<!DOCTYPE html>
<html lang="nl">
<head>
  <meta charset="UTF-8">
  <title>ikbenvick Profiel</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #0f172a;
      color: white;
      text-align: center;
      margin: 0;
    }
    .card {
      background: #1e293b;
      padding: 20px;
      border-radius: 15px;
      width: 300px;
      margin: 20px auto;
      box-shadow: 0 0 15px rgba(0,0,0,0.5);
    }
    img {
      width: 120px;
      border-radius: 50%;
      margin-bottom: 10px;
    }
    .name {
      cursor: pointer;
      color: #38bdf8;
    }
    .name:hover {
      text-decoration: underline;
    }
    .chat-box {
      background: #111827;
      height: 200px;
      overflow-y: auto;
      margin-top: 10px;
      padding: 10px;
      border-radius: 10px;
      text-align: left;
    }
    input {
      padding: 10px;
      width: 65%;
      border-radius: 10px;
      border: none;
      outline: none;
    }
    button {
      padding: 10px;
      border-radius: 10px;
      border: none;
      background: #22c55e;
      color: white;
      cursor: pointer;
    }
    button:hover {
      background: #16a34a;
    }
  </style>
</head>
<body>
  <div class="card">
    <img id="avatar">
    <h2 class="name" onclick="showDisplayName()">ikbenvick</h2>
    <p id="display"></p>
  </div>
  <div class="card">
    <h3>About Me</h3>
    <p>Hoi! Ik ben ikbenvick 👋<br>
    Ik speel Roblox en hou van Brookhaven en Bloxburg!</p>
  </div>
  <div class="card">
    <h3>Chat</h3>
    <div class="chat-box" id="chat"></div>
    <input type="text" id="message" placeholder="Typ een bericht...">
    <button onclick="sendMessage()">Send</button>
  </div>
<script>
// USER ID
let userId = 4306476753;
// Avatar automatisch laden
document.getElementById("avatar").src =
  "https://thumbnails.roblox.com/v1/users/avatar-headshot?userIds=" +
  userId +
  "&size=150x150&format=Png&isCircular=false";
// Klik op naam → display name tonen
function showDisplayName() {
  document.getElementById("display").textContent =
    "Display name: ikbenvick";
}
// Chat functie
function sendMessage() {
  let input = document.getElementById("message");
  let chat = document.getElementById("chat");
  if (input.value.trim() !== "") {
    let msg = document.createElement("p");
    msg.textContent = "Jij: " + input.value;
    chat.appendChild(msg);
    input.value = "";
    chat.scrollTop = chat.scrollHeight;
  }
}
</script>
</body>
</html>