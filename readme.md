<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8" />
  <title>Hesap Makinesi</title>
  <style>
    body { font-family: Arial; text-align: center; margin-top: 50px; }
    .calc { width: 300px; margin: auto; border: 2px solid #333; padding: 20px; border-radius: 10px; }
    input, button { font-size: 1.5em; margin: 5px; padding: 10px; width: 60px; }
    #result { width: 90%; height: 50px; font-size: 2em; }
    button { background: #4CAF50; color: white; border: none; border-radius: 5px; cursor: pointer; }
    button:hover { background: #45a049; }
  </style>
</head>
<body>
  <div class="calc">
    <h2>Hesap Makinesi</h2>
    <input type="text" id="result" readonly />
    <br/>
    <button onclick="add('7')">7</button>
    <button onclick="add('8')">8</button>
    <button onclick="add('9')">9</button>
    <button onclick="add('/')">/</button>
    <br/>
    <button onclick="add('4')">4</button>
    <button onclick="add('5')">5</button>
    <button onclick="add('6')">6</button>
    <button onclick="add('*')">×</button>
    <br/>
    <button onclick="add('1')">1</button>
    <button onclick="add('2')">2</button>
    <button onclick="add('3')">3</button>
    <button onclick="add('-')">−</button>
    <br/>
    <button onclick="add('0')">0</button>
    <button onclick="add('.')">.</button>
    <button onclick="clearResult()">C</button>
    <button onclick="calculate()">=</button>
  </div>

  <script>
    function add(val) { document.getElementById('result').value += val; }
    function clearResult() { document.getElementById('result').value = ''; }
    function calculate() {
      try {
        document.getElementById('result').value = eval(document.getElementById('result').value);
      } catch { document.getElementById('result').value = 'Hata'; }
    }
  </script>
</body>
</html>
