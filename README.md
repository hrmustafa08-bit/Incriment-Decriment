<!DOCTYPE html>
<html>
<head>
  <title>Counter App</title>
  <style>
    body {
      text-align: center;
      font-family: Arial;
      margin-top: 100px;
    }

    h1 {
      font-size: 60px;
    }

    button {
      padding: 10px 20px;
      font-size: 20px;
      margin: 5px;
      cursor: pointer;
    }
  </style>
</head>
<body>

  <h1 id="count">0</h1>

  <button onclick="increase()">+</button>
  <button onclick="decrease()">-</button>
  <button onclick="reset()">Reset</button>

<script>

let number = 0;

function increase() {
  number++;
  document.getElementById("count").innerText = number;
}

function decrease() {
  number--;
  document.getElementById("count").innerText = number;
}

function reset() {
  number = 0;
  document.getElementById("count").innerText = number;
}

</script>

</body>
</html>
