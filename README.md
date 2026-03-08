<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Heartopia Website</title>

<!-- Icons -->
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

<style>

body{
    margin:0;
    font-family:"Segoe UI", sans-serif;
    background-image:url("picture1.jpeg");
    background-size:cover;
    background-position:center;
    height:100vh;
    color:white;
    animation:fadeIn 1s ease;
}

/* Page transition */
@keyframes fadeIn{
    from{opacity:0;}
    to{opacity:1;}
}

/* Top scenery border */
.top-border{
    width:100%;
    height:80px;
    background-image:url("top-border.png");
    background-size:cover;
}

/* Bottom scenery border */
.bottom-border{
    position:fixed;
    bottom:0;
    width:100%;
    height:80px;
    background-image:url("bottom-border.png");
    background-size:cover;
}

/* Navigation */
nav{
    position:absolute;
    top:25px;
    right:40px;
}

/* Buttons */
nav a{
    text-decoration:none;
    color:white;
    margin-left:15px;
    padding:10px 18px;
    font-size:15px;
    border-radius:25px;
    background:rgba(0,0,0,0.45);
    border:1px solid rgba(255,255,255,0.3);
    transition:0.3s;
}

nav a:hover{
    background:rgba(255,255,255,0.25);
    transform:translateY(-2px);
}

/* Hero section */
.hero{
    text-align:center;
    margin-top:200px;
}

.hero h1{
    font-size:70px;
    letter-spacing:3px;
}

.hero p{
    font-size:20px;
}

/* Game style glowing title */
.hero h1{
    text-shadow:0 0 20px rgba(255,255,255,0.7);
}

</style>
</head>

<body>

<div class="top-border"></div>

<nav>
<a href="gameoverview.html"><i class="fa-solid fa-gamepad"></i> Game Overview</a>
<a href="exploration.html"><i class="fa-solid fa-map"></i> World Exploration</a>
<a href="social.html"><i class="fa-solid fa-users"></i> Social Interaction</a>
<a href="tips.html"><i class="fa-solid fa-lightbulb"></i> Tips & Fun Facts</a>
<a href="socials.html"><i class="fa-solid fa-share-nodes"></i> Socials</a>
</nav>
<link href="https://fonts.googleapis.com/css2?family=Press+Start+2P&display=swap" rel="stylesheet">

<style>
.hero h1 {
    font-family: 'Press Start 2P', cursive;
    font-size: 60px;
    letter-spacing: 2px;
    display: inline-block;
}

/* Each letter styling (rainbow outline) */
.hero h1 span {
    display: inline-block;
    color: white;
    -webkit-text-stroke: 2px;
    animation: bounce 1.5s ease-in-out infinite;
}

/* Rainbow outline per letter */
.hero h1 span:nth-child(odd)  { -webkit-text-stroke-color: #ff4d4d; }
.hero h1 span:nth-child(even) { -webkit-text-stroke-color: #4dd2ff; }

/* Bounce animation */
@keyframes bounce {
    0%, 100% { transform: translateY(0); }
    50% { transform: translateY(-12px); }
}
</style>

<style>
.title-img{
    width: 400px;   /* medium size */
    max-width: 90%;
    display: block;
    margin: 0 auto;
margin: 90px auto 0 auto;
}
</style>
<h1><img src="heartopiaa.png" alt="Heartopia" class="title-img"></h1>
    </h1>
    <p class="tagline">
        Explore, customize, and make friends in a beautiful virtual world.
    </p>
</div>
<style>
.tagline{
    text-align:center;
    font-size:12px;
    margin-top:10px;   /* smaller value = higher position */
    max-width:500px;
    margin-left:auto;
    margin-right:auto;
}
</style>
</div>

<div class="bottom-border"></div>

</body>
</html>
