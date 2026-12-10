# Dear-manjushree
My Romantic Proposal Website ❤️

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>A Little Surprise ❤️</title>

<style>
*{box-sizing:border-box}

body{
 margin:0;
 min-height:100vh;
 background:linear-gradient(145deg,#210817,#590d35,#180b24);
 color:white;
 font-family:Georgia,serif;
 text-align:center;
 overflow-x:hidden;
 display:flex;
 justify-content:center;
 align-items:center;
 padding:20px;
}

.heart{
 position:fixed;
 bottom:-30px;
 color:#ff7da9;
 font-size:22px;
 animation:float 7s linear infinite;
 pointer-events:none;
 z-index:1;
}

@keyframes float{
 to{
  transform:translateY(-110vh) rotate(360deg);
  opacity:0;
 }
}

.container{
 width:100%;
 max-width:430px;
 position:relative;
 z-index:2;
}

h1{color:#ffb5d0;font-size:30px}
p{line-height:1.8;color:#ffe3ee}

.gift{
 font-size:95px;
 cursor:pointer;
 animation:bounce 1.5s infinite;
}

@keyframes bounce{
 50%{transform:translateY(-12px)}
}

button{
 border:0;
 border-radius:30px;
 padding:14px 25px;
 margin:9px;
 background:#ff6b9d;
 color:white;
 font-size:16px;
 cursor:pointer;
 box-shadow:0 5px 20px #ff6b9d55;
}

button:active{transform:scale(.96)}

.hidden{display:none}

.card{
 background:#ffffff12;
 border:1px solid #ffb5d055;
 border-radius:22px;
 padding:25px;
 backdrop-filter:blur(8px);
 box-shadow:0 10px 35px #0005;
}

.envelope{
 font-size:75px;
 cursor:pointer;
 animation:bounce 1.5s infinite;
}

.letter{
 background:#fff0f5;
 color:#712344;
 padding:24px;
 border-radius:15px;
 line-height:1.9;
 animation:appear 1s;
 max-height:80vh;
 overflow-y:auto;
 scrollbar-width:thin;
 scrollbar-color:#e77da5 #fff0f5;
}

.letter p{
 color:#712344;
 text-align:left;
 font-size:15px;
}

.letter h2{
 color:#c2185b;
 font-size:21px;
}

.letter h3{color:#c2185b}

@keyframes appear{
 from{opacity:0;transform:translateY(20px)}
 to{opacity:1;transform:translateY(0)}
}

.yes{background:#e91e63}
.time{background:#6b527b}
.rose{font-size:25px}

.music-btn{
 background:#8e416c;
 font-size:14px;
}

</style>
</head>

<body>

<!-- BACKGROUND MUSIC -->
<audio id="bgMusic" loop preload="auto">
 <source src="love-song.mp3" type="audio/mpeg">
</audio>

<div class="container">

<!-- START PAGE -->

<div id="start" class="card">

 <div class="rose">🌹 ❤️ 🌹</div>

 <h1>A Little Surprise For You</h1>

 <p>I have something special to tell you...</p>

 <div class="gift" onclick="openGift()">🎁</div>

 <button onclick="openGift()">Open Your Gift ❤️</button>

 <p style="font-size:12px">
 Made with lots of love 💗
 </p>

</div>


<!-- ENVELOPE PAGE -->

<div id="envelope" class="card hidden">

 <h1>Just For You ❤️</h1>

 <p>There is something inside this letter...</p>

 <div class="envelope" onclick="openLetter()">💌</div>

 <button onclick="openLetter()">Open My Letter</button>

 <br>

 <button class="music-btn" onclick="toggleMusic()">
 🎵 Music ON / OFF
 </button>

</div>


<!-- LOVE LETTER -->

<div id="letter" class="hidden">

<div class="letter">

 <div style="font-size:35px">🌹❤️🌹</div>

 <h2>❤️ My Dear Manjushree ❤️</h2>

 <p>

 Manjushree, tomar deowa 40 diner somoyta aaj sesh holo.
 Sotti bolte, ami jani na kivabe tomake amar moner sob kotha
 bojhabo, kivabe amar valobasha prokash korbo.

 <br><br>

 Tomar sathe kotha bolte bolte kokhon je tumi amar eto ta
 special hoye gecho, ami nijeo bujhte parini. Tomar sathe
 kotha bola, tomar rag, tomar oviman, tomar hashi—sob kichhui
 amar kache khub priyo. Tomar choto choto kothagulo-o amar
 kache onek special.

 <br><br>

 Ami jani na tomar jibone ami koto ta important, kintu tumi
 amar kache onek beshi important. Ami chai tomar valo thakar
 ekta karon hote, tomar mukhe hashi futiye tulte. Tomar kharap
 somoye tomar pashe thakte, tomar valo somoye tomar sathe
 khushi vag kore nite.

 <br><br>

 Ami perfect noi, hoyto sobsomoy sobkichu thikthak korte
 parbo na. Hoyto majhe majhe vul korbo, kintu tomake bojhar,
 tomar feelings-ke respect korar ar amader relationship-ta
 sundor kore rakhar chesta kokhono bondho korbo na.

 <br><br>

 Manjushree, ami tomake khub, khub, khub valobashi. ❤️
 Ami chai ei valobasha sudhu aajker jonno noy, amader
 jiboner protita sundor muhurter songi hoye thakuk.

 </p>

 <h2>I LOVE YOU SO MUCH, BABY! ❤️🥺</h2>

 <p>

 Ar baby, tomake amar ekta kotha bolte chai. Tumio amake
 ektu bujhe nio. Hoyto ami sobsomoy tomake beshi somoy dite
 parbo na, hoyto kajer jonno busy thakbo. Kintu bisshash koro,
 ami ja kichu korbo, sob amader vobisshoter kotha bhebei korbo.

 <br><br>

 Ami chai vobisshote amra dujone valo thaki, tomake sukhe
 rakhte pari, tomar choto-boro sob shopno puron korte pari.
 Ami chai ekdin tomar sathe mile amader dekha shopnogulo
 sotti korte.

 <br><br>

 Hajar byastotar moddheo tomake valobashbo, tomar kotha
 mone korbo, ar tomar pashe thakar chesta korbo.

 <br><br>

 Sudhu tumio amar pashe theko, amake bujho, amar upor
 bisshash rekho. Amra dujone mile sobkichu sundor kore
 gore tulbo.

 </p>

 <h2>Once Again, I LOVE YOU SO MUCH, MANJUSHREE! ❤️</h2>

 <h3>
 Forever Yours,<br>
 Suvo ❤️
 </h3>

 <hr style="border:1px solid #f3b4cb">

 <h2>Will You Be Mine? 🥺❤️</h2>

 <button class="yes" onclick="answerYes()">
 YES ❤️
 </button>

 <button class="time" onclick="answerTime()">
 I Need Time 🥺
 </button>

 <br>

 <button class="music-btn" onclick="toggleMusic()">
 🎵 Music ON / OFF
 </button>

</div>
</div>


<!-- RESULT PAGE -->

<div id="result" class="card hidden">

 <div style="font-size:65px">💖🌹💖</div>

 <h1 id="resultTitle">Thank You ❤️</h1>

 <p id="resultText"></p>

 <button class="music-btn" onclick="toggleMusic()">
 🎵 Music ON / OFF
 </button>

</div>

</div>


<script>

// OPEN GIFT AND START MUSIC

function openGift(){

 document.getElementById('start').classList.add('hidden');

 document.getElementById('envelope').classList.remove('hidden');

 const music=document.getElementById('bgMusic');

 music.volume=0.5;

 music.play().catch(()=>{
  console.log("Tap the music button to start music.");
 });

}


// OPEN LETTER

function openLetter(){

 document.getElementById('envelope').classList.add('hidden');

 document.getElementById('letter').classList.remove('hidden');

 window.scrollTo(0,0);

}


// MUSIC ON / OFF

function toggleMusic(){

 const music=document.getElementById('bgMusic');

 if(music.paused){

  music.play().catch(()=>{
   alert("Please check your music file.");
  });

 }else{

  music.pause();

 }

}


// YES BUTTON

function answerYes(){

 showResult(
  "You Made My Day! ❤️",
  "Thank you for making this moment so special. Let's begin a beautiful journey together! 🌹"
 );

}


// TIME BUTTON

function answerTime(){

 showResult(
  "Take Your Time ❤️",
  "There is no pressure. Your feelings and your decision matter. Take all the time you need. 🌷"
 );

}


// SHOW RESULT

function showResult(title,message){

 document.getElementById('letter').classList.add('hidden');

 document.getElementById('result').classList.remove('hidden');

 document.getElementById('resultTitle').innerText=title;

 document.getElementById('resultText').innerText=message;

 window.scrollTo(0,0);

}


// FLOATING HEARTS

function makeHeart(){

 const h=document.createElement('div');

 h.className='heart';

 h.innerHTML=['❤️','💕','💗','🌸','💖'][
  Math.floor(Math.random()*5)
 ];

 h.style.left=Math.random()*100+'vw';

 h.style.animationDuration=(4+Math.random()*5)+'s';

 document.body.appendChild(h);

 setTimeout(()=>h.remove(),9000);

}

setInterval(makeHeart,450);

</script>

</body>
</html>
