t messages = [];

const root = document.getElementById("root");

root.innerHTML = `
  <div class="chat-container">
    <h2>💌 Chat กับแฟน AI ของคุณ</h2>
    <div class="chat-box" id="chat-box"></div>
    <input type="text" id="chat-input" placeholder="พิมพ์ข้อความหาแฟน..." />
    <button id="send-btn">ส่งค่า 💖</button>
    <div class="sticker-box">
      <button data-sticker="😘">😘</button>
      <button data-sticker="💖">💖</button>
      <button data-sticker="😄">😄</button>
    </div>
  </div>
`;

const chatBox = document.getElementById("chat-box");
const input = document.getElementById("chat-input");
const sendBtn = document.getElementById("send-btn");
const stickers = document.querySelectorAll(".sticker-box button");

stickers.forEach(btn => {
  btn.addEventListener("click", () => {
    input.value += btn.dataset.sticker;
    input.focus();
  });
});

function renderMessages() {
  chatBox.innerHTML = "";
  messages.forEach(msg => {
    const div = document.createElement("div");
    div.className = `msg ${msg.sender}`;
    div.textContent = msg.text;
    chatBox.appendChild(div);
  });
  chatBox.scrollTop = chatBox.scrollHeight;
}

async function sendMessage() {
  if (!input.value) return;
  messages.push({ sender: "you", text: input.value });
  renderMessages();

  const res = await fetch("import OpenAI from "openai";
const client = new OpenAI();

const response = await client.responses.create({
  model: "gpt-5",
  input: "Write a short bedtime story about a unicorn.",
});

console.log(response.output_text);
", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "Authorization": "Bearer YOUR_API_KEY"
    },
    body: JSON.stringify({
      model: "gpt-4o-mini",
      messages: [{ role: "user", content: input.value }]
    })
  });

  const data = await res.json();
  const aiText = data.choices[0].message.content;
  messages.push({ sender: "ai", text: aiText });
  renderMessages();

  const utter = new SpeechSynthesisUtterance(aiText);
  utter.lang = "th-TH";
  speechSynthesis.speak(utter);

  input.value = "";
}

sendBtn.addEventListener("click", sendMessage);
input.addEventListener("keydown", e => {
  if (e.key === "Enter") sendMessage();
});
