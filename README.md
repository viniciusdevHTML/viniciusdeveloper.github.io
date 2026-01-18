<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<title>Vinícius Henrique - Desenvolvedor Futurista</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<style>

/* -------- RESET -------- */
body, html {
    margin: 0;
    padding: 0;
    font-family: 'Roboto Mono', monospace;
    background: #000;
    color: #0aff9d;
    overflow-x: hidden;
}

/* -------------------------- MATRIX BACKGROUND -------------------------- */

canvas#matrix {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    z-index: -5;
}

/* -------------------------- MENU GLASS FUTURISTA -------------------------- */

nav {
    position: fixed;
    top: 0;
    width: 100%;
    padding: 12px 0;
    background: rgba(0, 50, 20, 0.35);
    backdrop-filter: blur(12px);
    display: flex;
    justify-content: center;
    gap: 40px;
    z-index: 999;
    border-bottom: 1px solid rgba(0, 255, 150, 0.3);
}

nav a {
    text-decoration: none;
    color: #00ffbf;
    font-size: 18px;
    transition: 0.25s;
}

nav a:hover {
    text-shadow: 0 0 15px #0aff9d;
    transform: scale(1.1);
}

/* -------------------------- HEADER FUTURISTA -------------------------- */

header {
    padding-top: 120px;
    text-align: center;
}

h1 {
    font-size: 48px;
    color: #0aff9d;
    text-shadow: 0 0 25px #0aff9d;
}

/* DIGITAÇÃO REAL */
.typing {
    font-size: 26px;
    border-right: 3px solid #00ffbf;
    white-space: nowrap;
    overflow: hidden;
    width: 0;
    animation: typing 4s steps(30) forwards, blink 0.8s infinite;
}

@keyframes typing {
    to { width: 300px; }
}
@keyframes blink {
    50% { border-color: transparent; }
}

/* -------------------------- AVATAR / LOGO HOLOGRÁFICO -------------------------- */

.avatar {
    width: 160px;
    height: 160px;
    margin: 25px auto;
    background: linear-gradient(135deg, #00ffbf 0%, #0aff9d 100%);
    border-radius: 50%;
    box-shadow: 0 0 25px #00ffbf;
    animation: pulse 4s infinite alternate;
}

@keyframes pulse {
    0% { box-shadow: 0 0 20px #00ffbf; }
    100% { box-shadow: 0 0 45px #00ffc8; }
}

/* -------------------------- CONTAINER -------------------------- */

.container {
    width: 90%;
    max-width: 900px;
    margin: auto;
    margin-top: 40px;
}

/* -------------------------- TÍTULOS -------------------------- */

h2 {
    font-size: 28px;
    margin-top: 50px;
    color: #00ffc8;
    text-shadow: 0 0 12px #00ffc8;
}

/* -------------------------- CARDS 3D -------------------------- */

.card {
    background: rgba(0, 50, 20, 0.3);
    padding: 25px;
    margin: 20px 0;
    border-radius: 12px;
    border: 1px solid rgba(0,255,200,0.3);
    transition: 0.3s;
}

.card:hover {
    transform: translateY(-5px) scale(1.03);
    box-shadow: 0 0 25px #00ffc8;
}

/* -------------------------- BOTÃO NEON -------------------------- */

.btn {
    display: block;
    width: 320px;
    margin: 50px auto;
    background: #0aff9d;
    color: #000;
    padding: 18px;
    border-radius: 10px;
    text-align: center;
    font-size: 22px;
    font-weight: bold;
    text-decoration: none;
    box-shadow: 0 0 25px #0aff9d;
    transition: 0.3s;
}

.btn:hover {
    transform: scale(1.05);
    box-shadow: 0 0 40px #00ffc8;
}

/* -------------------------- FOOTER -------------------------- */

footer {
    text-align: center;
    margin: 60px 0;
    color: #0aff9d;
    opacity: 0.7;
}

</style>
</head>
<body>

<!-- MATRIX BACKGROUND -->
<canvas id="matrix"></canvas>

<!-- MENU -->
<nav>
    <a href="#sobre">Sobre</a>
    <a href="#habilidades">Habilidades</a>
    <a href="#projetos">Projetos</a>
    <a href="#contato">Contato</a>
</nav>

<header>
    <div class="avatar"></div>
    <h1>Vinícius Henrique</h1>
    <div class="typing">Desenvolvedor Futurista 👨‍💻⚡</div>
</header>

<div class="container">

<h2 id="sobre">Sobre Mim</h2>
<div class="card">
    Sou um programador apaixonado por tecnologia e inovação.  
    Minha missão é transformar ideias em sistemas, sites e códigos inteligentes.
</div>

<h2 id="habilidades">Habilidades</h2>
<div class="card">
    ✔ Programação em Python <br>
    ✔ Programação em Java <br>
    ✔ Programação em JavaScript <br>
    ✔ Programação em C# <br>
    ✔ HTML / CSS avançado <br>
    ✔ Bots e automações <br>
    ✔ Banco de dados SQL <br>
</div>

<h2 id="projetos">Projetos</h2>
<div class="card">
    ✔ Sites completos futuristas <br>
    ✔ Sistemas internos inteligentes <br>
    ✔ Bots automáticos <br>
    ✔ Dashboards avançados <br>
    ✔ Aplicações web modernas <br>
</div>

<h2 id="contato">Contato</h2>

<a class="btn"
href="https://wa.me/5541998954835?text=Olá,%20quero%20contratar%20seus%20serviços%20de%20programação.">
    CONTRATAR AGORA 🔥
</a>

</div>

<footer>
    © 2025 — Portfólio Futurista de Vinícius Henrique
</footer>

<!-- SCRIPT MATRIX -->
<script>
const canvas = document.getElementById("matrix");
const ctx = canvas.getContext("2d");

canvas.height = window.innerHeight;
canvas.width = window.innerWidth;

const chars = "ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789";
const matrix = chars.split("");

const fontSize = 14;
const columns = canvas.width / fontSize;

let drops = [];
for (let x = 0; x < columns; x++) drops[x] = 1;

function draw() {
    ctx.fillStyle = "rgba(0, 0, 0, 0.06)";
    ctx.fillRect(0, 0, canvas.width, canvas.height);

    ctx.fillStyle = "#0aff9d";
    ctx.font = fontSize + "px monospace";

    for (let i = 0; i < drops.length; i++) {
        let text = matrix[Math.floor(Math.random() * matrix.length)];
        ctx.fillText(text, i * fontSize, drops[i] * fontSize);

        if (drops[i] * fontSize > canvas.height && Math.random() > 0.95)
            drops[i] = 0;

        drops[i]++;
    }
}

setInterval(draw, 35);
</script>

</body>
</html>
