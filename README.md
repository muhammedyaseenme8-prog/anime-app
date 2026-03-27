<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>Shadow Ninja Fight - Enhanced</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    touch-action: none;
    user-select: none;
    -webkit-user-select: none;
}

body {
    overflow: hidden;
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    background: #000;
}

#game {
    position: relative;
    width: 100vw;
    height: 100vh;
    background: linear-gradient(135deg, #1a1a2e 0%, #16213e 50%, #0f3460 100%);
    overflow: hidden;
}

/* Animated background particles */
.particle {
    position: absolute;
    width: 4px;
    height: 4px;
    background: rgba(255, 255, 255, 0.3);
    border-radius: 50%;
    animation: float 10s infinite linear;
}

@keyframes float {
    0% { transform: translateY(100vh) rotate(0deg); opacity: 0; }
    10% { opacity: 1; }
    90% { opacity: 1; }
    100% { transform: translateY(-100vh) rotate(720deg); opacity: 0; }
}

/* Ground effect */
#ground {
    position: absolute;
    bottom: 0;
    width: 100%;
    height: 40%;
    background: linear-gradient(to top, rgba(0,0,0,0.8), transparent);
}

/* Fighters with enhanced styling */
.fighter {
    position: absolute;
    width: 100px;
    height: 140px;
    background-size: contain;
    background-repeat: no-repeat;
    background-position: center bottom;
    transition: transform 0.1s;
    filter: drop-shadow(0 10px 20px rgba(0,0,0,0.5));
}

#player {
    left: 30%;
    top: 50%;
    background-image: url("https://i.imgur.com/2DhmtJ4.png");
    z-index: 10;
}

#enemy {
    left: 70%;
    top: 50%;
    background-image: url("https://i.imgur.com/OdL0XPt.png");
    transform: scaleX(-1);
    z-index: 10;
}

/* Fighter states */
.fighter.hit {
    filter: brightness(2) sepia(1) hue-rotate(-50deg) saturate(5) drop-shadow(0 10px 20px rgba(0,0,0,0.5));
    animation: shake 0.3s;
}

.fighter.attack {
    animation: attackLunge 0.2s ease-out;
}

@keyframes shake {
    0%, 100% { transform: translateX(0); }
    25% { transform: translateX(-10px); }
    75% { transform: translateX(10px); }
}

@keyframes attackLunge {
    0% { transform: translateX(0) scale(1.1); }
    50% { transform: translateX(30px) scale(1.2); }
    100% { transform: translateX(0) scale(1); }
}

/* Health bars with glow effect */
.bar-container {
    position: absolute;
    top: 30px;
    width: 45%;
    max-width: 400px;
}

#pbar-container { left: 20px; }
#ebar-container { right: 20px; }

.fighter-name {
    color: #fff;
    font-size: 14px;
    font-weight: bold;
    margin-bottom: 5px;
    text-shadow: 0 0 10px rgba(255,255,255,0.5);
}

#enemy-name { text-align: right; }

.bar {
    width: 100%;
    height: 25px;
    background: rgba(0,0,0,0.6);
    border-radius: 15px;
    overflow: hidden;
    border: 2px solid rgba(255,255,255,0.2);
    box-shadow: 0 0 20px rgba(0,0,0,0.5);
}

.fill {
    height: 100%;
    transition: width 0.3s ease-out, background-color 0.3s;
    border-radius: 13px;
    position: relative;
    overflow: hidden;
}

.fill::after {
    content: '';
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    background: linear-gradient(90deg, transparent, rgba(255,255,255,0.3), transparent);
    animation: shimmer 2s infinite;
}

@keyframes shimmer {
    0% { transform: translateX(-100%); }
    100% { transform: translateX(100%); }
}

#phealth { 
    background: linear-gradient(90deg, #ff3333, #ff6666);
    width: 100%;
}

#ehealth { 
    background: linear-gradient(90deg, #ff3333, #ff6666);
    width: 100%;
}

