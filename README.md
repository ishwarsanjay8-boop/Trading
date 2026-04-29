<!DOCTYPE html>
<html>
<head>
  <title>TradeGuru AI</title>
</head>
<body>
  <h1>Trading AI Signal</h1>
  
  <input id="pair" placeholder="BTC/USDT">
  <select id="timeframe">
    <option>5m</option>
    <option>15m</option>
    <option>1h</option>
  </select>
  
  <button onclick="getSignal()">Get Signal</button>
  
  <p id="result"></p>

<script>
async function getSignal() {
  let pair = document.getElementById("pair").value;
  let tf = document.getElementById("timeframe").value;

  let res = await fetch("YOUR_API_URL", {
    method: "POST",
    headers: {
      "Content-Type": "application/json"
    },
    body: JSON.stringify({
      pair: pair,
      timeframe: tf
    })
  });

  let data = await res.json();
  document.getElementById("result").innerText = data.signal;
}
</script>
</body>
</html># Trading
Free ai signal
