<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Happy Birthday Nithya ❤️</title>

<meta name="viewport" content="width=device-width, initial-scale=1.0">

<link rel="stylesheet" href="file/default.css">
<script src="file/jquery.min.js"></script>
<script src="file/jscex.min.js"></script>
<script src="file/jscex-parser.js"></script>
<script src="file/jscex-jit.js"></script>
<script src="file/jscex-builderbase.min.js"></script>
<script src="file/jscex-async.min.js"></script>
<script src="file/jscex-async-powerpack.min.js"></script>
<script src="file/function.js"></script>
<script src="file/love.js"></script>

<style>
#clickHint {
    position: fixed;
    bottom: 20px;
    left: 50%;
    transform: translateX(-50%);
    background: rgba(0,0,0,0.6);
    color: #fff;
    padding: 10px 20px;
    border-radius: 20px;
    font-family: Arial;
    z-index: 999;
}
</style>
</head>

<body>
<audio id="bgm" loop>
    <source src="aud.mp3" type="audio/mp3">
</audio>

<div id="clickHint">Tap anywhere 💖</div>

<div id="wrap">
    <div id="text">
        <div id="code" style="display:none;">
            <span class="say">Hey Nithya 💞</span><br>
            <span class="say">Happy Birthday 🎉</span><br>
            <span class="say">May God bless you 🍀</span><br>
            <span class="say">And fill your life with happiness 💕</span><br>
            <span class="say">You make the world brighter ❤️</span><br>
            <span class="say">This little page is just for you 😘</span><br>
            <span class="say">Always smiling when I think of you, Nithya ❤️</span><br>
        </div>
    </div>

    <div id="clock-box">
        <span id="clock"></span>
    </div>

    <canvas id="canvas" width="1100" height="680"></canvas>
</div>

<script>
/* 🎵 Audio fix */
document.body.addEventListener("click", function () {
    const audio = document.getElementById("bgm");
    audio.play().catch(()=>{});
    document.getElementById("clickHint").style.display = "none";
}, { once:true });

/* ⏱️ Live Clock */
const startDate = new Date("2024-01-01T00:00:00");

function updateClock() {
    const now = new Date();
    let diff = Math.floor((now - startDate) / 1000);

    const days = Math.floor(diff / 86400);
    diff %= 86400;
    const hours = Math.floor(diff / 3600);
    diff %= 3600;
    const minutes = Math.floor(diff / 60);
    const seconds = diff % 60;

    document.getElementById("clock").innerHTML =
        `${days} days ${hours} hours ${minutes} minutes ${seconds} seconds`;
}
setInterval(updateClock, 1000);
updateClock();
</script>

<script>
/* 🌸 Animation (original, stabilized) */
(function () {
    var canvas = $('#canvas');
    if (!canvas[0].getContext) return;

    var width = canvas.width();
    var height = canvas.height();
    canvas.attr("width", width);
    canvas.attr("height", height);

    var tree = new Tree(canvas[0], width, height, opts);
    var seed = tree.seed;
    var foot = tree.footer;
    var hold = true;

    canvas.on("click touchstart", function () {
        hold = false;
    });

    var runAsync = eval(Jscex.compile("async", function () {
        seed.draw();
        while (hold) $await(Jscex.Async.sleep(10));
        while (seed.canScale()) {
            seed.scale(0.95);
            $await(Jscex.Async.sleep(10));
        }
        while (seed.canMove()) {
            seed.move(0, 2);
            foot.draw();
            $await(Jscex.Async.sleep(10));
        }
        while (tree.canGrow()) {
            tree.grow();
            $await(Jscex.Async.sleep(10));
        }
        while (tree.canFlower()) {
            tree.flower(2);
            $await(Jscex.Async.sleep(10));
        }
        $("#code").show().typewriter();
    }));

    runAsync().start();
})();
</script>
</body>
</html>
