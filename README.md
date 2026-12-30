# Jarvis-aiinput.addEventListener("keydown", function(event) {function speak(text) {
  if (!("speechSynthesis" in window)) return;

  window.speechSynthesis.cancel();

  const voice = new SpeechSynthesisUtterance(text);
  voice.lang = "en-GB";
  voice.rate = 0.92;
  voice.pitch = 0.85;

  window.speechSynthesis.speak(voice);
}

function startListening() {
  const SpeechRecognition =
    window.SpeechRecognition ||
    window.webkitSpeechRecognition;

  if (!SpeechRecognition) {
    addMessage("Voice recognition is not supported in this browser.", "jarvis");
    return;
  }

  const recognition = new SpeechRecognition();
  recognition.lang = "en-GB";
  recognition.interimResults = false;

  recognition.onresult = function(event) {
    input.value = event.results[0][0].transcript;
    sendMessage();
  };

  recognition.onerror = function() {
    addMessage("I couldn't hear that. Please try again.", "jarvis");
  };

  recognition.start();
}setTimeout(() => {
  addMessage(reply, "jarvis");
}, 500);setTimeout(() => {
  addMessage(reply, "jarvis");
  speak(reply);
}, 500);<button onclick="sendMessage()">SEND</button><button onclick="startListening()">🎙️</button>
<button onclick="sendMessage()">SEND</button>