/* Combo counter */
#combo {
    position: absolute;
    top: 80px;
    left: 50%;
    transform: translateX(-50%);
    font-size: 48px;
    font-weight: bold;
    color: #ffcc00;
    text-shadow: 0 0 20px rgba(255, 204, 0, 0.8);
    opacity: 0;
    transition: all 0.3s;
    pointer-events: none;
}

#combo.show {
    opacity: 1;
    transform: translateX(-50%) scale(1.2);
}

/* Damage numbers */
.damage-text {
    position: absolute;
    color: #ff0000;
    font-size: 32px;
    font-weight: bold;
    text-shadow: 0 0 10px rgba(255,0,0,0.8);
    pointer-events: none;
    animation: damageFloat 1s ease-out forwards;
    z-index: 100;
}

@keyframes damageFloat {
    0% { opacity: 1; transform: translateY(0) scale(1); }
    100% { opacity: 0; transform: translateY(-100px) scale(1.5); }
}

/* Enhanced joysticks */
.joystick {
    position: fixed;
    bottom: 50px;
    width: 140px;
    height: 140px;
    background: radial-gradient(circle, rgba(255,255,255,0.1) 0%, rgba(255,255,255,0.05) 100%);
    border: 3px solid rgba(255,255,255,0.2);
    border-radius: 50%;
    backdrop-filter: blur(10px);
}

#moveJoy { left: 30px; }
#attackJoy { right: 30px; }

.joystick-label {
    position: absolute;
    top: -30px;
    width: 100%;
    text-align: center;
    color: rgba(255,255,255,0.6);
    font-size: 12px;
    text-transform: uppercase;
    letter-spacing: 2px;
}

.stick {
    position: absolute;
    width: 70px;
    height: 70px;
    background: radial-gradient(circle at 30% 30%, #ff7043, #d84315);
    border-radius: 50%;
    left: 35px;
    top: 35px;
    box-shadow: 0 5px 20px rgba(0,0,0,0.4), inset 0 2px 5px rgba(255,255,255,0.3);
    transition: transform 0.1s;
}

.stick:active {
    transform: scale(0.9);
    background: radial-gradient(circle at 30% 30%, #ff8a65, #e64a19);
}

/* Attack button special styling */
#attackJoy .stick {
    background: radial-gradient(circle at 30% 30%, #ef5350, #c62828);
}

#attackJoy .stick:active {
    background: radial-gradient(circle at 30% 30%, #e57373, #d32f2f);
}

/* Slash effect */
.slash {
    position: absolute;
    width: 80px;
    height: 80px;
    border: 4px solid rgba(255,255,255,0.8);
    border-radius: 50%;
    pointer-events: none;
    animation: slashExpand 0.4s ease-out forwards;
    z-index: 50;
}

@keyframes slashExpand {
    0% { transform: scale(0) rotate(0deg); opacity: 1; border-width: 4px; }
    100% { transform: scale(3) rotate(180deg); opacity: 0; border-width: 0px; }
}

/* Start screen */
#startScreen {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: rgba(0,0,0,0.9);
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    z-index: 1000;
    transition: opacity 0.5s;
}

#startScreen h1 {
    font-size: 48px;
    color: #ff5722;
    text-shadow: 0 0 30px rgba(255,87,34,0.8);
    margin-bottom: 20px;
    animation: pulse 2s infinite;
}

@keyframes pulse {
    0%, 100% { transform: scale(1); }
    50% { transform: scale(1.05); }
}

#startBtn {
    padding: 20px 60px;
    font-size: 24px;
    background: linear-gradient(135deg, #ff5722, #ff8a65);
    border: none;
    border-radius: 50px;
    color: white;
    cursor: pointer;
    box-shadow: 0 10px 30px rgba(255,87,34,0.4);
    transition: all 0.3s;
    text-transform: uppercase;
    letter-spacing: 3px;
}

