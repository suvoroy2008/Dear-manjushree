# Dear-manjushree
My Romantic Proposal Website ❤️
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>A Little Surprise ❤️</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  min-height: 100vh;
  background: linear-gradient(145deg, #210817, #590d35, #180b24);
  color: white;
  font-family: Georgia, serif;
  text-align: center;
  padding: 20px;
  display: flex;
  justify-content: center;
  align-items: center;
  overflow-x: hidden;
}

.container {
  width: 100%;
  max-width: 430px;
  position: relative;
  z-index: 2;
}

.card {
  background: rgba(255,255,255,0.07);
  border: 1px solid rgba(255,181,208,0.3);
  border-radius: 24px;
  padding: 25px 18px;
  box-shadow: 0 10px 35px rgba(0,0,0,0.3);
  backdrop-filter: blur(8px);
}

h1 {
  color: #ffb5d0;
  font-size: clamp(27px, 7vw, 34px);
}

h2, h3 {
  color: #c2185b;
}

p {
  line-height: 1.8;
  color: #ffe3ee;
}

.rose {
  font-size: 30px;
}

.gift {
  font-size: 100px;
  cursor: pointer;
  margin: 25px 0;
  animation: bounce 1.5s infinite;
}

.envelope {
  font-size: 85px;
  cursor: pointer;
  margin: 25px 0;
  animation: bounce 1.5s infinite;
}

@keyframes bounce {
  50% {
    transform: translateY(-12px);
  }
}

button {
  border: none;
  border-radius: 30px;
  padding: 15px 25px;
  margin: 9px;
  background: #ff4f91;
  color: white;
  font-size: 16px;
  font-family: Georgia, serif;
  cursor: pointer;
  box-shadow: 0 5px 20px rgba(255,79,145,0.3);
  transition: transform 0.2s;
}

button:active {
  transform: scale(0.95);
}

button:focus-visible {
  outline: 3px solid white;
  outline-offset: 4px;
}

.yes {
  background: #e91e63;
}

.time {
  background: #79558d;
}

.hidden {
  display: none !important;
}

.letter {
  background: #fff0f5;
  color: #712344;
  padding: 24px 18px;
  border-radius: 18px;
  line-height: 1.9;
  text-align: center;
  max-height: 80vh;
  overflow-y: auto;
  animation: appear 0.8s ease;
}

.letter p {
  color: #712344;
  text-align: left;
  font-size: 15px;
}

.letter h2 {
  font-size: 21px;
}

.letter h3 {
  color: #c2185b;
}

@keyframes appear {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

#result {
  animation: appear 0.8s ease;
}

.floating-heart {
  position: fixed;
  bottom: -35px;
  color: #ff7da9;
  font-size: 22px;
  pointer-events: none;
  z-index: 1;
  animation: float 7s linear forwards;
}

@keyframes float {
  to {
    transform: translateY(-110vh) rotate(360deg);
    opacity: 0;
  }
}

@media (max-width: 380px) {
  body {
    padding: 12px;
  }

  .card {
    padding: 20px 12px;
  }

  button {
    font-size: 14px;
  }
}

@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    scroll-behavior: auto !important;
  }
}
</style>
</head>

<body>

<div class="container">

  <!-- START PAGE -->

  <section id="start" class="card">

    <div class="rose">🌹 ❤️ 🌹</div>

    <h1>A Little Surprise For You</h1>

    <p>I have something special to tell you...</p>

    <div class="gift" aria-hidden="true">🎁</div>

    <button type="button" onclick="openGift()">
      Open Your Gift ❤️
    </button>

    <p style="font-size:13px">
      Made with lots of love 💗
    </p>

  </section>


  <!-- ENVELOPE PAGE -->

  <section id="envelope" class="card hidden">

    <div class="rose">🌹❤️🌹</div>

    <h1>Just For You ❤️</h1>

    <p>There is something inside this letter...</p>

    <div class="envelope" aria-hidden="true">💌</div>

    <button type="button" onclick="openLetter()">
      Open My Letter ❤️
    </button>

  </section>


  <!-- LOVE LETTER -->

  <section id="letter" class="hidden">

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

      <h2>
        Once Again, I LOVE YOU SO MUCH, MANJUSHREE! ❤️
      </h2>

      <h3>
        Forever Yours,<br>
        Suvo ❤️
      </h3>

      <hr style="border:1px solid #f3b4cb">

      <h2>Will You Be Mine? 🥺❤️</h2>

      <button class="yes" type="button" onclick="answerYes()">
        YES ❤️
      </button>

      <button class="time" type="button" onclick="answerTime()">
        I Need Time 🥺
      </button>

    </div>

  </section>


  <!-- RESULT PAGE -->

  <section id="result" class="card hidden">

    <div style="font-size:65px">💖🌹💖</div>

    <h1 id="resultTitle">Thank You ❤️</h1>

    <p id="resultText"></p>

    <p>🌹 Made with love by Suvo 🌹</p>

  </section>

</div>


<script>

// OPEN GIFT

function openGift() {

  document.getElementById("start").classList.add("hidden");

  document.getElementById("envelope").classList.remove("hidden");

  window.scrollTo(0, 0);

}


// OPEN LETTER

function openLetter() {

  document.getElementById("envelope").classList.add("hidden");

  document.getElementById("letter").classList.remove("hidden");

  window.scrollTo(0, 0);

}


// YES BUTTON

function answerYes() {

  showResult(
    "You Made My Day! ❤️",
    "Thank you for making this moment so special. Let's begin a beautiful journey together! 🌹"
  );

}


// I NEED TIME BUTTON

function answerTime() {

  showResult(
    "Take Your Time ❤️",
    "There is no pressure. Your feelings and your decision matter. Take all the time you need. 🌷"
  );

}


// SHOW RESULT

function showResult(title, message) {

  document.getElementById("letter").classList.add("hidden");

  document.getElementById("result").classList.remove("hidden");

  document.getElementById("resultTitle").textContent = title;

  document.getElementById("resultText").textContent = message;

  window.scrollTo(0, 0);

}


// FLOATING HEARTS

function makeHeart() {

  if (window.matchMedia("(prefers-reduced-motion: reduce)").matches) {
    return;
  }

  const heart = document.createElement("div");

  heart.className = "floating-heart";

  const hearts = ["❤️", "💕", "💗", "🌸", "💖"];

  heart.textContent = hearts[Math.floor(Math.random() * hearts.length)];

  heart.style.left = Math.random() * 100 + "vw";

  heart.style.animationDuration = (4 + Math.random() * 5) + "s";

  document.body.appendChild(heart);

  heart.addEventListener("animationend", function() {
    heart.remove();
  });

}


// CREATE HEARTS

setInterval(makeHeart, 700);

</script>

</body>
</html>
