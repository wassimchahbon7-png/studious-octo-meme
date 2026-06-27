# studious-octo-meme
مشروع ديلي هوةً نقد فيروس
<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="UTF-8">
<title>تحدي الذكاء</title>
<style>
body{
font-family:Arial;
background:#111;
color:white;
text-align:center;
padding:30px;
}
.box{
background:#222;
padding:20px;
border-radius:15px;
max-width:600px;
margin:auto;
}
button{
padding:10px 20px;
margin-top:15px;
font-size:18px;
cursor:pointer;
}
</style>
</head>
<body>

<div class="box" id="game">
<h2>👋 مرحبا أخويا سيمو</h2>

<p>أنا تيق فيك، خدم على راسك وراني كنشوف فيك الطموح.</p>

<h3>السؤال الأول</h3>

<p>شنو كتعني VPN؟</p>

<button onclick="next(1)">A. برنامج للرسم</button><br><br>
<button onclick="next(2)">B. شبكة خاصة افتراضية</button><br><br>
<button onclick="next(3)">C. لعبة</button><br><br>
<button onclick="next(4)">D. متصفح</button>

</div>

<script>
function next(x){

if(x==2){

document.getElementById("game").innerHTML=`
<h2>السؤال الثاني</h2>

<p>شنو هي أقوى كلمة سر؟</p>

<button onclick="end(1)">123456</button><br><br>

<button onclick="end(2)">password</button><br><br>

<button onclick="end(3)">Cheahbon2026</button><br><br>

<button onclick="end(4)">كلمة سر طويلة وعشوائية</button>

`;

}else{

alert("❌ جواب خاطئ، حاول مرة أخرى.");

}

}

function end(x){

if(x==4){

document.getElementById("game").innerHTML=`
<h1>🎉 مبروك أخويا سيمو 🎉</h1>

<p>جاوبتي مزيان.</p>

<p>خدم على راسك وقرا مزيان، وإذا كنت مهتم بالأمن السيبراني تعلمه بطريقة قانونية وأخلاقية، وإن شاء الله توصل لأهدافك. 🚀</p>
`;

}else{

alert("❌ جواب خاطئ.");

}

}
</script>

</body>
</html>
