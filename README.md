index.html <!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Para ti 💙</title>

<style>
body{
  display:flex;
  justify-content:center;
  align-items:center;
  height:100vh;
  background:#0f1e3a;
  margin:0;
  font-family:Arial, sans-serif;
}

.card{
  width:260px;
  height:180px;
  perspective:1000px;
  cursor:pointer;
}

.card-inner{
  width:100%;
  height:100%;
  transition:transform 0.8s;
  transform-style:preserve-3d;
}

.card.flipped .card-inner{
  transform:rotateY(180deg);
}

.card-face{
  position:absolute;
  width:100%;
  height:100%;
  backface-visibility:hidden;
  border-radius:16px;
  display:flex;
  justify-content:center;
  align-items:center;
  text-align:center;
  padding:20px;
}

.front{
  background:#1f3c88;
  color:white;
}

.back{
  background:#ffccd5;
  color:#4a0e1f;
  transform:rotateY(180deg);
}

h2{margin:0;}
</style>
</head>

<body>

<div class="card" onclick="this.classList.toggle('flipped')">
  <div class="card-inner">
    <div class="card-face front">
      <h2>Ganaste 💙<br>Toca aquí</h2>
    </div>
    <div class="card-face back">
      <h2>Te amo con todo mi corazón 💖</h2>
    </div>
  </div>
</div>

</body>
</html>
