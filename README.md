
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>TRINITY AI</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  min-height: 100vh;
  background: #050b16;
  color: #00eaff;
  font-family: Arial, sans-serif;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
}

.container {
  width: 100%;
  max-width: 500px;
  text-align: center;
  border: 1px solid #00eaff;
  border-radius: 20px;
  padding: 30px 20px;
  background: #0a1425;
  box-shadow: 0 0 30px #003c55;
}

h1 {
  letter-spacing: 5px;
  font-size: 32px;
}

.subtitle {
  color: #9bbbc9;
}

.core {
  width: 150px;
  height: 150px;
  margin: 35px auto;
  border: 3px solid #00eaff;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 45px;
  box-shadow: 0 0 25px #00eaff;
  animation: pulse 2s infinite;
}

@keyframes pulse {
  50% {
    box-shadow: 0 0 45px #00eaff;
  }
}

button {
  background: #00cce8;
  border: none;
  border-radius: 10px;
  padding: 15px 25px;
  font-size: 16px;
  font-weight: bold;
  cursor: pointer;
  margin: 8px;
}

#status {
  color: white;
  margin: 20px 0;
}

#response {
  color: #b9eaff;
  min-height: 45px;
}

.footer {
  color: #607d91;
  font-size: 12px;
  margin-top: 30px;
}
</style>
</head>

<body>

<div class="container">

<h1>TRINITY AI</h1>
<p class="subtitle">PERSONAL INTELLIGENCE SYSTEM</p>

<div class="core">◉</div>

<p id="status">SYSTEM ONLINE</p>

<button onclick="speak()">🎙 ATIVAR VOZ</button>

<div id="response">
Aguardando comando...
</div>

<div class="footer">
TRINITY AI — JARVIS MODE v1.0
</div>

</div>

<script>
function speak() {
  const status = document.getElementById("status");
  const response = document.getElementById("response");

  if (!("webkitSpeechRecognition" in window) &&
      !("SpeechRecognition" in window)) {
    response.innerText =
      "Reconhecimento de voz não disponível neste navegador.";
    return;
  }

  const Recognition =
    window.SpeechRecognition || window.webkitSpeechRecognition;

  const recognition = new Recognition();
  recognition.lang = "pt-BR";

  status.innerText = "OUVINDO...";

  recognition.onresult = function(event) {
    const command = event.results[0][0].transcript;
    response.innerText = "Você disse: " + command;
    status.innerText = "COMANDO RECEBIDO";
  };

  recognition.onerror = function() {
    status.innerText = "ERRO DE MICROFONE";
  };

  recognition.onend = function() {
    if (status.innerText === "OUVINDO...") {
      status.innerText = "SYSTEM ONLINE";
    }
  };

  recognition.start();
}
</script>

</body>
</html>
