# CLIPMINTRO-Website-<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>ClipMintro | Creative Studio</title>

<link rel="stylesheet" href="style.css">

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">

<link rel="stylesheet"
href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.7.2/css/all.min.css">

</head>

<body>

<nav>

<div class="logo">

<img src="assets/logo.png">

<h2>ClipMintro</h2>

</div>

<ul>

<li><a href="#">Home</a></li>

<li><a href="#">Services</a></li>

<li><a href="#">Portfolio</a></li>

<li><a href="#">Pricing</a></li>

<li><a href="#">Contact</a></li>

</ul>

<a href="https://wa.me/919162421829" class="btn">
Book Now
</a>

</nav>

<section class="hero">

<div class="left">

<h1>
We Don't Just Edit Videos.
</h1>

<h2>
We Build Powerful Brands.
</h2>

<p>

Professional Video Editing • Motion Graphics • Thumbnail Design • Cinematography

</p>

<a href="https://wa.me/919162421829" class="heroBtn">

Start Your Project

</a>

</div>

<div class="right">

<img src="assets/founder.jpg">

</div>

</section>

<script src="script.js"></script>

</body>

</html>*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:'Poppins',sans-serif;
}

html{
scroll-behavior:smooth;
}

body{
background:#050505;
color:#fff;
overflow-x:hidden;
}

/* Navbar */

nav{
position:fixed;
top:0;
left:0;
width:100%;
display:flex;
justify-content:space-between;
align-items:center;
padding:20px 8%;
background:rgba(0,0,0,.65);
backdrop-filter:blur(15px);
z-index:1000;
}

.logo{
display:flex;
align-items:center;
gap:10px;
}

.logo img{
width:55px;
}

.logo h2{
color:#D4AF37;
font-size:28px;
font-weight:700;
}

nav ul{
display:flex;
gap:35px;
list-style:none;
}

nav ul li a{
text-decoration:none;
color:#fff;
font-weight:500;
transition:.3s;
}

nav ul li a:hover{
color:#D4AF37;
}

.btn{
padding:14px 30px;
background:#D4AF37;
color:#000;
border-radius:40px;
text-decoration:none;
font-weight:700;
transition:.4s;
}

.btn:hover{
transform:translateY(-4px);
box-shadow:0 0 30px #D4AF37;
}

/* Hero */

.hero{
min-height:100vh;
display:flex;
align-items:center;
justify-content:space-between;
padding:120px 8%;
}

.left{
max-width:600px;
}

.left h1{
font-size:65px;
line-height:1.1;
font-weight:800;
}

.left h2{
margin-top:15px;
font-size:42px;
color:#D4AF37;
}

.left p{
margin-top:25px;
font-size:20px;
line-height:35px;
color:#bbb;
}

.heroBtn{
display:inline-block;
margin-top:40px;
padding:18px 45px;
background:#D4AF37;
border-radius:50px;
text-decoration:none;
font-size:18px;
font-weight:700;
color:#000;
transition:.4s;
}

.heroBtn:hover{
transform:scale(1.05);
box-shadow:0 0 40px #D4AF37;
}

.right img{
width:430px;
border-radius:30px;
box-shadow:0 0 60px rgba(212,175,55,.35);
animation:float 4s ease-in-out infinite;
}

/* Animation */

@keyframes float{

0%{
transform:translateY(0px);
}

50%{
transform:translateY(-20px);
}

100%{
transform:translateY(0px);
}

}

/* Responsive */

@media(max-width:900px){

.hero{
flex-direction:column;
text-align:center;
}

.left h1{
font-size:45px;
}

.left h2{
font-size:30px;
}

.right img{
margin-top:50px;
width:320px;
}

nav ul{
display:none;
}

}