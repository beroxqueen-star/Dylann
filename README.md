<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Happy Birthday Atylea ❤️</title>

<style>
body {
    margin: 0;
    font-family: Arial;
    background: linear-gradient(to bottom, #ffeaa7, #fab1a0);
    text-align: center;
    overflow-x: hidden;
}

h1 {
    margin-top: 40px;
    font-size: 32px;
}

p {
    padding: 0 20px;
}

button {
    padding: 12px 20px;
    border: none;
    border-radius: 10px;
    background: #fff;
    margin-top: 20px;
    cursor: pointer;
}

/* gallery */
.gallery img {
    width: 80%;
    max-width: 300px;
    border-radius: 15px;
    margin: 10px;
}

/* hidden */
.hidden {
    display: none;
}

/* duck animation */
.duck {
    position: fixed;
    bottom: 0;
    font-size: 40px;
    animation: float 6s linear infinite;
}

@keyframes float {
    0% { transform: translateY(0); }
    50% { transform: translateY(-50px); }
    100% { transform: translateY(0); }
}
</style>
</head>

<body>

<h1>Happy Birthday, Atylea Qistina 🐥💛</h1>

<p>
You make my life better every day.  
I appreciate you.  
I love you.  
</p>

<button onclick="startSurprise()">Click for surprise 🎁</button>

<div id="content" class="hidden">

    <h2>For You 💌</h2>
    <p>
    Happy birthday sayang.  
    Thank you for staying.  
    I will always be here for you.  
    </p>

    <h2>Our Memories 📸</h2>

    <div class="gallery">
        <img src="img1.jpg">
        <img src="img2.jpg">
        <img src="img3.jpg">
    </div>

    <button onclick="showLove()">Press me 🐥</button>

    <div id="loveMsg" class="hidden">
        <p>
        You are my favourite person.  
        I choose you every day. 💛  
        </p>
    </div>

</div>

<!-- ducks -->
<div class="duck" style="left:10%">🐥</div>
<div class="duck" style="left:40%">🐥</div>
<div class="duck" style="left:70%">🐥</div>

<!-- music -->
<audio id="song" loop>
    <source src="pulang.mp3" type="audio/mpeg">
</audio>

<script>
function startSurprise() {
    document.getElementById("content").style.display = "block";
    document.getElementById("song").play();
}

function showLove() {
    document.getElementById("loveMsg").style.display = "block";
}
</script>

</body>
</html>
