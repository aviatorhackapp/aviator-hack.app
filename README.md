<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Smart Check</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<style>
body {
  margin: 0;
  font-family: Arial;
  background: #020617;
  color: white;
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
}

.box {
  background: #0f172a;
  padding: 30px;
  border-radius: 15px;
  width: 350px;
  text-align: center;
}

input {
  width: 100%;
  padding: 12px;
  margin: 15px 0;
  border-radius: 10px;
  border: none;
  background: #020617;
  color: white;
}

button {
  width: 100%;
  padding: 12px;
  border: none;
  border-radius: 10px;
  background: #3b82f6;
  color: white;
  cursor: pointer;
}

.loader {
  margin: 15px auto;
  border: 3px solid #1e293b;
  border-top: 3px solid #3b82f6;
  border-radius: 50%;
  width: 25px;
  height: 25px;
  animation: spin 1s linear infinite;
  display: none;
}

@keyframes spin {
  100% { transform: rotate(360deg); }
}

.result {
  margin-top: 15px;
}
</style>
</head>

<body>

<div class="box">
  <h2>Check Service</h2>
  <input id="input" placeholder="Email / Username / Phone">
  <button onclick="check()">Check</button>

  <div class="loader" id="loader"></div>
  <div class="result" id="result"></div>
</div>

<script>
function detectType(value) {
  if (value.includes("@")) return "email";
  if (!isNaN(value)) return "phone";
  return "username";
}

function fakeDatabase(value) {
  const badList = ["admin", "test", "123456", "user"];
  const goodList = ["alex", "john", "demo@mail.com"];

  if (badList.includes(value.toLowerCase())) {
    return "bad";
  }

  if (goodList.includes(value.toLowerCase())) {
    return "good";
  }

  if (value.length < 5) return "bad";
  if (value.length > 10) return "good";

  return "unknown";
}

function check() {
  const input = document.getElementById("input").value.trim();
  const loader = document.getElementById("loader");
  const result = document.getElementById("result");

  result.innerHTML = "";

  if (!input) {
    result.innerHTML = "❗ Enter data";
    return;
  }

  const type = detectType(input);

  loader.style.display = "block";

  setTimeout(() => {
    loader.style.display = "none";

    const status = fakeDatabase(input);

    let text = "";

    if (status === "good") {
      text = "✅ Found (" + type + ")";
    } else if (status === "bad") {
      text = "❌ Issue detected (" + type + ")";
    } else {
      text = "⚠️ No data (" + type + ")";
    }

    result.innerHTML = text;

  }, 1500);
}
</script>

</body>
</html>