#startBtn:hover {
    transform: translateY(-3px);
    box-shadow: 0 15px 40px rgba(255,87,34,0.6);
}

#startBtn:active {
    transform: translateY(0);
}

/* Game over screen */
#gameOver {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: rgba(0,0,0,0.95);
    display: none;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    z-index: 1000;
}

#gameOver h2 {
    font-size: 64px;
    margin-bottom: 20px;
    text-shadow: 0 0 30px currentColor;
}

.win { color: #4caf50; }
.lose { color: #f44336; }

#restartBtn {
    padding: 15px 40px;
    font-size: 20px;
    background: #333;
    border: 2px solid white;
    border-radius: 30px;
    color: white;
    cursor: pointer;
    margin-top: 20px;
    transition: all 0.3s;
}

#restartBtn:hover {
    background: white;
    color: black;
}

/* Responsive adjustments */
@media (max-width: 600px) {
    .joystick {
        width: 120px;
        height: 120px;
        bottom: 30px;
    }
    #moveJoy { left: 20px; }
    #attackJoy { right: 20px; }
    .stick {
        width: 60px;
        height: 60px;
        left: 30px;
        top: 30px;
    }
    .fighter {
        width: 80px;
        height: 120px;
    }
}
</style>
</head>

<body>

<audio id="music" loop>
    <source src="https://cdn.pixabay.com/audio/2022/03/15/audio_c8a0d2d8c1.mp3" type="audio/mp3">
</audio>

<audio id="hitSound" preload="auto">
    <source src="https://cdn.pixabay.com/audio/2022/01/18/audio_d0a13f69d2.mp3" type="audio/mp3">
</audio>

<audio id="slashSound" preload="auto">
    <source src="https://cdn.pixabay.com/audio/2021/08/04/audio_0625c1531c.mp3" type="audio/mp3">
</audio>

<div id="game">
    <div id="ground"></div>
    
    <!-- Background particles -->
    <div id="particles"></div>

    <div id="pbar-container" class="bar-container">
        <div class="fighter-name">SHADOW NINJA</div>
        <div class="bar">
            <div id="phealth" class="fill"></div>
        </div>
    </div>

    <div id="ebar-container" class="bar-container">
        <div class="fighter-name" id="enemy-name">DARK SAMURAI</div>
        <div class="bar">
            <div id="ehealth" class="fill"></div>
        </div>
    </div>

    <div id="combo">COMBO x<span id="comboCount">0</span></div>

    <div id="player" class="fighter"></div>
    <div id="enemy" class="fighter"></div>

    <div id="moveJoy" class="joystick">
        <div class="joystick-label">Move</div>
        <div id="moveStick" class="stick"></div>
    </div>

    <div id="attackJoy" class="joystick">
        <div class="joystick-label">Attack</div>
        <div id="attackStick" class="stick"></div>
    </div>
</div>

<div id="startScreen">
    <h1>⚔️ SHADOW NINJA FIGHT ⚔️</h1>
    <p style="color: #aaa; margin-bottom: 30px;">Master the art of combat</p>
    <button id="startBtn">Start Battle</button>
</div>

<div id="gameOver">
    <h2 id="resultText"></h2>
    <p id="finalScore" style="color: white; font-size: 24px;"></p>
    <button id="restartBtn">Fight Again</button>
</div>

<script>
// Game state
let gameActive = false;
let player = document.getElementById("player");
let enemy = document.getElementById("enemy");
let moveJoy = document.getElementById("moveJoy");
let moveStick = document.getElementById("moveStick");
let attackJoy = document.getElementById("attackJoy");
let attackStick = document.getElementById("attackStick");

let pHealth = 100;
let eHealth = 100;
let playerX = window.innerWidth * 0.3;
let enemyX = window.innerWidth * 0.7;
let playerY = window.innerHeight * 0.5;

let combo = 0;
let comboTimer = null;
let lastAttackTime = 0;
let attackCooldown = 500; // ms

