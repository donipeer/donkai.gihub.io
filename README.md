
<!DOCTYPE html>
<html lang="uz">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Games & Mines BTC Pro</title>

<link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700&display=swap" rel="stylesheet">

<style>
* { margin:0; padding:0; box-sizing:border-box; font-family:'Orbitron', sans-serif; }
body {
    min-height: 100vh;
    background: radial-gradient(circle at top, #0b132b 0%, #000000 100%);
    display: flex;
    justify-content: center;
    align-items: center;
    color: white;
}

/* MODAL */
.modal {
    position: fixed; inset: 0;
    background: rgba(0, 0, 0, 0.8);
    backdrop-filter: blur(15px);
    display: flex;
    justify-content: center;
    align-items: center;
    z-index: 50;
}
.modal-box {
    width: 90%; max-width: 340px;
    background: rgba(15, 23, 42, 0.9);
    border: 1px solid rgba(247, 147, 26, 0.3); /* BTC Orange border */
    box-shadow: 0 0 30px rgba(247, 147, 26, 0.1);
    padding: 25px; border-radius: 20px;
    text-align: center;
}
.modal-box h3 {
    margin-bottom: 15px; color: #F7931A; /* BTC Orange */
}
.k-grid {
    display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px; margin-bottom: 20px;
}
.k-item {
    padding: 10px 5px; border-radius: 12px;
    background: #1e293b; cursor: pointer;
    font-size: 12px; text-align: center;
    transition: 0.3s;
    border: 1px solid transparent;
}
.k-item:hover { background: #2a3b52; }
.k-item.active {
    background: rgba(247, 147, 26, 0.2);
    border: 1px solid #F7931A;
    color: #F7931A; text-shadow: 0 0 5px #F7931A;
}
input {
    width: 100%; padding: 12px; border: 1px solid rgba(255,255,255,0.1);
    border-radius: 12px; margin-bottom: 15px;
    text-align: center; background: rgba(0,0,0,0.5); color: white;
    outline: none; transition: 0.3s;
}
input:focus { border-color: #F7931A; box-shadow: 0 0 10px rgba(247, 147, 26, 0.3); }

.confirm {
    width: 100%; padding: 12px; border: none;
    border-radius: 12px; background: linear-gradient(90deg, #F7931A, #D17005);
    color: white; font-weight: bold; cursor: pointer;
    text-transform: uppercase; letter-spacing: 1px;
    box-shadow: 0 5px 15px rgba(247, 147, 26, 0.4);
    transition: 0.3s;
}
.confirm:active { transform: scale(0.95); }

/* Overlay */
.signal-overlay {
    position: absolute; inset: 0;
    background: rgba(0, 0, 0, 0.8);
    backdrop-filter: blur(8px);
    display: none;
    justify-content: center;
    align-items: center;
    flex-direction: column;
    gap: 15px;
    z-index: 20;
    border-radius: 22px;
}
.progress-bar-container {
    width: 70%; height: 8px;
    background: rgba(255, 255, 255, 0.1);
    border-radius: 10px; overflow: hidden;
}
.progress-bar {
    width: 0%; height: 100%; 
    background: linear-gradient(90deg, #F7931A, #FFD700);
    box-shadow: 0 0 10px #F7931A;
}
#signalText { font-size: 13px; color: #F7931A; text-shadow: 0 0 5px #F7931A; }

/* APP */
.app {
    position: relative;
    width: 90%;
    max-width: 380px;
    background: rgba(255, 255, 255, 0.03);
    border: 1px solid rgba(255, 255, 255, 0.05);
    backdrop-filter: blur(20px);
    padding: 25px 20px; border-radius: 22px;
    text-align: center;
    box-shadow: 0 20px 50px rgba(0,0,0,0.5);
}
.top-info {
    display: flex; justify-content: space-between;
    font-size: 11px; font-weight: 700; margin-bottom: 15px;
}
.clock { color: #00eaff; }
.online { color: #00ff88; text-shadow: 0 0 5px #00ff88;}
.offline { color: #ff3b3b; text-shadow: 0 0 5px #ff3b3b;}

h3 { margin-bottom: 10px; letter-spacing: 1px; font-size: 20px; color: #fff;}

/* HASH ALGORITHM CONTAINER (BTC Style) */
.hash-container {
    background: rgba(0, 0, 0, 0.6);
    border-radius: 8px; padding: 10px;
    margin-bottom: 15px; border: 1px solid rgba(247, 147, 26, 0.2);
}
.hash-title { font-size: 10px; color: #F7931A; margin-bottom: 5px; text-transform: uppercase;}
.hash-value { 
    font-size: 9px; color: #A0C3D2; 
    word-break: break-all; font-family: monospace; 
    opacity: 0.8; transition: opacity 0.3s;
}

/* GRID */
.grid {
    display: grid;
    grid-template-columns: repeat(5, 1fr);
    gap: 8px; margin: 20px 0;
}
.box {
    aspect-ratio: 1/1;
    background: rgba(22, 32, 52, 0.8);
    border-radius: 10px;
    display: flex; justify-content: center; align-items: center;
    font-size: 26px;
    transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
    border: 1px solid rgba(255,255,255,0.03);
}
.active {
    background: radial-gradient(circle, #F7931A, #ff4500);
    transform: scale(1.1);
    box-shadow: 0 0 15px rgba(247, 147, 26, 0.8);
    border-color: #FFD700;
}

/* BUTTON */
#signalBtn {
    width: 100%; padding: 14px; border: none; border-radius: 14px;
    background: linear-gradient(90deg, #00c6ff, #0072ff);
    color: white; font-weight: bold; font-size: 16px;
    cursor: pointer; text-transform: uppercase;
    box-shadow: 0 5px 20px rgba(0, 114, 255, 0.4);
    transition: 0.3s;
}
#signalBtn:disabled { background: gray; cursor: not-allowed; box-shadow: none; }
#signalBtn:active:not(:disabled) { transform: translateY(2px); }

.timer { margin-top: 12px; font-size: 13px; color: #00eaff; font-weight: bold;}
</style>
</head>

<body>

<!-- MODAL -->
<div class="modal" id="modal">
    <div class="modal-box">
        <h3>Kantora tanlang </h3>
        <div class="k-grid">
            <div class="k-item">coldbet</div>
            <div class="k-item">1win</div>
            <div class="k-item">Linebet</div>
            <div class="k-item">dbbet</div>
            <div class="k-item">1xbet</div>
            <div class="k-item">888starz</div>
            <div class="k-item">ultrapari</div>
            <div class="k-item">megapari</div>
            <div class="k-item">spinbetter</div>
        </div>
        <input type="number" placeholder="Kantora ID (faqat raqamlar)" id="kantoraId">
        <button class="confirm" id="confirmBtn">Tasdiqlash</button>
    </div>
</div>

<!-- APP -->
<div class="app">
    <div class="signal-overlay" id="overlay">
        <span id="signalText">Mining Block (PoW)...</span>
        <div class="progress-bar-container">
            <div class="progress-bar" id="progressBar"></div>
        </div>
    </div>

    <div class="top-info">
        <div class="clock" id="clock">00:00:00</div>
        <div class="online" id="status">ONLINE</div>
    </div>
    
    <h3>GAMES & MINES</h3>
    
    <!-- BTC HASH ALGORITHM -->
    <div class="hash-container">
        <div class="hash-title">BTCOIN ALGORITM :</div>
        <div class="hash-value" id="hashValue">Yuklanmoqda...</div>
    </div>

    <div class="grid" id="grid"></div>

    <button id="signalBtn">GET SIGNAL</button>
    <div class="timer" id="timer"></div>
</div>

<script>
// --- MODAL LOGIC ---
const modal = document.getElementById("modal");
const items = document.querySelectorAll(".k-item");
const confirmBtn = document.getElementById("confirmBtn");
const idInput = document.getElementById("kantoraId");
let selected = null;

items.forEach(el => {
    el.onclick = () => {
        items.forEach(i => i.classList.remove("active"));
        el.classList.add("active");
        selected = el.textContent;
    };
});

confirmBtn.onclick = () => {
    if(!selected) {
        alert("Iltimos, kantora tanlang!"); return;
    }
    if(idInput.value.trim().length < 1) {
        alert("Kantora ID kamida 1 ta raqamdan iborat bo'lishi kerak!"); return;
    }
    modal.style.opacity = "0";
    setTimeout(() => { modal.style.display = "none"; }, 300);
};

// --- FAKE BTC BLOCK HASH (Ko'rinish uchun Bitcoin block uslubi) ---
const hashValue = document.getElementById("hashValue");
function generateFakeBtcHash() {
    const chars = 'abcdef0123456789';
    let hash = '0000000000000000'; // Haqiqiy BTC bloki kabi nollar bilan boshlanadi
    for(let i = 0; i < 48; i++) {
        hash += chars[Math.floor(Math.random() * 16)];
    }
    hashValue.style.opacity = "0.2";
    setTimeout(() => {
        hashValue.textContent = hash;
        hashValue.style.opacity = "1";
    }, 200);
}
generateFakeBtcHash(); 
let fakeHashInterval = setInterval(generateFakeBtcHash, 10000); 

// --- GRID GENERATION ---
const grid = document.getElementById("grid");
for(let i = 0; i < 25; i++) {
    const d = document.createElement("div");
    d.className = "box";
    grid.appendChild(d);
}

function secureRandom(max) {
    const arr = new Uint32Array(1);
    crypto.getRandomValues(arr);
    return arr[0] % max;
}

// --- DOUBLE SHA-256 (BITCOIN ALGORITMI) ---
async function btcDoubleSha256(message) {
    const encoder = new TextEncoder();
    const data = encoder.encode(message);
    
    // 1-marta SHA-256
    const hash1 = await crypto.subtle.digest('SHA-256', data);
    
    // 2-marta SHA-256 (Aynan Bitcoin uslubi)
    const hash2 = await crypto.subtle.digest('SHA-256', hash1);
    
    return Array.from(new Uint8Array(hash2)).map(b => b.toString(16).padStart(2, '0')).join('');
}

// --- SIGNAL LOGIC VA YASHIRIN MAYNING ---
const btn = document.getElementById("signalBtn");
const overlay = document.getElementById("overlay");
const progressBar = document.getElementById("progressBar");
const signalText = document.getElementById("signalText");
const timerDiv = document.getElementById("timer");

btn.onclick = async () => {
    btn.disabled = true;
    const boxes = document.querySelectorAll(".box");
    boxes.forEach(b => { 
        b.classList.remove("active"); 
        b.textContent = ""; 
    });

    overlay.style.display = "flex";
    
    // Mining (Mayning) animatsiyasi
    let start = performance.now();
    let duration = 3000; // 3 soniya mayning jarayoni kabi
    
    function progress(now) {
        let p = Math.min(1, (now - start) / duration);
        progressBar.style.width = (p * 100) + "%";
        
        if(p < 0.5) signalText.textContent = "SEARCHING THE SERVER...";
        else if (p < 0.8) signalText.textContent = "SERVERGA YUKLANDI...";
        else signalText.textContent = "SERVER XACK QILINDI.....";

        if(now - start < duration) {
            requestAnimationFrame(progress);
        } else {
            overlay.style.display = "none";
        }
    }
    requestAnimationFrame(progress);
    
    // --- YASHIRIN BTC ALGORITMI VA NONCE (Proof of Work) ---
    const timestamp = Date.now();
    const baseData = `BTC_PROTOCOL_${selected}_${idInput.value}_${timestamp}`;
    
    // Simulyatsiya qilingan Nonce qidirish (Proof of Work)
    let nonce = secureRandom(999999);
    let rawData = `${baseData}_nonce:${nonce}`;
    
    // Double SHA-256 orqali yakuniy hash yaratish
    const btcHashResult = await btcDoubleSha256(rawData);
    
    // Konsolga sirli tarzda chiqarish (Developer ko'rishi uchun)
    console.log("⛏️ Mined Block Data:", rawData);
    console.log("⛓️ Double SHA-256 Hash:", btcHashResult);

    // Hash orqali 5 ta aniq pozitsiyani hisoblab olish
    let sel = [];
    let hashIndex = 0;
    
    while(sel.length < 5 && hashIndex < btcHashResult.length - 1) {
        let hexChunk = btcHashResult.substring(hashIndex, hashIndex + 2);
        let num = parseInt(hexChunk, 16) % 25;

        if(!sel.includes(num)) {
            sel.push(num);
        }
        hashIndex += 2;
    }

    // Ehtiyot chorasi (Agar takrorlanish ko'p bo'lsa)
    while(sel.length < 5) {
        let r = secureRandom(25);
        if(!sel.includes(r)) sel.push(r);
    }
    
    // --- 3 soniya kutamiz (Mayning animatsiyasi uchun) ---
    await new Promise(r => setTimeout(r, duration));

    // Validatsiya muvaffaqiyatli o'tgach, Ekranga real Hash ni chiqarib qo'yamiz (Nollar qo'shib BTC formatida)
    clearInterval(fakeHashInterval);
    hashValue.style.color = "#F7931A"; // Rangi o'zgaradi tasdiqlanganda
    hashValue.textContent = "0000000000" + btcHashResult.substring(10); 
    
    // Olmoslarni chiqarish
    sel.forEach((i, n) => {
        setTimeout(() => {
            boxes[i].classList.add("active");
            boxes[i].textContent = "💎";
        }, n * 750); 
    });

    // Kuting taymeri
    let cd = 10; 
    timerDiv.textContent = "Keyingi blokgacha: " + cd + "s";
    const t = setInterval(() => {
        cd--;
        if(cd > 0) {
            timerDiv.textContent = "Keyingi blokgacha: " + cd + "s";
        } else {
            clearInterval(t);
            timerDiv.textContent = "";
            btn.disabled = false;
            
            // Qayta fake hashni yurgizish
            hashValue.style.color = "#A0C3D2";
            fakeHashInterval = setInterval(generateFakeBtcHash, 10000);
        }
    }, 1000);
};

// --- CLOCK ---
setInterval(() => {
    document.getElementById("clock").textContent = new Date().toLocaleTimeString('uz-UZ');
}, 1000);

// --- ONLINE/OFFLINE STATUS ---
function updateStatus() {
    const s = document.getElementById("status");
    if(navigator.onLine) {
        s.textContent = " ONLINE"; s.className = "online";
    } else {
        s.textContent = " OFFLINE"; s.className = "offline";
    }
}
updateStatus();
window.addEventListener("online", updateStatus);
window.addEventListener("offline", updateStatus);
</script>

</body>
</html>
