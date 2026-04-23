<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<title>Pra Você ❤️</title>

<style>
body{
    margin:0;
    font-family: Arial;
    background: linear-gradient(135deg,#ff758c,#ff7eb3);
    color:white;
    text-align:center;
}

.container{
    padding:50px 20px;
}

h1{
    font-size:40px;
}

p{
    font-size:20px;
    max-width:600px;
    margin:20px auto;
}

.fotos{
    display:flex;
    justify-content:center;
    gap:20px;
    flex-wrap:wrap;
    margin-top:30px;
}

.fotos img{
    width:250px;
    height:250px;
    object-fit:cover;
    border-radius:20px;
    box-shadow:0 10px 25px rgba(0,0,0,0.3);
    transition:0.3s;
}

.fotos img:hover{
    transform:scale(1.05);
}

button{
    padding:15px 25px;
    border:none;
    border-radius:20px;
    background:white;
    color:#ff4d6d;
    font-size:18px;
    cursor:pointer;
    margin-top:20px;
}
</style>
</head>

<body>

<!-- BOTÃO DA MÚSICA -->
<button onclick="tocarMusica()">
💖 Clique aqui antes de ver 💖
</button>

<audio id="musica" loop>
    <source src="musica.mp3" type="audio/mpeg">
</audio>

<script>
function tocarMusica(){
    let musica = document.getElementById("musica");
    musica.play();
}
</script>
    <h1>❤️ Pra Você ❤️</h1>

    <p>
        Desde que você entrou na minha vida, tudo ficou mais bonito.
        Eu amo cada momento ao seu lado e quero viver muito mais com vc , muitas vezes 
       não consigo me expressar mais quero que saiba que amo vc mais do que imagina , vc e tudo  
    </p>

    <div class="fotos">
        <img src="foto1.jpg">
        <img src="foto2.jpg">
        <img src="foto3.jpg">
    </div>
</div>

</body>
</html>
