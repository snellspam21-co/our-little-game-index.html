# our-little-game-index.html
```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Our Little Game 💕</title>

<style>
* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}

body {
    font-family: Arial, sans-serif;
    background: linear-gradient(135deg, #ffd6e7, #e8d7ff);
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    overflow-x: hidden;
}

.container {
    width: 90%;
    max-width: 700px;
    background: rgba(255,255,255,0.9);
    padding: 35px;
    border-radius: 30px;
    box-shadow: 0 15px 40px rgba(0,0,0,0.15);
    text-align: center;
    position: relative;
}

h1 {
    color: #ff4f91;
    margin-bottom: 15px;
}

h2 {
    margin: 20px 0;
    color: #555;
}

p {
    color: #666;
    margin: 12px 0;
    line-height: 1.6;
}

button {
    border: none;
    padding: 14px 24px;
    margin: 8px;
    border-radius: 25px;
    background: #ff6fa5;
    color: white;
    font-size: 16px;
    cursor: pointer;
    transition: 0.3s;
}

button:hover {
    transform: scale(1.08);
    background: #ff4789;
}

.option {
    display: block;
    width: 90%;
    margin: 12px auto;
    background: #f7d5e4;
    color: #444;
}

.option:hover {
    background: #ffc0d9;
}

.hidden {
    display: none;
}

.heart {
    position: fixed;
    font-size: 25px;
    animation: fall 5s linear infinite;
    pointer-events: none;
}

@keyframes fall {
    0% {
        transform: translateY(-100px) rotate(0deg);
        opacity: 1;
    }
    100% {
        transform: translateY(110vh) rotate(360deg);
        opacity: 0;
    }
}

.meter {
    width: 100%;
    height: 20px;
    background: #eee;
    border-radius: 20px;
    overflow: hidden;
    margin: 20px 0;
}

.meter-fill {
    height: 100%;
    width: 0%;
    background: linear-gradient(90deg,#ff6fa5,#ff3f81);
    transition: 0.5s;
}

#scoreText {
    color: #ff4f91;
    font-weight: bold;
}

.big-heart {
    font-size: 80px;
    animation: beat 1s infinite;
}

@keyframes beat {
    0%,100% { transform: scale(1); }
    50% { transform: scale(1.2); }
}

.confetti {
    position: fixed;
    font-size: 25px;
    animation: confetti 3s linear forwards;
}

@keyframes confetti {
    0% {
        transform: translateY(-20px) rotate(0);
    }
    100% {
        transform: translateY(100vh) rotate(720deg);
        opacity: 0;
    }
}
</style>
</head>

<body>

<div class="container">

    <!-- START SCREEN -->
    <div id="startScreen">

        <div class="big-heart">💗</div>

        <h1>Our Little Adventure</h1>

        <p>
            Welcome to the most important game of your life...
            okay maybe not THAT important 😭
        </p>

        <p>
            But your answers might determine your fate 👀
        </p>

        <button onclick="startGame()">
            Start Game 💕
        </button>

    </div>


    <!-- GAME SCREEN -->
    <div id="gameScreen" class="hidden">

        <p id="questionNumber"></p>

        <h2 id="question"></h2>

        <div id="options"></div>

        <div class="meter">
            <div id="meterFill" class="meter-fill"></div>
        </div>

        <p>
            Love Meter:
            <span id="scoreText">0%</span>
        </p>

    </div>


    <!-- END SCREEN -->
    <div id="endScreen" class="hidden">

        <div class="big-heart">💖</div>

        <h1>Game Over!</h1>

        <h2 id="finalMessage"></h2>

        <p id="finalScore"></p>

        <button onclick="restartGame()">
            Play Again 🔄
        </button>

        <button onclick="secretMessage()">
            One Last Surprise 🎁
        </button>

        <p id="secret" class="hidden"></p>

    </div>

</div>


<script>

const questions = [

{
    question: "Who is more likely to say 'I miss you' first? 👀",
    options: [
        "Me 😌",
        "You 🥺",
        "Both of us ❤️",
        "Neither because we're stubborn 😭"
    ],
    points: [10, 10, 15, 5]
},

{
    question: "If we could go anywhere right now, where are we going? ✈️",
    options: [
        "Beach 🏖️",
        "Mountains 🏔️",
        "A cute cafe ☕",
        "Anywhere as long as we're together 💕"
    ],
    points: [5, 5, 10, 20]
},

{
    question: "Who is more annoying? 😈",
    options: [
        "Definitely you",
        "Definitely me",
        "We're equally annoying",
        "I'm too scared to answer 😭"
    ],
    points: [10, 10, 15, 20]
},

{
    question: "What's the correct amount of hugs? 🤗",
    options: [
        "1",
        "5",
        "100",
        "There is no limit"
    ],
    points: [2, 5, 10, 20]
},

{
    question: "Would you choose me again? 🥺",
    options: [
        "Obviously ❤️",
        "YESSS",
        "Let me think... 😏",
        "No 😈"
    ],
    points: [20, 20, 10, 0]
},

{
    question: "Last question... Who loves who more? 👀",
    options: [
        "I love you more",
        "You love me more",
        "It's equal ❤️",
        "Impossible to measure"
    ],
    points: [15, 15, 20, 20]
}

];

let currentQuestion = 0;
let score = 0;


function startGame() {

    document.getElementById("startScreen")
        .classList.add("hidden");

    document.getElementById("gameScreen")
        .classList.remove("hidden");

    showQuestion();
}


function showQuestion() {

    const q = questions[currentQuestion];

    document.getElementById("questionNumber").innerText =
        `Question ${currentQuestion + 1} of ${questions.length}`;

    document.getElementById("question").innerText =
        q.question;

    const options =
        document.getElementById("options");

    options.innerHTML = "";

    q.options.forEach((option,index) => {

        const button =
            document.createElement("button");

        button.innerText = option;

        button.classList.add("option");

        button.onclick = () =>
            chooseAnswer(q.points[index]);

        options.appendChild(button);

    });

}


function chooseAnswer(points) {

    score += points;

    const maxScore =
        questions.reduce(
            (total,q) =>
            total + Math.max(...q.points),
            0
        );

    const percentage =
        Math.min(
            Math.round((score / maxScore) * 100),
            100
        );

    document.getElementById("meterFill")
        .style.width = percentage + "%";

    document.getElementById("scoreText")
        .innerText = percentage + "%";

    currentQuestion++;

    if(currentQuestion < questions.length) {

        setTimeout(showQuestion,300);

    } else {

        setTimeout(endGame,500);

    }

}


function endGame() {

    document.getElementById("gameScreen")
        .classList.add("hidden");

    document.getElementById("endScreen")
        .classList.remove("hidden");

    let message;

    if(score >= 100) {
        message =
        "Okay WOW... you clearly passed the boyfriend test 😭💖";
    }
    else if(score >= 70) {
        message =
        "Not bad 👀... you're definitely keeping your job!";
    }
    else {
        message =
        "Hmmmm... we need to have a serious conversation 😭";
    }

    document.getElementById("finalMessage")
        .innerText = message;

    document.getElementById("finalScore")
        .innerText =
        `Your final Love Meter score: ${score} 💕`;

    createConfetti();
}


function secretMessage() {

    const secret =
        document.getElementById("secret");

    secret.classList.remove("hidden");

    secret.innerText =
        "💌 Plot twist: No matter what score you got... you're still stuck with me. Forever. 😌❤️";
}


function restartGame() {

    currentQuestion = 0;
    score = 0;

    document.getElementById("endScreen")
        .classList.add("hidden");

    document.getElementById("startScreen")
        .classList.remove("hidden");

}


function createConfetti() {

    const emojis =
        ["💖","💕","💗","✨","🌸","💞"];

    for(let i=0;i<40;i++) {

        const element =
            document.createElement("div");

        element.className = "confetti";

        element.innerText =
            emojis[Math.floor(
                Math.random()*emojis.length
            )];

        element.style.left =
            Math.random()*100 + "vw";

        element.style.animationDelay =
            Math.random()*2 + "s";

        document.body.appendChild(element);

        setTimeout(() => {
            element.remove();
        },3000);
    }

}


// Falling hearts

setInterval(() => {

    const heart =
        document.createElement("div");

    heart.className = "heart";

    heart.innerText = "💗";

    heart.style.left =
        Math.random()*100 + "vw";

    heart.style.animationDuration =
        (3 + Math.random()*3) + "s";

    document.body.appendChild(heart);

    setTimeout(() => {
        heart.remove();
    },6000);

},500);

</script>

</body>
</html>
```
