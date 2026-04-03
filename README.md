<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ibo_ucatli Web Adventure</title>
    <style>
        /* Görsel düzenlemeler */
        body {
            margin: 0;
            padding: 0;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            height: 100vh;
            background-color: #1a1a1a;
            color: #fff;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            overflow: hidden;
        }

        h1 { margin-bottom: 10px; color: #00d4ff; text-shadow: 2px 2px 4px #000; }
        
        canvas {
            background-color: #2c3e50;
            border: 4px solid #00d4ff;
            border-radius: 8px;
            box-shadow: 0 0 20px rgba(0, 212, 255, 0.5);
            cursor: none; /* Mouse yerine klavye odaklı */
        }

        .ui {
            margin-top: 15px;
            padding: 10px 20px;
            background: rgba(0, 0, 0, 0.6);
            border-radius: 20px;
            font-size: 18px;
        }

        b { color: #ff4757; }
    </style>
</head>
<body>

    <h1>HTML5 Mini Game</h1>
    <canvas id="gameCanvas" width="800" height="500"></canvas>
    
    <div class="ui">
        Skor: <span id="scoreVal">0</span> | Durum: <span id="status">Hayatta</span>
    </div>

    <script>
        const canvas = document.getElementById("gameCanvas");
        const ctx = canvas.getContext("2d");
        const scoreElement = document.getElementById("scoreVal");
        const statusElement = document.getElementById("status");

        // Oyun Ayarları
        let score = 0;
        let gameActive = true;

        // Oyuncu Objesi
        const player = {
            x: 50,
            y: 250,
            size: 30,
            color: "#00d4ff",
            speed: 6
        };

        // Tuzaklar (Kırmızı Engeller)
        const traps = [
            { x: 200, y: 100, w: 50, h: 200 },
            { x: 400, y: 250, w: 50, h: 250 },
            { x: 600, y: 0, w: 50, h: 200 }
        ];

        // Hedef (Sarı Kare)
        const goal = {
            x: 730,
            y: 230,
            size: 40,
            color: "#f1c40f"
        };

        // Tuş takibi
        const keys = {};
        window.addEventListener("keydown", (e) => keys[e.code] = true);
        window.addEventListener("keyup", (e) => keys[e.code] = false);

        function checkCollision(rect1, rect2) {
            return rect1.x < rect2.x + rect2.w &&
                   rect1.x + rect1.size > rect2.x &&
                   rect1.y < rect2.y + rect2.h &&
                   rect1.y + rect1.size > rect2.y;
        }

        function update() {
            if (!gameActive) return;

            // Hareket Kontrolü
            if (keys["ArrowUp"] && player.y > 0) player.y -= player.speed;
            if (keys["ArrowDown"] && player.y < canvas.height - player.size) player.y += player.speed;
            if (keys["ArrowLeft"] && player.x > 0) player.x -= player.speed;
            if (keys["ArrowRight"] && player.x < canvas.width - player.size) player.x += player.speed;

            // Tuzak Çarpışma Kontrolü
            traps.forEach(trap => {
                if (checkCollision(player, trap)) {
                    player.x = 50;
                    player.y = 250;
                    statusElement.innerHTML = "<b>Vuruldun!</b>";
                    setTimeout(() => statusElement.innerText = "Hayatta", 1000);
                }
            });

            // Hedefe Ulaşma Kontrolü
            if (checkCollision(player, { x: goal.x, y: goal.y, w: goal.size, h: goal.size })) {
                score += 10;
                scoreElement.innerText = score;
                player.x = 50; // Başlangıca dön
                player.y = 250;
                statusElement.style.color = "#2ed573";
                statusElement.innerText = "BAŞARILI!";
                setTimeout(() => {
                    statusElement.style.color = "#fff";
                    statusElement.innerText = "Hayatta";
                }, 1000);
            }
        }

        function draw() {
            // Ekranı temizle
            ctx.clearRect(0, 0, canvas.width, canvas.height);

            // Izgara çizimi (Arkaplan detayı)
            ctx.strokeStyle = "#34495e";
            ctx.lineWidth = 1;
            for(let i=0; i<canvas.width; i+=50) {
                ctx.beginPath(); ctx.moveTo(i,0); ctx.lineTo(i, canvas.height); ctx.stroke();
            }
            for(let i=0; i<canvas.height; i+=50) {
                ctx.beginPath(); ctx.moveTo(0,i); ctx.lineTo(canvas.width, i); ctx.stroke();
            }

            // Tuzakları Çiz
            ctx.fillStyle = "#ff4757";
            traps.forEach(trap => {
                ctx.fillRect(trap.x, trap.y, trap.w, trap.h);
                // Parlama efekti
                ctx.shadowBlur = 15;
                ctx.shadowColor = "#ff4757";
            });

            // Hedefi Çiz
            ctx.shadowBlur = 20;
            ctx.shadowColor = "#f1c40f";
            ctx.fillStyle = goal.color;
            ctx.fillRect(goal.x, goal.y, goal.size, goal.size);

            // Oyuncuyu Çiz
            ctx.shadowBlur = 10;
            ctx.shadowColor = "#00d4ff";
            ctx.fillStyle = player.color;
            ctx.fillRect(player.x, player.y, player.size, player.size);
            
            // Gölgeyi sıfırla (Performans için)
            ctx.shadowBlur = 0;

            requestAnimationFrame(gameLoop);
        }

        function gameLoop() {
            update();
            draw();
        }

        // Başlat
        gameLoop();
    </script>
</body>
</html>
