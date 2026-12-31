<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Calculator</title>
  <style>
    * { box-sizing: border-box; font-family: Arial, sans-serif; }
    body {
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      margin: 0;
      background: #121212;
    }
    .calc {
      width: 300px;
      background: #1e1e1e;
      padding: 16px;
      border-radius: 14px;
      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5);
    }
    #display {
      width: 100%;
      height: 60px;
      font-size: 28px;
      text-align: right;
      padding: 10px;
      margin-bottom: 12px;
      border: none;
      border-radius: 8px;
      background: #2c2c2c;
      color: #fff;
    }
    .grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 10px;
    }
    button {
      height: 54px;
      font-size: 20px;
      border: none;
      border-radius: 8px;
      cursor: pointer;
      background: #3a3a3a;
      color: #fff;
    }
    button:hover { background: #4e4e4e; }
    .op { background: #ff9500; }
    .op:hover { background: #e08300; }
    .clear { background: #d9534f; }
    .equal { background: #28a745; grid-column: span 2; }
  </style>
</head>
<body>
  <div class="calc">
    <input type="text" id="display" readonly />
    <div class="grid">
      <button class="clear" onclick="clearDisplay()">C</button>
      <button onclick="delChar()">DEL</button>
      <button class="op" onclick="appendVal('/')">/</button>
      <button class="op" onclick="appendVal('*')">*</button>

      <button onclick="appendVal('7')">7</button>
      <button onclick="appendVal('8')">8</button>
      <button onclick="appendVal('9')">9</button>
      <button class="op" onclick="appendVal('-')">-</button>

      <button onclick="appendVal('4')">4</button>
      <button onclick="appendVal('5')">5</button>
      <button onclick="appendVal('6')">6</button>
      <button class="op" onclick="appendVal('+')">+</button>

      <button onclick="appendVal('1')">1</button>
      <button onclick="appendVal('2')">2</button>
      <button onclick="appendVal('3')">3</button>
      <button onclick="appendVal('.')">.</button>

      <button onclick="appendVal('0')">0</button>
      <button class="equal" onclick="calculate()">=</button>
    </div>
  </div>

  <script>
    const display = document.getElementById("display");

    function appendVal(val) {
      display.value += val;
    }

    function clearDisplay() {
      display.value = "";
    }

    function delChar() {
      display.value = display.value.slice(0, -1);
    }

    function calculate() {
      try {
        display.value = Function('"use strict";return (' + display.value + ')')();
      } catch {
        display.value = "Error";
      }
    }
  </script>
</body>
</html>
