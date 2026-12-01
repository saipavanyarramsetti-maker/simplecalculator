# <!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Calculator</title>
  <style>
    * {
      box-sizing: border-box;
    }

    body {
      min-height: 100vh;
      margin: 0;
      display: grid;
      place-items: center;
      background: #eef2ff;
      font-family: Arial, sans-serif;
    }

    .calculator {
      width: 320px;
      padding: 20px;
      border-radius: 16px;
      background: #1e293b;
      box-shadow: 0 12px 30px rgba(15, 23, 42, 0.25);
    }

    #display {
      width: 100%;
      height: 70px;
      margin-bottom: 15px;
      border: none;
      border-radius: 10px;
      padding: 12px;
      background: #f8fafc;
      color: #0f172a;
      text-align: right;
      font-size: 32px;
    }

    .buttons {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 10px;
    }

    button {
      height: 58px;
      border: none;
      border-radius: 10px;
      background: #334155;
      color: white;
      font-size: 20px;
      cursor: pointer;
      transition: 0.15s;
    }

    button:hover {
      background: #475569;
    }

    button:active {
      transform: scale(0.96);
    }

    .operator {
      background: #2563eb;
    }

    .operator:hover {
      background: #1d4ed8;
    }

    .clear {
      background: #dc2626;
    }

    .clear:hover {
      background: #b91c1c;
    }

    .equals {
      background: #16a34a;
      grid-column: span 2;
    }

    .equals:hover {
      background: #15803d;
    }
  </style>
</head>
<body>
  <div class="calculator">
    <input id="display" type="text" readonly>

    <div class="buttons">
      <button class="clear" onclick="clearDisplay()">C</button>
      <button class="operator" onclick="appendValue('/')">÷</button>
      <button class="operator" onclick="appendValue('*')">×</button>
      <button onclick="appendValue('7')">7</button>

      <button onclick="appendValue('8')">8</button>
      <button onclick="appendValue('9')">9</button>
      <button class="operator" onclick="appendValue('-')">−</button>
      <button onclick="appendValue('4')">4</button>

      <button onclick="appendValue('5')">5</button>
      <button onclick="appendValue('6')">6</button>
      <button class="operator" onclick="appendValue('+')">+</button>
      <button onclick="appendValue('1')">1</button>

      <button onclick="appendValue('2')">2</button>
      <button onclick="appendValue('3')">3</button>
      <button onclick="appendValue('0')">0</button>
      <button onclick="appendValue('.')">.</button>

      <button class="equals" onclick="calculate()">=</button>
    </div>
  </div>

  <script>
    const display = document.getElementById("display");

    function appendValue(value) {
      display.value += value;
    }

    function clearDisplay() {
      display.value = "";
    }

    function calculate() {
      try {
        display.value = Function('"use strict"; return (' + display.value + ')')();
      } catch {
        display.value = "Error";
      }
    }

    document.addEventListener("keydown", (event) => {
      if (/[\d+\-*/.]/.test(event.key)) {
        appendValue(event.key);
      } else if (event.key === "Enter") {
        calculate();
      } else if (event.key === "Escape" || event.key === "Backspace") {
        clearDisplay();
      }
    });
  </script>
</body>
</html>