let center = 70;
let max = 50;
let enemySpeed = 1.5;
let enemyAIInterval;
let facingRight = true;

// Audio context for better sound handling
let audioContext = null;

function initAudio() {
    const music = document.getElementById('music');
    music.volume = 0.4;
    music.play().catch(e => console.log('Audio play failed:', e));
}

function playSound(soundId) {
    const sound = document.getElementById(soundId);
    if (sound) {
        sound.currentTime = 0;
        sound.volume = 0.5;
        sound.play().catch(e => {});
    }
}

// Create background particles
function createParticles() {
    const container = document.getElementById('particles');
    for (let i = 0; i < 20; i++) {
        const particle = document.createElement('div');
        particle.className = 'particle';
        particle.style.left = Math.random() * 100 + '%';
        particle.style.animationDelay = Math.random() * 10 + 's';
        particle.style.animationDuration = (Math.random() * 10 + 10) + 's';
        container.appendChild(particle);
    }
}

// Damage number popup
function showDamage(x, y, damage, isPlayer = false) {
    const dmg = document.createElement('div');
    dmg.className = 'damage-text';
    dmg.textContent = '-' + damage;
    dmg.style.left = x + 'px';
    dmg.style.top = y + 'px';
    dmg.style.color = isPlayer ? '#ff6666' : '#ffff00';
    document.getElementById('game').appendChild(dmg);
    setTimeout(() => dmg.remove(), 1000);
}

// Slash effect
function createSlash(x, y) {
    const slash = document.createElement('div');
    slash.className = 'slash';
    slash.style.left = (x - 40) + 'px';
    slash.style.top = (y - 40) + 'px';
    document.getElementById('game').appendChild(slash);
    setTimeout(() => slash.remove(), 400);
}

// Combo system
function addCombo() {
    combo++;
    const comboEl = document.getElementById('combo');
    const comboCount = document.getElementById('comboCount');
    comboCount.textContent = combo;
    comboEl.classList.add('show');
    
    // Reset combo after 2 seconds
    clearTimeout(comboTimer);
    comboTimer = setTimeout(() => {
        combo = 0;
        comboEl.classList.remove('show');
    }, 2000);
}

// Movement joystick
let moveActive = false;
let moveStartX = 0;

moveJoy.addEventListener("touchstart", function(e) {
    e.preventDefault();
    moveActive = true;
    let rect = moveJoy.getBoundingClientRect();
    moveStartX = e.touches[0].clientX - rect.left;
}, {passive: false});

moveJoy.addEventListener("touchmove", function(e) {
    e.preventDefault();
    if (!moveActive || !gameActive) return;
    
    let rect = moveJoy.getBoundingClientRect();
    let x = e.touches[0].clientX - rect.left;
    let dx = x - center;
    let d = Math.abs(dx);
    
    if (d > max) dx = (dx / d) * max;
    
    moveStick.style.left = (center + dx - 35) + "px";
    
    // Smooth movement
    let speed = dx * 0.15;
    playerX += speed;
    
    // Boundaries
    playerX = Math.max(50, Math.min(window.innerWidth - 150, playerX));
    
    // Update facing direction
    if (speed > 0.5) facingRight = true;
    if (speed < -0.5) facingRight = false;
    
    player.style.left = playerX + "px";
    player.style.transform = facingRight ? "scaleX(1)" : "scaleX(-1)";
}, {passive: false});

moveJoy.addEventListener("touchend", function(e) {
    e.preventDefault();
    moveActive = false;
    moveStick.style.left = "35px";
});

// Mouse fallback for desktop testing
moveJoy.addEventListener("mousedown", function(e) {
    moveActive = true;
    moveStartX = e.clientX - moveJoy.getBoundingClientRect().left;
});

