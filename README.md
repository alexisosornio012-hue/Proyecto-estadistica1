<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Proyecto Estadística</title>

<style>
body{
    margin:0;
    font-family: 'Poppins', sans-serif;
    background: linear-gradient(135deg,#0f2027,#203a43,#2c5364);
    color:white;
}

header{
    text-align:center;
    padding:60px;
}

h1{
    font-size:40px;
}

section{
    padding:40px;
    margin:20px;
    background: rgba(255,255,255,0.05);
    border-radius:15px;
    box-shadow:0 0 20px rgba(0,0,0,0.3);
    transition:0.3s;
}

section:hover{
    transform:scale(1.03);
}

.card{
    display:flex;
    flex-wrap:wrap;
    gap:20px;
}

.box{
    flex:1;
    min-width:250px;
    padding:20px;
    background: rgba(255,255,255,0.1);
    border-radius:10px;
}

button{
    background:#00c6ff;
    border:none;
    padding:10px 20px;
    border-radius:10px;
    color:white;
    cursor:pointer;
}

footer{
    text-align:center;
    padding:20px;
    margin-top:30px;
    background:#000;
}
</style>
</head>

<body>

<header>
<h1>📊 Estadística Inferencial</h1>
<p>Prueba de hipótesis | Estimación puntual | Estimador insesgado</p>
</header>

<section>
<h2>📌 Prueba de hipótesis</h2>
<p>Es un método para tomar decisiones basado en datos.</p>

<div class="card">
<div class="box">
<h3>H₀</h3>
<p>No hay cambio</p>
</div>

<div class="box">
<h3>H₁</h3>
<p>Sí hay cambio</p>
</div>
</div>

<p><b>Ejemplo:</b> μ = 85</p>
</section>

<section>
<h2>📈 Estimación puntual</h2>
<p>Consiste en usar un valor para estimar un parámetro.</p>

<p><b>Fórmula:</b> x̄ = Σx / n</p>

<button onclick="calcular()">Calcular promedio</button>
<p id="resultado"></p>
</section>

<section>
<h2>📉 Estimador insesgado</h2>
<p>Un estimador es insesgado cuando no sobreestima ni subestima.</p>

<p>Ejemplo: la media muestral</p>
</section>

<section>
<h2>🧠 Problema</h2>
<p>Una empresa dice producir 100 piezas.</p>
<p>Muestra: 95</p>
<p>¿Se rechaza la hipótesis?</p>
</section>

<section>
<h2>🎮 Mini Quiz</h2>
<p>¿Qué es H₀?</p>
<button onclick="respuesta('correcto')">Hipótesis nula</button>
<button onclick="respuesta('incorrecto')">Hipótesis alternativa</button>
<p id="quiz"></p>
</section>

<footer>
<p>Proyecto de Estadística | Equipo</p>
</footer>

<script>
function calcular(){
    let datos=[80,85,90,88,92];
    let suma=datos.reduce((a,b)=>a+b,0);
    let promedio=suma/datos.length;
    document.getElementById("resultado").innerHTML="Promedio: "+promedio;
}

function respuesta(tipo){
    if(tipo=="correcto"){
        document.getElementById("quiz").innerHTML="✅ Correcto";
    }else{
        document.getElementById("quiz").innerHTML="❌ Incorrecto";
    }
}
</script>

</body>
</html>
