<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0">

<title>Festive Spin & Win</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@600;800&display=swap" rel="stylesheet">

<style>
:root {
    --brand-orange: #F37021;
    --dark-bg: #1f1f1f;
}

/* ---------- BASE ---------- */
body {
    margin: 0;
    background: linear-gradient(180deg, #ff8c42, #f37021);
    font-family: 'Poppins', sans-serif;
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    align-items: center;
    overflow-x: hidden;
    color: #fff;
}

/* ---------- HEADER ---------- */
header {
    width: 100%;
    background: #fff;
    padding: 12px;
    text-align: center;
    box-shadow: 0 3px 12px rgba(0,0,0,0.15);
}

.logo {
    font-size: 1.6rem;
    font-weight: 800;
    color: #009e4f;
}
.logo span { color: var(--brand-orange); }

/* ---------- BALLOON LIGHTS ---------- */
.balloon-lights {
    width: 100%;
    display: flex;
    justify-content: center;
    gap: 18px;
    margin: 12px 0 5px;
}

.balloon {
    width: 26px;
    height: 34px;
    border-radius: 50%;
    position: relative;
    animation: blink 1.8s infinite alternate;
    box-shadow: inset -5px -8px rgba(0,0,0,0.15);
}

.balloon::after {
    content: "";
    position: absolute;
    width: 2px;
    height: 18px;
    background: rgba(0,0,0,0.4);
    top: 100%;
    left: 50%;
    transform: translateX(-50%);
}

@keyframes blink {
    from { opacity: 0.5; }
    to { opacity: 1; box-shadow: 0 0 15px currentColor; }
}

/* ---------- TITLE ---------- */
.title {
    background: #fff;
    color: #333;
    padding: 10px 26px;
    border-radius: 50px;
    margin: 15px 0;
    font-weight: 800;
    box-shadow: 0 6px 18px rgba(0,0,0,0.25);
}

/* ---------- WHEEL AREA ---------- */
.stage {
    position: relative;
    padding: 20px;
}

.stopper {
    position: absolute;
    top: 0;
    left: 50%;
    transform: translateX(-50%);
    width: 0;
    height: 0;
    border-left: 14px solid transparent;
    border-right: 14px solid transparent;
    border-top: 28px solid gold;
    z-index: 20;
}

.wheel-wrapper {
    width: min(82vw, 340px);
    height: min(82vw, 340px);
    border-radius: 50%;
    background: #222;
    padding: 10px;
    box-shadow: 0 0 30px rgba(0,0,0,0.5);
}

canvas {
    width: 100%;
    height: 100%;
    display: block;
}

/* ---------- SPIN BUTTON ---------- */
.spin-btn {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    width: 82px;
    height: 82px;
    border-radius: 50%;
    background: #fff;
    border: 4px solid #333;
    font-weight: 800;
    font-size: 0.85rem;
    cursor: pointer;
    z-index: 10;
    box-shadow: 0 6px 14px rgba(0,0,0,0.35);
}

.spin-btn:active {
    transform: translate(-50%, -50%) scale(0.92);
}

.spin-btn:disabled {
    opacity: 0.6;
    cursor: not-allowed;
}

/* ---------- RESULT ---------- */
.result {
    min-height: 30px;
    margin-top: 14px;
    font-size: 1.2rem;
    font-weight: 800;
    text-shadow: 0 0 8px rgba(255,255,255,0.4);
}

/* ---------- MODAL ---------- */
.modal {
    position: fixed;
    inset: 0;
    background: rgba(0,0,0,0.75);
    display: none;
    align-items: center;
    justify-content: center;
    z-index: 100;
}

.modal-box {
    background: #fff;
    color: #333;
    padding: 30px;
    border-radius: 18px;
    text-align: center;
    width: 80%;
    max-width: 300px;
}

.modal-box button {
    margin-top: 15px;
    padding: 10px 24px;
    border: none;
    background: var(--brand-orange);
    color: #fff;
    border-radius: 8px;
    font-weight: 700;
    cursor: pointer;
}
</style>
</head>

<body>

<header>
    <div class="logo">IDLY<span>GO</span></div>
</header>

<div class="balloon-lights" id="balloons"></div>

<div class="title">Spin & Win Festive Rewards 🎉</div>

<div class="stage">
    <div class="stopper"></div>
    <div class="wheel-wrapper">
        <canvas id="wheel" width="500" height="500"></canvas>
    </div>
    <button class="spin-btn" id="spinBtn">SPIN</button>
</div>

<div class="result" id="result"></div>

<div class="modal" id="modal">
    <div class="modal-box">
        <h3>Congratulations 🎁</h3>
        <p id="modalText" style="font-size:1.3rem;font-weight:800;"></p>
        <button onclick="closeModal()">Claim</button>
    </div>
</div>

<script>
/* ---------- DATA ---------- */
const prizes = [
    "10% OFF","Free Chutney","20% OFF","Try Again",
    "30% OFF","Free Sambar","50% OFF","Jackpot!"
];

const colors = [
    "#f1c40f","#27ae60","#e74c3c","#3498db",
    "#9b59b6","#e67e22","#16a085","#d35400"
];

/* ---------- BALLOONS ---------- */
const balloonColors = ["#f1c40f","#e74c3c","#27ae60","#3498db","#9b59b6","#e67e22"];
const balloonWrap = document.getElementById("balloons");

balloonColors.forEach((c,i)=>{
    const b=document.createElement("div");
    b.className="balloon";
    b.style.background=c;
    b.style.animationDelay=`${i*0.3}s`;
    balloonWrap.appendChild(b);
});

/* ---------- WHEEL DRAW ---------- */
const canvas = document.getElementById("wheel");
const ctx = canvas.getContext("2d");
const size = 500;
const center = size/2;
const radius = center-10;
const angleStep = (2*Math.PI)/prizes.length;

function drawWheel(){
    for(let i=0;i<prizes.length;i++){
        const angle=i*angleStep - Math.PI/2;
        ctx.beginPath();
        ctx.moveTo(center,center);
        ctx.arc(center,center,radius,angle,angle+angleStep);
        ctx.fillStyle=colors[i];
        ctx.fill();
        ctx.strokeStyle="#fff";
        ctx.lineWidth=2;
        ctx.stroke();

        ctx.save();
        ctx.translate(center,center);
        ctx.rotate(angle+angleStep/2);
        ctx.fillStyle="#fff";
        ctx.font="bold 20px Poppins";
        ctx.textAlign="right";
        ctx.fillText(prizes[i],radius-40,10);
        ctx.restore();
    }
}
drawWheel();

/* ---------- MERRY-GO-ROUND SPIN ---------- */
let angle=0;
let spinning=false;

document.getElementById("spinBtn").onclick=()=>{
    if(spinning) return;
    spinning=true;
    document.getElementById("spinBtn").disabled=true;

    const duration=6500;
    const start=performance.now();
    const minSpeed=0.02,maxSpeed=0.28;

    function animate(now){
        const t=(now-start)/duration;
        const progress=Math.min(t,1);

        let speed;
        if(progress<0.3){
            speed=minSpeed+(maxSpeed-minSpeed)*(progress/0.3);
        }else if(progress<0.75){
            speed=maxSpeed;
        }else{
            speed=maxSpeed*(1-(progress-0.75)/0.25);
        }

        angle+=speed;
        canvas.style.transform=`rotate(${angle}rad)`;

        if(progress<1){
            requestAnimationFrame(animate);
        }else{
            finish();
        }
    }
    requestAnimationFrame(animate);
};

function finish(){
    spinning=false;
    document.getElementById("spinBtn").disabled=false;

    const norm=angle%(2*Math.PI);
    const index=Math.floor(
        (prizes.length-(norm/(2*Math.PI))*prizes.length)%prizes.length
    );

    document.getElementById("modalText").innerText=prizes[index];
    document.getElementById("modal").style.display="flex";
}

function closeModal(){
    document.getElementById("modal").style.display="none";
}
</script>

</body>
</html>