document.addEventListener("mousemove", function(e) {
    if (!moveActive || !gameActive) return;
    let rect = moveJoy.getBoundingClientRect();
    let x = e.clientX - rect.left;
    let dx = x - center;
    let d = Math.abs(dx);
    if (d > max) dx = (dx / d) * max;
    moveStick.style.left = (center + dx - 35) + "px";
    let speed = dx * 0.15;
    playerX += speed;
    playerX = Math.max(50, Math.min(window.innerWidth - 150, playerX));
    if (speed > 0.5) facingRight = true;
    if (speed < -0.5) facingRight = false;
    player.style.left = playerX + "px";
    player.style.transform = facingRight ? "scaleX(1)" : "scaleX(-1)";
});

document.addEventListener("mouseup", function() {
    moveActive = false;
    moveStick.style.left = "35px";
});

// Attack joystick
let attackActive = false;

attackJoy.addEventListener("touchstart", function(e) {
    e.preventDefault();
    if (!gameActive) return;
    
    let now = Date.now();
    if (now - lastAttackTime < attackCooldown) return;
    lastAttackTime = now;
    
    attackActive = true;
    attackStick.style.transform = "scale(1.2)";
    player.classList.add('attack');
    
    setTimeout(() => {
        player.classList.remove('attack');
        attackStick.style.transform = "scale(1)";
    }, 200);
    
    playSound('slashSound');
    
    // Create slash effect
    let playerRect = player.getBoundingClientRect();
    let slashX = facingRight ? playerRect.right : playerRect.left;
    createSlash(slashX, playerRect.top + 50);
    
    // Check hit
    let dist = Math.abs(playerX - enemyX);
    if (dist < 120) {
        // Calculate damage with combo multiplier
        let baseDamage = 8;
        let damage = Math.floor(baseDamage * (1 + combo * 0.2));
        eHealth = Math.max(0, eHealth - damage);
        
        // Visual feedback
        enemy.classList.add('hit');
        document.getElementById("ehealth").style.width = eHealth + "%";
        
        // Health bar color change
        let fill = document.getElementById("ehealth");
        if (eHealth < 30) fill.style.background = "linear-gradient(90deg, #990000, #cc0000)";
        else if (eHealth < 60) fill.style.background = "linear-gradient(90deg, #cc6600, #ff9900)";
        
        // Show damage
        let enemyRect = enemy.getBoundingClientRect();
        showDamage(enemyRect.left + 50, enemyRect.top, damage, false);
        
        // Screen shake effect
        document.getElementById('game').style.transform = 'translate(5px, 5px)';
        setTimeout(() => {
            document.getElementById('game').style.transform = 'translate(0, 0)';
            enemy.classList.remove('hit');
        }, 100);
        
        playSound('hitSound');
        addCombo();
        
        // Push enemy back
        if (facingRight) enemyX += 30;
        else enemyX -= 30;
        enemy.style.left = enemyX + "px";
        
        if (eHealth <= 0) {
            endGame(true);
        }
    }
}, {passive: false});

attackJoy.addEventListener("touchend", function(e) {
    e.preventDefault();
    attackActive = false;
    attackStick.style.left = "35px";
    attackStick.style.top = "35px";
});

// Mouse fallback for attack
attackJoy.addEventListener("mousedown", function(e) {
    if (!gameActive) return;
    let now = Date.now();
    if (now - lastAttackTime < attackCooldown) return;
    lastAttackTime = now;
    
    attackStick.style.transform = "scale(1.2)";
    player.classList.add('attack');
    
    setTimeout(() => {
        player.classList.remove('attack');
        attackStick.style.transform = "scale(1)";
    }, 200);
    
    playSound('slashSound');
    
    let playerRect = player.getBoundingClientRect();
    let slashX = facingRight ? playerRect.right : playerRect.left;
    createSlash(slashX, playerRect.top + 50);
    
    let dist = Math.abs(playerX - enemyX);
    if (dist < 120) {
        let damage = Math.floor(8 * (1 + combo * 0.2));
        eHealth = Math.max(0, eHealth - damage);
        enemy.classList.add('hit');
        document.getElementById("ehealth").style.width = eHealth + "%";
        
        let enemyRect = enemy.getBoundingClientRect();
        showDamage(enemyRect.left + 50, enemyRect.top, damage, false);
        
        setTimeout(() => enemy.classList.remove('hit'), 300);
        playSound('hitSound');
        addCombo();
        
        if (facingRight) enemyX += 30;
        else enemyX -= 30;
        enemy.style.left = enemyX + "px";
        
        if (eHealth <= 0) endGame(true);
    }
});

