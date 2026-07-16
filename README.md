<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>عيد ميلاد أمي ❤️</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Tahoma,sans-serif;
}

body{
    background:#d60000;
    overflow:hidden;
    display:flex;
    justify-content:center;
    align-items:center;
    height:100vh;
    color:white;
    text-align:center;
}

.container{
    z-index:2;
}

h1{
    font-size:45px;
    margin-bottom:20px;
    text-shadow:2px 2px 8px black;
}

p{
    font-size:22px;
    margin-bottom:30px;
}

button{
    background:white;
    color:#d60000;
    border:none;
    padding:15px 35px;
    font-size:22px;
    border-radius:40px;
    cursor:pointer;
    transition:0.3s;
    font-weight:bold;
}

button:hover{
    transform:scale(1.08);
}

#msg{
    margin-top:25px;
    font-size:28px;
    display:none;
    animation:fade 1s;
}

@keyframes fade{
from{opacity:0;}
to{opacity:1;}
}

.heart{
    position:absolute;
    color:#ffb3c6;
    font-size:30px;
    animation:fall 4s linear forwards;
}

@keyframes fall{
0%{
    transform:translateY(-100px) rotate(0deg);
    opacity:1;
}
100%{
    transform:translateY(110vh) rotate(360deg);
    opacity:0;
}
}
</style>
</head>

<body>

<div class="container">

<h1>❤️ بحبك يا أمي ❤️</h1>

<p>
يا أغلى حاجة في حياتي 🌹<br>
كل سنة وإنتي طيبة وبخير وسعادة.<br>
ربنا يخليكي ليا ويديم ضحكتك. ❤️
</p>

<button onclick="love()">
اضغطي هنا يا أمي ❤️
</button>

<div id="msg">
💖 أنتي أحلى حد في حياتي 💖<br>
ومش هستغنى عنك ولا هزعلك أبداً ❤️🌹
</div>

</div>

<script>
function opinion(){

let answer = confirm("هل المفاجأة حلوة؟ ❤️");

let msg = document.getElementById("opinionMsg");

msg.style.display = "block";

if(answer){
    msg.innerHTML = "😂❤ حبيبتي تسلمي لي والله ❤😂";
}else{
    msg.innerHTML = "😂 مـاشي يا ستي اللي انتي شايفاه... بس مفيش عيدية السنادي 😂";
}

}

function love(){
const colors = ["red", "white", "#00ff66", "#00aaff"];

for(let i=0;i<80;i++){

    let heart=document.createElement("div");

    heart.className="heart";

    heart.innerHTML="❤️";

    heart.style.color = colors[Math.floor(Math.random()*colors.length)];

    heart.style.left=Math.random()*100+"vw";

    heart.style.animationDuration=(2+Math.random()*3)+"s";

    heart.style.fontSize=(20+Math.random()*30)+"px";

    document.body.appendChild(heart);

    setTimeout(()=>{
        heart.remove();
    },5000);
}

document.getElementById("msg").style.display="block";

for(let i=0;i<80;i++){

let heart=document.createElement("div");

heart.className="heart";

heart.innerHTML="❤️";

heart.style.left=Math.random()*100+"vw";

heart.style.animationDuration=(2+Math.random()*3)+"s";

heart.style.fontSize=(20+Math.random()*30)+"px";

document.body.appendChild(heart);

setTimeout(()=>{
heart.remove();
},5000);

}

}

</script>

</body>
</html>
