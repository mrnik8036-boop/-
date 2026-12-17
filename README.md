<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Калькулятор ИМТ</title>
<style>
  * { box-sizing: border-box; }

  body {
    font-family: system-ui, sans-serif;
    background: #1e1e2e;
    color: #ffffff;
    margin: 0;
    padding: 16px;
    display: flex;
    flex-direction: column;
    gap: 10px;
    max-width: 420px;
    margin-inline: auto;
  }

  .row {
    display: flex;
    gap: 10px;
  }

  label {
    flex: 1;
    display: flex;
    flex-direction: column;
    gap: 4px;
    font-size: 13px;
    color: #a1a1b5;
  }

  input {
    width: 100%;
    padding: 10px;
    border-radius: 8px;
    border: 2px solid transparent;
    font-size: 16px;
    text-align: center;
    background: #2a2a3d;
    color: #ffffff;
    outline: none;
    transition: border-color .15s;
  }

  input:focus { border-color: #3b82f6; }

  button {
    padding: 12px;
    border-radius: 8px;
    border: none;
    background: #3b82f6;
    color: white;
    font-size: 16px;
    font-weight: bold;
    cursor: pointer;
    transition: background .15s;
  }

  button:hover { background: #2563eb; }
  button:active { transform: translateY(1px); }

  #out {
    text-align: center;
    font-size: 18px;
    font-weight: bold;
    padding-top: 6px;
    min-height: 28px;
    transition: color .2s;
  }

  #out.error { color: #f87171; }

  /* === Шкала ИМТ === */
  .scale-wrap {
    padding-top: 4px;
  }

  .scale {
    position: relative;
    height: 14px;
    border-radius: 7px;
    overflow: visible;
    background: linear-gradient(
      to right,
      #60a5fa 0%   16%,
      #4ade80 16%  50%,
      #facc15 50%  66%,
      #f87171 66%  100%
    );
  }

  .scale-marker {
    position: absolute;
    top: -5px;
    left: 0;
    width: 4px;
    height: 24px;
    border-radius: 2px;
    background: #ffffff;
    box-shadow: 0 0 0 2px #1e1e2e, 0 0 8px rgba(255,255,255,.5);
    transform: translateX(-50%);
    opacity: 0;
    transition: left .35s ease, opacity .25s;
  }

  .scale-marker.visible { opacity: 1; }

  .scale-ticks {
    position: relative;
    display: flex;
    justify-content: space-between;
    margin-top: 6px;
    font-size: 11px;
    color: #8b8ba0;
  }

  .scale-ticks span {
    position: relative;
    text-align: center;
    min-width: 28px;
  }
</style>
</head>
<body>

<div class="row">
  <label>
    Рост, см
    <input id="h" type="number" inputmode="decimal" placeholder="170" min="0" step="0.1">
  </label>
  <label>
    Вес, кг
    <input id="w" type="number" inputmode="decimal" placeholder="70" min="0" step="0.1">
  </label>
</div>

<button type="button" onclick="calc()">Рассчитать ИМТ</button>

<div id="out" aria-live="polite">Введите данные</div>

<div class="scale-wrap">
  <div class="scale">
    <div class="scale-marker" id="marker"></div>
  </div>
  <div class="scale-ticks">
    <span>15</span>
    <span>18.5</span>
    <span>25</span>
    <span>30</span>
    <span>40</span>
  </div>
</div>

<script>
// Границы шкалы (ИМТ)
const SCALE_MIN = 15;
const SCALE_MAX = 40;

// Границы цветовых зон
const ZONES = [
  { max: 18.5, text: 'Дефицит',  color: '#60a5fa' },
  { max: 25,   text: 'Норма',    color: '#4ade80' },
  { max: 30,   text: 'Избыток',  color: '#facc15' },
  { max: Infinity, text: 'Ожирение', color: '#f87171' },
];

function calc() {
  const out = document.getElementById('out');
  const marker = document.getElementById('marker');
  const hRaw = parseFloat(document.getElementById('h').value);
  const wRaw = parseFloat(document.getElementById('w').value);

  if (!Number.isFinite(hRaw) || !Number.isFinite(wRaw) || hRaw <= 0 || wRaw <= 0) {
    out.textContent = 'Введите корректные рост и вес';
    out.className = 'error';
    marker.classList.remove('visible');
    return;
  }

  const h = hRaw / 100;
  const imt = wRaw / (h * h);
  const imtStr = imt.toFixed(1);

  const zone = ZONES.find(z => imt < z.max);

  out.textContent = `ИМТ: ${imtStr} (${zone.text})`;
  out.style.color = zone.color;
  out.className = '';

  // Позиция маркера: 0..100% с зажимом в границах шкалы
  const clamped = Math.max(SCALE_MIN, Math.min(SCALE_MAX, imt));
  const pos = ((clamped - SCALE_MIN) / (SCALE_MAX - SCALE_MIN)) * 100;
  marker.style.left = pos + '%';
  marker.classList.add('visible');
}

function resetOut() {
  const out = document.getElementById('out');
  const marker = document.getElementById('marker');
  out.textContent = 'Введите данные';
  out.style.color = '';
  out.className = '';
  marker.classList.remove('visible');
}

document.getElementById('h').addEventListener('input', resetOut);
document.getElementById('w').addEventListener('input', resetOut);
</script>

</body>
</html>