// Enhanced Enemy AI
function startEnemyAI() {
    enemyAIInterval = setInterval(() => {
        if (!gameActive) return;
        
        let dist = Math.abs(playerX - enemyX);
        
        // Smart movement - maintain optimal distance
        if (dist > 100) {
            // Move toward player
            if (enemyX > playerX) {
                enemyX -= enemySpeed;
                enemy.style.transform = "scaleX(1)"; // Face left
            } else {
                enemyX += enemySpeed;
                enemy.style.transform = "scaleX(-1)"; // Face right
            }
        } else if (dist < 60) {
            // Too close, back up
            if (enemyX > playerX) enemyX += enemySpeed;
            else enemyX -= enemySpeed;
        }
        
        // Boundary check for enemy
        enemyX = Math.max(50, Math.min(window.innerWidth - 150, enemyX));
        enemy.style.left = enemyX + "px";
        
        // Attack when in range with cooldown
        if (dist < 90 && Math.random() < 0.3) {
            enemy.classList.add('attack');
            setTimeout(() => enemy.classList.remove('attack'), 200);
            
            pHealth = Math.max(0, pHealth - 5);
            document.getElementById("phealth").style.width = pHealth + "%";
            
            let playerRect = player.getBoundingClientRect();
            showDamage(playerRect.left + 50, playerRect.top, 5, true);
            
            // Screen flash red
            document.body.style.background = '#300';
            setTimeout(() => {
                document.body.style.background = '#000';
            }, 100);
            
            // Reset combo on hit
            combo = 0;
            document.getElementById('combo').classList.remove('show');
            
            if (pHealth <= 0) {
                endGame(false);
            }
        }
        
        // Increase difficulty over time
        enemySpeed = Math.min(3, 1.5 + (100 - eHealth) / 50);
        
    }, 50);
}

function endGame(playerWon) {
    gameActive = false;
    clearInterval(enemyAIInterval);
    
    setTimeout(() => {
        const gameOver = document.getElementById('gameOver');
        const resultText = document.getElementById('resultText');
        const finalScore = document.getElementById('finalScore');
        
        gameOver.style.display = 'flex';
        
        if (playerWon) {
            resultText.textContent = '🏆 VICTORY!';
            resultText.className = 'win';
            finalScore.textContent = `Final Health: ${Math.ceil(pHealth)}% | Max Combo: ${document.getElementById('comboCount').textContent}`;
        } else {
            resultText.textContent = '💀 DEFEAT';
            resultText.className = 'lose';
            finalScore.textContent = 'The shadows consume you...';
        }
    }, 500);
}

// Start game
document.getElementById('startBtn').addEventListener('click', function() {
    document.getElementById('startScreen').style.opacity = '0';
    setTimeout(() => {
        document.getElementById('startScreen').style.display = 'none';
        gameActive = true;
        initAudio();
        startEnemyAI();
    }, 500);
});

// Restart game
document.getElementById('restartBtn').addEventListener('click', function() {
    location.reload();
});

// Initialize
createParticles();

// Handle resize
window.addEventListener('resize', () => {
    playerX = Math.min(playerX, window.innerWidth - 150);
    enemyX = Math.min(enemyX, window.innerWidth - 150);
    player.style.left = playerX + 'px';
    enemy.style.left = enemyX + 'px';
});
</script>

</body>
</html>
# anime-app
