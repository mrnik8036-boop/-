<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<style>
  body {
    font-family: sans-serif;
    background: #1e1e2e;
    color: #ffffff;
    margin: 0;
    padding: 12px;
    display: flex;
    flex-direction: column;
    gap: 8px;
  }
  .row { display: flex; gap: 8px; }
  input {
    width: 100%;
    padding: 8px;
    border-radius: 8px;
    border: none;
    font-size: 16px;
    text-align: center;
  }
  button {
    padding: 10px;
    border-radius: 8px;
    border: none;
    background: #3b82f6;
    color: white;
    font-size: 16px;
    font-weight: bold;
  }
  #out {
    text-align: center;
    font-size: 18px;
    font-weight: bold;
    padding-top: 4px;
  }
</style>
</head>
<body>

<div class="row">
  <input id="h" type="number" placeholder="Рост (см)">
  <input id="w" type="number" placeholder="Вес (кг)">
</div>
<button onclick="calc()">Рассчитать ИМТ</button>
<div id="out">Введите данные</div>

<script>
  function calc() {
    let h = document.getElementById('h').value / 100;
    let w = document.getElementById('w').value;
    if (h > 0 && w > 0) {
      let imt = (w / (h * h)).toFixed(1);
      let text = imt < 18.5 ? 'Дефицит' : imt < 25 ? 'Норма' : imt < 30 ? 'Избыток' : 'Ожирение';
      document.getElementById('out').innerText = 'ИМТ: ' + imt + ' (' + text + ')';
    }
  }
</script>

</body>
</html>
