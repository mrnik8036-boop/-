<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Калькулятор ИМТ</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    }
    body {
      background: transparent;
      display: flex;
      justify-content: center;
      padding: 12px;
    }
    .bmi-widget {
      background: #ffffff;
      border: 1px solid #e5e7eb;
      border-radius: 16px;
      padding: 20px;
      width: 100%;
      max-width: 360px;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.05);
    }
    .bmi-title {
      font-size: 18px;
      font-weight: 700;
      color: #111827;
      margin-bottom: 16px;
      text-align: center;
    }
    .input-group {
      margin-bottom: 12px;
    }
    .input-group label {
      display: block;
      font-size: 13px;
      color: #4b5563;
      margin-bottom: 4px;
    }
    .input-group input {
      width: 100%;
      padding: 10px 12px;
      border: 1px solid #d1d5db;
      border-radius: 10px;
      font-size: 15px;
      outline: none;
      transition: border-color 0.2s;
    }
    .input-group input:focus {
      border-color: #2563eb;
    }
    .calc-btn {
      width: 100%;
      padding: 12px;
      background: #2563eb;
      color: #ffffff;
      border: none;
      border-radius: 10px;
      font-size: 15px;
      font-weight: 600;
      cursor: pointer;
      margin-top: 4px;
      transition: background 0.2s;
    }
    .calc-btn:hover {
      background: #1d4ed8;
    }
    .result-box {
      margin-top: 16px;
      padding: 14px;
      border-radius: 12px;
      background: #f9fafb;
      text-align: center;
      display: none;
    }
    .bmi-value {
      font-size: 28px;
      font-weight: 800;
      color: #111827;
    }
    .bmi-status {
      font-size: 14px;
      font-weight: 600;
      margin-top: 4px;
    }
    .bmi-note {
      font-size: 11px;
      color: #6b7280;
      margin-top: 10px;
      line-height: 1.4;
    }
  </style>
</head>
<body>

<div class="bmi-widget">
  <div class="bmi-title">Калькулятор ИМТ</div>
  
  <div class="input-group">
    <label for="height">Рост (см)</label>
    <input type="number" id="height" placeholder="Например: 175" min="50" max="250">
  </div>
  
  <div class="input-group">
    <label for="weight">Вес (кг)</label>
    <input type="number" id="weight" placeholder="Например: 70" min="10" max="350" step="0.1">
  </div>
  
  <button class="calc-btn" onclick="calculateBMI()">Рассчитать ИМТ</button>
  
  <div class="result-box" id="resultBox">
    <div class="bmi-value" id="bmiValue">0.0</div>
    <div class="bmi-status" id="bmiStatus"></div>
    <div class="bmi-note">Ориентировочный показатель для взрослых (18+). Не заменяет консультацию врача.</div>
  </div>
</div>

<script>
  function calculateBMI() {
    const heightCm = parseFloat(document.getElementById('height').value);
    const weightKg = parseFloat(document.getElementById('weight').value);
    const resultBox = document.getElementById('resultBox');
    const bmiValueEl = document.getElementById('bmiValue');
    const bmiStatusEl = document.getElementById('bmiStatus');

    if (!heightCm || !weightKg || heightCm <= 0 || weightKg <= 0) {
      alert('Пожалуйста, введите корректные рост и вес.');
      return;
    }

    const heightM = heightCm / 100;
    const bmi = weightKg / (heightM * heightM);
    const roundedBmi = bmi.toFixed(1);

    let statusText = '';
    let statusColor = '';

    if (bmi < 18.5) {
      statusText = 'Дефицит массы тела';
      statusColor = '#2563eb';
    } else if (bmi < 25) {
      statusText = 'Нормальный вес';
      statusColor = '#16a34a';
    } else if (bmi < 30) {
      statusText = 'Избыточная масса тела';
      statusColor = '#d97706';
    } else {
      statusText = 'Ожирение';
      statusColor = '#dc2626';
    }

    bmiValueEl.textContent = roundedBmi;
    bmiStatusEl.textContent = statusText;
    bmiStatusEl.style.color = statusColor;
    resultBox.style.display = 'block';
  }
</script>

</body>
</html>
