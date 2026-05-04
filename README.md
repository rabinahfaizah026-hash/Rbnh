# Rbnh <!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<title>Pilih Jawaban 😄</title>
<style>
    body {
        font-family: Arial, sans-serif;
        text-align: center;
        background: linear-gradient(135deg, #ffe6f0, #e6f7ff);
        height: 100vh;
        margin: 0;
        overflow: hidden;
    }

    h1 {
        margin-top: 60px;
        color: #333;
    }

    .container {
        position: relative;
        width: 100%;
        height: 60vh;
    }

    button {
        padding: 15px 30px;
        font-size: 18px;
        border: none;
        border-radius: 12px;
        cursor: pointer;
        transition: 0.3s;
        position: absolute;
    }

    #yes {
        background-color: #4CAF50;
        color: white;
        left: 40%;
        top: 50%;
        transform: scale(1);
    }

    #no {
        background-color: #ff4d4d;
        color: white;
        left: 55%;
        top: 50%;
    }

    #result {
        margin-top: 30px;
        font-size: 24px;
        font-weight: bold;
        color: #444;
    }
</style>
</head>
<body>

<h1>Mau jadi orang sukses? 😎</h1>

<div class="container">
    <button id="yes">YES</button>
    <button id="no">NO</button>
</div>

<div id="result"></div>

<script>
let yesBtn = document.getElementById("yes");
let noBtn = document.getElementById("no");
let result = document.getElementById("result");

let yesScale = 1;
let noScale = 1;
let maxScale = 3; // batas maksimal YES
let minScale = 0.5; // batas minimal NO

noBtn.addEventListener("mouseover", function() {
    // pindah posisi random
    let x = Math.random() * (window.innerWidth - 100);
    let y = Math.random() * (window.innerHeight - 100);

    noBtn.style.left = x + "px";
    noBtn.style.top = y + "px";

    // YES membesar (ada batas)
    if (yesScale < maxScale) {
        yesScale += 0.2;
        yesBtn.style.transform = "scale(" + yesScale + ")";
    }

    // NO mengecil (ada batas)
    if (noScale > minScale) {
        noScale -= 0.1;
        noBtn.style.transform = "scale(" + noScale + ")";
    }
});

yesBtn.addEventListener("click", function() {
    result.innerHTML = "Mantap! Kamu pasti bisa 💪🔥";
});
</script>

</body>
</html>
