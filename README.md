# Kus-Vurma-Oyunu
Bu oyunda size verilen mermileri dikkatlice kullanıp, en çok sayıda kuşu vurmanız istenmektedir. Teçhizat toplayıp, mermi sayınızı artırabilirsiniz. Bombaya dikkat! 
<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Keskin Nişancı - Kuş Avı</title>
    <style>
        body {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            background: linear-gradient(135deg, #87CEEB 0%, #98FB98 100%);
            font-family: 'Arial', sans-serif;
            overflow: hidden;
            cursor: crosshair;
            user-select: none;
        }

        .game-container {
            position: relative;
            width: 100vw;
            height: 100vh;
            overflow: hidden;
        }

        .hud {
            position: fixed;
            top: 20px;
            left: 20px;
            z-index: 1000;
            background: rgba(0, 0, 0, 0.8);
            color: white;
            padding: 15px 25px;
            border-radius: 15px;
            font-size: 18px;
            font-weight: bold;
        }

        .bird {
            position: absolute;
            width: 60px;
            height: 40px;
            cursor: crosshair;
            transition: transform 0.1s ease;
        }

        .bird:hover {
            transform: scale(1.1);
        }

        .bird svg {
            width: 100%;
            height: 100%;
            filter: drop-shadow(2px 2px 4px rgba(0,0,0,0.3));
        }

        .crosshair {
            position: fixed;
            width: 30px;
            height: 30px;
            pointer-events: none;
            z-index: 999;
            transform: translate(-50%, -50%);
        }

        .rifle {
            position: fixed;
            bottom: 20px;
            right: 20px;
            width: 450px;
            height: 150px;
            pointer-events: none;
            z-index: 998;
            transform-origin: 80% 80%;
            transition: transform 0.1s ease;
            filter: drop-shadow(5px 5px 12px rgba(0,0,0,0.6));
        }

        .muzzle-flash {
            position: absolute;
            width: 30px;
            height: 30px;
            background: radial-gradient(circle, #FFFF00, #FF6B35, #FF0000);
            border-radius: 50%;
            pointer-events: none;
            animation: muzzleFlash 0.2s ease-out forwards;
        }

        @keyframes muzzleFlash {
            0% {
                transform: scale(0);
                opacity: 1;
            }
            50% {
                transform: scale(2);
                opacity: 0.8;
            }
            100% {
                transform: scale(0.5);
                opacity: 0;
            }
        }

        .bullet {
            position: absolute;
            width: 4px;
            height: 12px;
            background: linear-gradient(to bottom, #FFD700, #FFA500);
            border-radius: 2px;
            pointer-events: none;
            z-index: 500;
        }

        .falling-bird {
            animation: fallDown 1.5s ease-in forwards;
        }

        @keyframes fallDown {
            0% {
                transform: translateY(0) rotate(0deg);
                opacity: 1;
            }
            100% {
                transform: translateY(500px) rotate(180deg);
                opacity: 0.3;
            }
        }

        .blood-effect {
            position: absolute;
            width: 8px;
            height: 8px;
            background: #8B0000;
            border-radius: 50%;
            pointer-events: none;
            animation: bloodSplatter 0.8s ease-out forwards;
        }

        @keyframes bloodSplatter {
            0% {
                transform: scale(0);
                opacity: 1;
            }
            50% {
                transform: scale(2);
                opacity: 0.8;
            }
            100% {
                transform: scale(0.5) translateY(20px);
                opacity: 0;
            }
        }

        .explosion-effect {
            position: absolute;
            width: 100px;
            height: 100px;
            background: radial-gradient(circle, #FFD700, #FF6B35, #FF0000, #8B0000);
            border-radius: 50%;
            pointer-events: none;
            animation: explosion 1s ease-out forwards;
        }

        @keyframes explosion {
            0% {
                transform: scale(0);
                opacity: 1;
            }
            50% {
                transform: scale(3);
                opacity: 0.9;
            }
            100% {
                transform: scale(5);
                opacity: 0;
            }
        }

        .hit-effect {
            position: absolute;
            color: #FF6B35;
            font-size: 24px;
            font-weight: bold;
            pointer-events: none;
            animation: hitEffect 1s ease-out forwards;
        }

        @keyframes hitEffect {
            0% {
                transform: translateY(0) scale(1);
                opacity: 1;
            }
            100% {
                transform: translateY(-50px) scale(1.5);
                opacity: 0;
            }
        }

        .game-over {
            position: fixed;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            background: rgba(0, 0, 0, 0.9);
            color: white;
            padding: 40px;
            border-radius: 20px;
            text-align: center;
            z-index: 2000;
            display: none;
        }

        .game-over h2 {
            margin: 0 0 20px 0;
            font-size: 32px;
            color: #FFD700;
        }

        .game-over p {
            margin: 10px 0;
            font-size: 18px;
        }

        .restart-btn {
            background: #4CAF50;
            color: white;
            border: none;
            padding: 15px 30px;
            font-size: 18px;
            border-radius: 10px;
            cursor: pointer;
            margin-top: 20px;
            transition: background 0.3s ease;
        }

        .restart-btn:hover {
            background: #45a049;
        }

        .clouds {
            position: absolute;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: -1;
        }

        .cloud {
            position: absolute;
            background: rgba(255, 255, 255, 0.8);
            border-radius: 50px;
            animation: cloudMove 20s linear infinite;
        }

        @keyframes cloudMove {
            from { transform: translateX(-200px); }
            to { transform: translateX(calc(100vw + 200px)); }
        }

        @keyframes sparkle {
            0% {
                transform: scale(0);
                opacity: 1;
            }
            50% {
                transform: scale(1.5);
                opacity: 0.8;
            }
            100% {
                transform: scale(0.5);
                opacity: 0;
            }
        }

        @keyframes smokeRise {
            0% {
                transform: scale(0.5) translateY(0);
                opacity: 0.8;
            }
            50% {
                transform: scale(1.2) translateY(-30px);
                opacity: 0.6;
            }
            100% {
                transform: scale(2) translateY(-80px);
                opacity: 0;
            }
        }
    </style>
</head>
<body>
    <div class="game-container" id="gameContainer">
        <div class="hud">
            <div>Mermi: <span id="bullets">20</span></div>
            <div>Puan: <span id="score">0</span></div>
        </div>

        <div class="crosshair" id="crosshair">
            <svg viewBox="0 0 30 30" fill="none" xmlns="http://www.w3.org/2000/svg">
                <circle cx="15" cy="15" r="12" stroke="red" stroke-width="2" fill="none"/>
                <line x1="15" y1="3" x2="15" y2="9" stroke="red" stroke-width="2"/>
                <line x1="15" y1="21" x2="15" y2="27" stroke="red" stroke-width="2"/>
                <line x1="3" y1="15" x2="9" y2="15" stroke="red" stroke-width="2"/>
                <line x1="21" y1="15" x2="27" y2="15" stroke="red" stroke-width="2"/>
                <circle cx="15" cy="15" r="2" fill="red"/>
            </svg>
        </div>

        <div class="rifle" id="rifle">
            <svg viewBox="0 0 450 150" xmlns="http://www.w3.org/2000/svg">
                <!-- Ana gövde (receiver) -->
                <rect x="50" y="60" width="280" height="22" fill="#1C1C1C" rx="5"/>
                <rect x="52" y="62" width="276" height="18" fill="#2F2F2F" rx="4"/>
                <rect x="54" y="64" width="272" height="14" fill="#4A4A4A" rx="3"/>
                
                <!-- Namlu -->
                <rect x="330" y="63" width="85" height="16" fill="#0A0A0A" rx="8"/>
                <rect x="332" y="65" width="81" height="12" fill="#000000" rx="6"/>
                <rect x="334" y="67" width="77" height="8" fill="#1A1A1A" rx="4"/>
                
                <!-- Dipçik (stock) -->
                <path d="M50 60 L12 40 L5 45 L5 85 L12 90 L50 82 Z" fill="#654321"/>
                <path d="M50 62 L18 45 L14 48 L14 82 L18 85 L50 80 Z" fill="#8B4513"/>
                <path d="M50 64 L22 48 L20 50 L20 80 L22 82 L50 78 Z" fill="#A0522D"/>
                <rect x="8" y="52" width="12" height="30" fill="#D2691E" rx="3"/>
                <rect x="10" y="54" width="8" height="26" fill="#CD853F" rx="2"/>
                
                <!-- Tetik koruması -->
                <path d="M100 82 Q120 98 140 82 Q120 65 100 82" fill="#1C1C1C"/>
                <path d="M102 82 Q120 95 138 82 Q120 68 102 82" fill="#2F2F2F"/>
                <path d="M104 82 Q120 92 136 82 Q120 70 104 82" fill="#4A4A4A"/>
                
                <!-- Tetik -->
                <ellipse cx="120" cy="80" rx="5" ry="10" fill="#FFD700"/>
                <ellipse cx="120" cy="80" rx="3" ry="8" fill="#FFA500"/>
                <ellipse cx="120" cy="80" rx="1" ry="6" fill="#FF8C00"/>
                
                <!-- Dürbün sistemi (scope) -->
                <ellipse cx="220" cy="45" rx="65" ry="15" fill="#0A0A0A"/>
                <ellipse cx="220" cy="45" rx="60" ry="12" fill="#1C1C1C"/>
                <ellipse cx="220" cy="45" rx="55" ry="9" fill="#2F2F2F"/>
                <ellipse cx="220" cy="45" rx="50" ry="7" fill="#4169E1" opacity="0.9"/>
                <ellipse cx="220" cy="45" rx="45" ry="5" fill="#87CEEB" opacity="0.8"/>
                <circle cx="220" cy="45" r="3" fill="#FF0000" opacity="0.8"/>
                <circle cx="220" cy="45" r="1" fill="#FFFFFF" opacity="0.9"/>
                
                <!-- Dürbün ayakları -->
                <rect x="180" y="60" width="6" height="10" fill="#1C1C1C"/>
                <rect x="254" y="60" width="6" height="10" fill="#1C1C1C"/>
                <rect x="181" y="61" width="4" height="8" fill="#4A4A4A"/>
                <rect x="255" y="61" width="4" height="8" fill="#4A4A4A"/>
                
                <!-- Kayış bağlantıları -->
                <circle cx="75" cy="60" r="4" fill="#654321"/>
                <circle cx="270" cy="60" r="4" fill="#654321"/>
                <circle cx="75" cy="60" r="2" fill="#8B4513"/>
                <circle cx="270" cy="60" r="2" fill="#8B4513"/>
                <line x1="75" y1="56" x2="75" y2="35" stroke="#8B4513" stroke-width="5"/>
                <line x1="270" y1="56" x2="270" y2="35" stroke="#8B4513" stroke-width="5"/>
                
                <!-- Gövde detayları ve ventilasyon -->
                <rect x="140" y="65" width="5" height="10" fill="#0A0A0A"/>
                <rect x="170" y="65" width="5" height="10" fill="#0A0A0A"/>
                <rect x="200" y="65" width="5" height="10" fill="#0A0A0A"/>
                <rect x="290" y="65" width="5" height="10" fill="#0A0A0A"/>
                
                <!-- Namlu freni -->
                <rect x="400" y="66" width="18" height="12" fill="#1C1C1C" rx="6"/>
                <rect x="402" y="68" width="14" height="8" fill="#2F2F2F" rx="4"/>
                <rect x="404" y="70" width="10" height="4" fill="#4A4A4A" rx="2"/>
                
                <!-- Namlu ucu -->
                <circle cx="415" cy="71" r="8" fill="#000000"/>
                <circle cx="415" cy="71" r="5" fill="#0A0A0A"/>
                <circle cx="415" cy="71" r="3" fill="#1A1A1A"/>
                
                <!-- Picatinny raylar -->
                <rect x="120" y="60" width="150" height="3" fill="#0A0A0A"/>
                <rect x="122" y="61" width="146" height="2" fill="#2F2F2F"/>
                <rect x="124" y="61.5" width="142" height="1" fill="#4A4A4A"/>
                
                <!-- Şarjör -->
                <rect x="160" y="82" width="32" height="20" fill="#1C1C1C" rx="3"/>
                <rect x="162" y="84" width="28" height="16" fill="#2F2F2F" rx="2"/>
                <rect x="164" y="86" width="24" height="12" fill="#4A4A4A" rx="1"/>
                
                <!-- Kabza (pistol grip) -->
                <path d="M105 82 L105 105 Q105 112 112 112 L145 112 Q152 112 152 105 L152 90" fill="#654321"/>
                <path d="M107 84 L107 103 Q107 109 112 109 L143 109 Q149 109 149 103 L149 92" fill="#8B4513"/>
                <path d="M109 86 L109 101 Q109 106 112 106 L141 106 Q146 106 146 101 L146 94" fill="#A0522D"/>
                
                <!-- Ön kabza -->
                <rect x="280" y="75" width="50" height="12" fill="#1C1C1C" rx="6"/>
                <rect x="282" y="77" width="46" height="8" fill="#2F2F2F" rx="4"/>
                <rect x="284" y="79" width="42" height="4" fill="#4A4A4A" rx="2"/>
                
                <!-- Gövde üzerinde vida ve detaylar -->
                <circle cx="90" cy="71" r="2" fill="#0A0A0A"/>
                <circle cx="310" cy="71" r="2" fill="#0A0A0A"/>
                <circle cx="90" cy="71" r="1" fill="#2F2F2F"/>
                <circle cx="310" cy="71" r="1" fill="#2F2F2F"/>
                
                <!-- Ejection port -->
                <rect x="240" y="64" width="25" height="6" fill="#000000" rx="3"/>
                <rect x="242" y="65" width="21" height="4" fill="#0A0A0A" rx="2"/>
            </svg>
        </div>

        <div class="clouds" id="clouds"></div>

        <div class="game-over" id="gameOver">
            <h2>Oyun Bitti!</h2>
            <p>Toplam Puan: <span id="finalScore">0</span></p>
            <p>Vurduğunuz Kuş: <span id="finalBirds">0</span></p>
            <button class="restart-btn" onclick="restartGame()">Tekrar Oyna</button>
        </div>
    </div>

    <script>
        let bullets = 20;
        let score = 0;
        let gameActive = true;
        let birds = [];
        let birdId = 0;

        // Nişangah ve tüfek takibi
        document.addEventListener('mousemove', (e) => {
            const crosshair = document.getElementById('crosshair');
            const rifle = document.getElementById('rifle');
            
            crosshair.style.left = e.clientX + 'px';
            crosshair.style.top = e.clientY + 'px';
            
            // Tüfeği fareye doğru çevir
            const centerX = window.innerWidth - 225; // Tüfeğin merkez noktası
            const centerY = window.innerHeight - 75;  // Tüfeğin merkez noktası
            const angle = Math.atan2(e.clientY - centerY, e.clientX - centerX);
            const degrees = angle * (180 / Math.PI);
            
            rifle.style.transform = `rotate(${degrees}deg)`;
        });

        // Ateş etme
        document.addEventListener('click', (e) => {
            if (!gameActive || bullets <= 0) return;
            
            bullets--;
            document.getElementById('bullets').textContent = bullets;
            
            // Tüfek namlusundan mermi çıkış pozisyonu hesapla
            const rifle = document.getElementById('rifle');
            const rifleRect = rifle.getBoundingClientRect();
            const centerX = window.innerWidth - 225; // Tüfeğin merkez noktası
            const centerY = window.innerHeight - 75;  // Tüfeğin merkez noktası
            const angle = Math.atan2(e.clientY - centerY, e.clientX - centerX);
            
            // Namlu ucundan mermi başlangıç pozisyonu (tüfeğin tam namlu ucundan)
            const muzzleLength = 190; // Namlu ucuna kadar olan mesafe
            const bulletStartX = centerX + Math.cos(angle) * muzzleLength;
            const bulletStartY = centerY + Math.sin(angle) * muzzleLength;
            
            // Ateş efekti (namlu ucunda)
            createMuzzleFlash(bulletStartX, bulletStartY);
            
            // Mermi animasyonu
            fireBullet(bulletStartX, bulletStartY, e.clientX, e.clientY);
            
            // Oyun bitişi kontrolü
            if (bullets <= 0) {
                setTimeout(endGame, 1000);
            }
        });

        function createBird() {
            if (!gameActive) return;
            
            const bird = document.createElement('div');
            bird.className = 'bird';
            bird.id = 'bird-' + birdId++;
            
            // %6 şansla teçhizat oluştur
            const isSupply = Math.random() < 0.06;
            // %19 şansla bomba oluştur (teçhizat değilse)
            const isBomb = !isSupply && Math.random() < 0.19;
            // %15 şansla Herkül kuşu oluştur (bomba ve teçhizat değilse)
            const isHercules = !isBomb && !isSupply && Math.random() < 0.15;
            
            if (isSupply) {
                bird.classList.add('supply');
                bird.style.width = '80px';
                bird.style.height = '100px';
                
                bird.innerHTML = `
                    <svg viewBox="0 0 80 100" xmlns="http://www.w3.org/2000/svg">
                        <!-- Paraşüt gölgesi -->
                        <ellipse cx="42" cy="22" rx="32" ry="8" fill="#000000" opacity="0.2"/>
                        
                        <!-- Ana paraşüt kubbesi -->
                        <path d="M8 25 Q40 8 72 25 Q72 40 40 45 Q8 40 8 25" fill="#FF4500"/>
                        <path d="M12 27 Q40 12 68 27 Q68 38 40 42 Q12 38 12 27" fill="#FF6B35"/>
                        <path d="M16 29 Q40 16 64 29 Q64 36 40 39 Q16 36 16 29" fill="#FFD700"/>
                        <path d="M20 31 Q40 20 60 31 Q60 34 40 36 Q20 34 20 31" fill="#FFFFFF"/>
                        
                        <!-- Paraşüt segmentleri -->
                        <path d="M20 31 Q30 20 40 31" fill="none" stroke="#FF4500" stroke-width="1"/>
                        <path d="M40 31 Q50 20 60 31" fill="none" stroke="#FF4500" stroke-width="1"/>
                        <path d="M25 32 Q35 22 45 32" fill="none" stroke="#FF6B35" stroke-width="0.5"/>
                        <path d="M35 32 Q45 22 55 32" fill="none" stroke="#FF6B35" stroke-width="0.5"/>
                        
                        <!-- Paraşüt ipleri (daha gerçekçi) -->
                        <line x1="20" y1="36" x2="28" y2="62" stroke="#2F4F4F" stroke-width="1.5"/>
                        <line x1="30" y1="38" x2="32" y2="62" stroke="#2F4F4F" stroke-width="1.5"/>
                        <line x1="40" y1="39" x2="40" y2="62" stroke="#2F4F4F" stroke-width="1.5"/>
                        <line x1="50" y1="38" x2="48" y2="62" stroke="#2F4F4F" stroke-width="1.5"/>
                        <line x1="60" y1="36" x2="52" y2="62" stroke="#2F4F4F" stroke-width="1.5"/>
                        
                        <!-- İp bağlantı noktaları -->
                        <circle cx="20" cy="36" r="1.5" fill="#8B4513"/>
                        <circle cx="30" cy="38" r="1.5" fill="#8B4513"/>
                        <circle cx="40" cy="39" r="1.5" fill="#8B4513"/>
                        <circle cx="50" cy="38" r="1.5" fill="#8B4513"/>
                        <circle cx="60" cy="36" r="1.5" fill="#8B4513"/>
                        
                        <!-- Teçhizat kutusu gölgesi -->
                        <rect x="26" y="85" width="28" height="3" fill="#000000" opacity="0.3" rx="1"/>
                        
                        <!-- Ana teçhizat kutusu -->
                        <rect x="25" y="62" width="30" height="22" fill="#654321" rx="2"/>
                        <rect x="26" y="63" width="28" height="20" fill="#8B4513" rx="1"/>
                        <rect x="27" y="64" width="26" height="18" fill="#A0522D" rx="1"/>
                        
                        <!-- Kutu üst kapağı -->
                        <rect x="25" y="62" width="30" height="4" fill="#4A4A4A" rx="2"/>
                        <rect x="26" y="63" width="28" height="2" fill="#696969" rx="1"/>
                        
                        <!-- Metal bantlar -->
                        <rect x="25" y="68" width="30" height="2" fill="#2F2F2F"/>
                        <rect x="25" y="76" width="30" height="2" fill="#2F2F2F"/>
                        
                        <!-- Kilit mekanizması -->
                        <rect x="37" y="62" width="6" height="6" fill="#1C1C1C" rx="1"/>
                        <circle cx="40" cy="65" r="1.5" fill="#FFD700"/>
                        
                        <!-- Askeri işaretler -->
                        <rect x="29" y="70" width="8" height="1" fill="#FFFFFF"/>
                        <rect x="32" y="69" width="2" height="3" fill="#FFFFFF"/>
                        
                        <!-- Mermi simgeleri (daha detaylı) -->
                        <ellipse cx="32" cy="78" rx="1.5" ry="2" fill="#FFD700"/>
                        <ellipse cx="36" cy="78" rx="1.5" ry="2" fill="#FFD700"/>
                        <ellipse cx="40" cy="78" rx="1.5" ry="2" fill="#FFD700"/>
                        <ellipse cx="44" cy="78" rx="1.5" ry="2" fill="#FFD700"/>
                        <ellipse cx="48" cy="78" rx="1.5" ry="2" fill="#FFD700"/>
                        
                        <!-- Kutu kenar detayları -->
                        <rect x="25" y="62" width="30" height="22" fill="none" stroke="#2F2F2F" stroke-width="1" rx="2"/>
                        <line x1="25" y1="66" x2="55" y2="66" stroke="#1C1C1C" stroke-width="0.5"/>
                        <line x1="25" y1="80" x2="55" y2="80" stroke="#1C1C1C" stroke-width="0.5"/>
                        
                        <!-- Köşe vidaları -->
                        <circle cx="27" cy="64" r="0.8" fill="#1C1C1C"/>
                        <circle cx="53" cy="64" r="0.8" fill="#1C1C1C"/>
                        <circle cx="27" cy="82" r="0.8" fill="#1C1C1C"/>
                        <circle cx="53" cy="82" r="0.8" fill="#1C1C1C"/>
                        
                        <!-- Parlama efekti (daha ince) -->
                        <circle cx="40" cy="73" r="18" fill="none" stroke="#00FF00" stroke-width="1" opacity="0.4" stroke-dasharray="2,4">
                            <animate attributeName="stroke-opacity" values="0.2;0.6;0.2" dur="2s" repeatCount="indefinite"/>
                            <animate attributeName="r" values="16;20;16" dur="2s" repeatCount="indefinite"/>
                        </circle>
                    </svg>
                `;
            } else if (isBomb) {
                bird.classList.add('bomb');
                bird.style.width = '70px';
                bird.style.height = '70px';
                
                bird.innerHTML = `
                    <svg viewBox="0 0 70 70" xmlns="http://www.w3.org/2000/svg">
                        <circle cx="35" cy="40" r="25" fill="#1C1C1C"/>
                        <circle cx="35" cy="40" r="22" fill="#2F2F2F"/>
                        <circle cx="35" cy="40" r="18" fill="#0A0A0A"/>
                        <rect x="32" y="15" width="6" height="15" fill="#8B4513" rx="3"/>
                        <ellipse cx="35" cy="12" rx="8" ry="4" fill="#FF4500"/>
                        <ellipse cx="35" cy="12" rx="6" ry="3" fill="#FF6B35"/>
                        <ellipse cx="35" cy="12" rx="4" ry="2" fill="#FFD700"/>
                        <circle cx="28" cy="35" r="2" fill="#FF0000"/>
                        <circle cx="42" cy="45" r="2" fill="#FF0000"/>
                        <text x="35" y="45" text-anchor="middle" fill="#FF0000" font-size="12" font-weight="bold">💣</text>
                        <circle cx="35" cy="40" r="28" fill="none" stroke="#FF0000" stroke-width="2" opacity="0.5" stroke-dasharray="5,5">
                            <animate attributeName="stroke-opacity" values="0.5;1;0.5" dur="1s" repeatCount="indefinite"/>
                        </circle>
                    </svg>
                `;
            } else if (isHercules) {
                bird.classList.add('hercules');
                bird.style.width = '80px';
                bird.style.height = '60px';
                
                bird.innerHTML = `
                    <svg viewBox="0 0 80 60" xmlns="http://www.w3.org/2000/svg">
                        <ellipse cx="60" cy="30" rx="16" ry="12" fill="#FFD700"/>
                        <ellipse cx="40" cy="27" rx="24" ry="18" fill="#FFD700"/>
                        <circle cx="56" cy="24" r="3" fill="black"/>
                        <polygon points="69,27 78,22 78,32" fill="#FF6B35"/>
                        <path d="M20 37 Q10 22 20 18 Q30 22 20 37" fill="#FFD700" opacity="0.9"/>
                        <path d="M20 37 Q10 45 20 49 Q30 45 20 37" fill="#FFD700" opacity="0.9"/>
                        <circle cx="40" cy="27" r="25" fill="none" stroke="#FF6B35" stroke-width="2" opacity="0.7"/>
                        <text x="40" y="32" text-anchor="middle" fill="#FF6B35" font-size="8" font-weight="bold">H</text>
                    </svg>
                `;
            } else {
                // Normal kuş
                const colors = ['#8B4513', '#654321', '#A0522D', '#D2691E', '#CD853F'];
                const color = colors[Math.floor(Math.random() * colors.length)];
                
                bird.innerHTML = `
                    <svg viewBox="0 0 60 40" xmlns="http://www.w3.org/2000/svg">
                        <ellipse cx="45" cy="20" rx="12" ry="8" fill="${color}"/>
                        <ellipse cx="30" cy="18" rx="18" ry="12" fill="${color}"/>
                        <circle cx="42" cy="16" r="2" fill="black"/>
                        <polygon points="52,18 58,15 58,21" fill="#FFA500"/>
                        <path d="M15 25 Q8 15 15 12 Q22 15 15 25" fill="${color}" opacity="0.8"/>
                        <path d="M15 25 Q8 30 15 33 Q22 30 15 25" fill="${color}" opacity="0.8"/>
                    </svg>
                `;
            }
            
            let startY, direction, speed;
            
            if (isSupply) {
                // Teçhizat yukarıdan aşağı düşer
                startY = -100;
                direction = 0; // Dikey hareket
                speed = Math.random() * 1 + 2; // Yavaş düşüş
                bird.style.top = startY + 'px';
                bird.style.left = (Math.random() * (window.innerWidth - 80)) + 'px';
            } else {
                // Rastgele başlangıç pozisyonu (orta bölgede)
                startY = Math.random() * (window.innerHeight - 300) + 150;
                direction = Math.random() > 0.5 ? 1 : -1;
                if (isBomb) {
                    speed = Math.random() * 2 + 3; // Bomba orta hızda
                } else if (isHercules) {
                    speed = Math.random() * 2 + 3; // Herkül orta hızda
                } else {
                    speed = Math.random() * 3 + 2; // Normal kuş
                }
                
                bird.style.top = startY + 'px';
                if (direction > 0) {
                    bird.style.left = (isBomb ? '-70px' : (isHercules ? '-80px' : '-60px'));
                } else {
                    bird.style.left = window.innerWidth + 'px';
                }
            }
            
            document.getElementById('gameContainer').appendChild(bird);
            birds.push({element: bird, direction, speed, y: startY, isHercules, isBomb, isSupply});
            
            // Kuş/bomba/teçhizat animasyonu
            animateBird(bird, direction, speed, isHercules, isBomb, isSupply);
        }

        function animateBird(bird, direction, speed, isHercules = false, isBomb = false, isSupply = false) {
            let position, verticalPosition;
            
            if (isSupply) {
                // Teçhizat dikey hareket
                verticalPosition = -100;
            } else if (direction > 0) {
                position = isBomb ? -70 : (isHercules ? -80 : -60);
            } else {
                position = window.innerWidth;
            }
            
            function move() {
                if (!gameActive || !bird.parentNode) return;
                
                if (isSupply) {
                    // Teçhizat aşağı düşer
                    verticalPosition += speed;
                    bird.style.top = verticalPosition + 'px';
                    
                    // Paraşüt sallanması
                    const sway = Math.sin(Date.now() * 0.003) * 10;
                    bird.style.transform = `translateX(${sway}px)`;
                    
                    if (verticalPosition < window.innerHeight + 100) {
                        requestAnimationFrame(move);
                    } else {
                        if (bird.parentNode) {
                            bird.remove();
                            birds = birds.filter(b => b.element !== bird);
                        }
                    }
                } else {
                    // Normal yatay hareket
                    position += direction * speed;
                    bird.style.left = position + 'px';
                    
                    // Hafif yukarı aşağı hareket
                    const wobble = Math.sin(Date.now() * 0.01) * 20;
                    if (isBomb) {
                        // Bomba hafif sallanır
                        bird.style.transform = `translateY(${wobble}px) scaleX(${direction > 0 ? 1 : -1}) rotate(${Math.sin(Date.now() * 0.005) * 5}deg)`;
                    } else {
                        bird.style.transform = `translateY(${wobble}px) scaleX(${direction > 0 ? 1 : -1})`;
                    }
                    
                    const exitPoint = isBomb ? 70 : (isHercules ? 80 : 60);
                    if ((direction > 0 && position < window.innerWidth + exitPoint) || 
                        (direction < 0 && position > -exitPoint)) {
                        requestAnimationFrame(move);
                    } else {
                        if (bird.parentNode) {
                            bird.remove();
                            birds = birds.filter(b => b.element !== bird);
                        }
                    }
                }
            }
            
            requestAnimationFrame(move);
        }

        function hitBird(bird, x, y) {
            const birdData = birds.find(b => b.element === bird);
            const isHercules = birdData && birdData.isHercules;
            const isBomb = birdData && birdData.isBomb;
            const isSupply = birdData && birdData.isSupply;
            
            // Bomba vurulduğunda oyun biter!
            if (isBomb) {
                createExplosion(x, y);
                createHitEffect(x, y, 'BOOM!');
                
                // Kuşu listeden çıkar
                birds = birds.filter(b => b.element !== bird);
                bird.remove();
                
                // Oyunu bitir
                setTimeout(() => {
                    endGame();
                }, 1000);
                return;
            }
            
            // Teçhizat vurulduğunda 5 mermi bonus
            if (isSupply) {
                bullets += 5;
                document.getElementById('bullets').textContent = bullets;
                createHitEffect(x, y, '+5 Mermi!');
                
                // Teçhizat efekti (yeşil parıltı)
                createSupplyEffect(x, y);
                
                // Kuşu listeden çıkar
                birds = birds.filter(b => b.element !== bird);
                bird.remove();
                return;
            }
            
            score++;
            document.getElementById('score').textContent = score;
            
            // Kan efekti oluştur
            createBloodEffect(x, y);
            
            // Herkül kuşu vurulduğunda bonus mermi
            if (isHercules) {
                bullets += 2;
                document.getElementById('bullets').textContent = bullets;
                createHitEffect(x, y, '+2 Mermi!');
            } else {
                createHitEffect(x, y, '+1');
            }
            
            // Kuşu düşürme animasyonu
            bird.classList.add('falling-bird');
            bird.style.pointerEvents = 'none'; // Düşerken tıklanamaz
            
            // Kuşu listeden çıkar ama elementi hemen kaldırma
            birds = birds.filter(b => b.element !== bird);
            
            // 1.5 saniye sonra kuşu tamamen kaldır
            setTimeout(() => {
                if (bird.parentNode) {
                    bird.remove();
                }
            }, 1500);
        }

        function createMuzzleFlash(x, y) {
            const flash = document.createElement('div');
            flash.className = 'muzzle-flash';
            flash.style.left = (x - 15) + 'px';
            flash.style.top = (y - 15) + 'px';
            document.body.appendChild(flash);
            
            setTimeout(() => flash.remove(), 200);
        }

        function createBloodEffect(x, y) {
            // Birkaç kan damlası oluştur
            for (let i = 0; i < 5; i++) {
                const blood = document.createElement('div');
                blood.className = 'blood-effect';
                
                // Rastgele pozisyon offset
                const offsetX = (Math.random() - 0.5) * 30;
                const offsetY = (Math.random() - 0.5) * 30;
                
                blood.style.left = (x + offsetX) + 'px';
                blood.style.top = (y + offsetY) + 'px';
                blood.style.animationDelay = (i * 0.1) + 's';
                
                document.body.appendChild(blood);
                
                setTimeout(() => blood.remove(), 800);
            }
        }

        function createExplosion(x, y) {
            // Ana patlama efekti - büyük ateş topu
            const explosion = document.createElement('div');
            explosion.style.position = 'absolute';
            explosion.style.width = '120px';
            explosion.style.height = '120px';
            explosion.style.left = (x - 60) + 'px';
            explosion.style.top = (y - 60) + 'px';
            explosion.style.background = 'radial-gradient(circle, #FFFF00 0%, #FF6B35 30%, #FF0000 60%, #8B0000 100%)';
            explosion.style.borderRadius = '50%';
            explosion.style.pointerEvents = 'none';
            explosion.style.animation = 'explosion 1.2s ease-out forwards';
            explosion.style.boxShadow = '0 0 50px #FF6B35, inset 0 0 30px #FFFF00';
            document.body.appendChild(explosion);
            
            // İkinci dalga patlama
            setTimeout(() => {
                const secondWave = document.createElement('div');
                secondWave.style.position = 'absolute';
                secondWave.style.width = '80px';
                secondWave.style.height = '80px';
                secondWave.style.left = (x - 40) + 'px';
                secondWave.style.top = (y - 40) + 'px';
                secondWave.style.background = 'radial-gradient(circle, #FFD700 0%, #FF4500 50%, #8B0000 100%)';
                secondWave.style.borderRadius = '50%';
                secondWave.style.pointerEvents = 'none';
                secondWave.style.animation = 'explosion 0.8s ease-out forwards';
                secondWave.style.opacity = '0.8';
                document.body.appendChild(secondWave);
                setTimeout(() => secondWave.remove(), 800);
            }, 200);
            
            // Ateş parçacıkları - daha çok ve gerçekçi
            for (let i = 0; i < 15; i++) {
                const particle = document.createElement('div');
                particle.style.position = 'absolute';
                particle.style.width = Math.random() * 20 + 10 + 'px';
                particle.style.height = Math.random() * 20 + 10 + 'px';
                particle.style.background = i % 3 === 0 ? '#FFFF00' : (i % 3 === 1 ? '#FF6B35' : '#FF0000');
                particle.style.borderRadius = '50%';
                particle.style.pointerEvents = 'none';
                
                const angle = (i / 15) * Math.PI * 2 + (Math.random() - 0.5) * 0.5;
                const distance = Math.random() * 80 + 40;
                const particleX = x + Math.cos(angle) * distance;
                const particleY = y + Math.sin(angle) * distance;
                
                particle.style.left = particleX + 'px';
                particle.style.top = particleY + 'px';
                particle.style.animation = `explosion ${Math.random() * 0.5 + 0.8}s ease-out forwards`;
                particle.style.animationDelay = (Math.random() * 0.3) + 's';
                particle.style.boxShadow = `0 0 10px ${particle.style.background}`;
                
                document.body.appendChild(particle);
                setTimeout(() => particle.remove(), 1300);
            }
            
            // Duman efekti
            for (let i = 0; i < 8; i++) {
                const smoke = document.createElement('div');
                smoke.style.position = 'absolute';
                smoke.style.width = Math.random() * 40 + 30 + 'px';
                smoke.style.height = Math.random() * 40 + 30 + 'px';
                smoke.style.background = 'radial-gradient(circle, rgba(105,105,105,0.8) 0%, rgba(169,169,169,0.4) 50%, rgba(211,211,211,0.1) 100%)';
                smoke.style.borderRadius = '50%';
                smoke.style.pointerEvents = 'none';
                
                const smokeX = x + (Math.random() - 0.5) * 60;
                const smokeY = y + (Math.random() - 0.5) * 60;
                
                smoke.style.left = smokeX + 'px';
                smoke.style.top = smokeY + 'px';
                smoke.style.animation = `smokeRise ${Math.random() * 2 + 2}s ease-out forwards`;
                smoke.style.animationDelay = (Math.random() * 0.5 + 0.3) + 's';
                
                document.body.appendChild(smoke);
                setTimeout(() => smoke.remove(), 3000);
            }
            
            setTimeout(() => explosion.remove(), 1200);
        }

        function fireBullet(startX, startY, targetX, targetY) {
            const bullet = document.createElement('div');
            bullet.className = 'bullet';
            bullet.style.left = startX + 'px';
            bullet.style.top = startY + 'px';
            
            // Mermi yönünü hesapla
            const angle = Math.atan2(targetY - startY, targetX - startX);
            bullet.style.transform = `rotate(${angle + Math.PI/2}rad)`;
            
            document.body.appendChild(bullet);
            
            // Mermi animasyonu - çok hızlı
            const distance = Math.sqrt(Math.pow(targetX - startX, 2) + Math.pow(targetY - startY, 2));
            const duration = Math.min(distance / 5000, 0.1); // Maksimum 0.1 saniye - çok hızlı
            
            let startTime = null;
            
            function animateBullet(timestamp) {
                if (!startTime) startTime = timestamp;
                const progress = Math.min((timestamp - startTime) / (duration * 1000), 1);
                
                const currentX = startX + (targetX - startX) * progress;
                const currentY = startY + (targetY - startY) * progress;
                
                bullet.style.left = currentX + 'px';
                bullet.style.top = currentY + 'px';
                
                // Kuş çarpışma kontrolü
                const hitBird = checkBulletHit(currentX, currentY);
                
                if (hitBird || progress >= 1) {
                    bullet.remove();
                    if (hitBird) {
                        hitBird(targetX, targetY);
                    }
                    return;
                }
                
                requestAnimationFrame(animateBullet);
            }
            
            requestAnimationFrame(animateBullet);
        }

        function checkBulletHit(bulletX, bulletY) {
            for (let birdData of birds) {
                const bird = birdData.element;
                const rect = bird.getBoundingClientRect();
                
                if (bulletX >= rect.left && bulletX <= rect.right &&
                    bulletY >= rect.top && bulletY <= rect.bottom) {
                    return (x, y) => hitBird(bird, x, y);
                }
            }
            return null;
        }

        function createSupplyEffect(x, y) {
            // Yeşil parıltı efekti
            for (let i = 0; i < 6; i++) {
                const sparkle = document.createElement('div');
                sparkle.style.position = 'absolute';
                sparkle.style.width = '8px';
                sparkle.style.height = '8px';
                sparkle.style.background = '#00FF00';
                sparkle.style.borderRadius = '50%';
                sparkle.style.pointerEvents = 'none';
                sparkle.style.animation = 'sparkle 1s ease-out forwards';
                
                const angle = (i / 6) * Math.PI * 2;
                const distance = 30;
                const sparkleX = x + Math.cos(angle) * distance;
                const sparkleY = y + Math.sin(angle) * distance;
                
                sparkle.style.left = sparkleX + 'px';
                sparkle.style.top = sparkleY + 'px';
                
                document.body.appendChild(sparkle);
                
                setTimeout(() => sparkle.remove(), 1000);
            }
        }

        function createHitEffect(x, y, text = '+1') {
            const effect = document.createElement('div');
            effect.className = 'hit-effect';
            effect.textContent = text;
            effect.style.left = x + 'px';
            effect.style.top = y + 'px';
            
            // Farklı efektler için farklı renkler
            if (text.includes('5 Mermi')) {
                effect.style.color = '#00FF00';
                effect.style.fontSize = '24px';
                effect.style.fontWeight = 'bold';
                effect.style.textShadow = '2px 2px 4px #000000';
            } else if (text.includes('2 Mermi')) {
                effect.style.color = '#FFD700';
                effect.style.fontSize = '20px';
            } else if (text === 'BOOM!') {
                effect.style.color = '#FF0000';
                effect.style.fontSize = '32px';
                effect.style.fontWeight = 'bold';
                effect.style.textShadow = '2px 2px 4px #000000';
            }
            
            document.body.appendChild(effect);
            
            setTimeout(() => effect.remove(), 1000);
        }

        function createClouds() {
            for (let i = 0; i < 8; i++) {
                setTimeout(() => {
                    const cloud = document.createElement('div');
                    cloud.className = 'cloud';
                    
                    // Gerçekçi bulut şekli oluştur
                    const cloudSize = Math.random() * 120 + 100;
                    cloud.style.width = cloudSize + 'px';
                    cloud.style.height = cloudSize * 0.6 + 'px';
                    cloud.style.top = Math.random() * 300 + 30 + 'px';
                    cloud.style.left = '-250px';
                    cloud.style.background = `radial-gradient(ellipse at 30% 40%, rgba(255,255,255,0.9) 0%, rgba(255,255,255,0.7) 40%, rgba(240,248,255,0.5) 70%, rgba(220,220,220,0.3) 100%)`;
                    cloud.style.boxShadow = '0 5px 15px rgba(0,0,0,0.1), inset 0 -10px 20px rgba(200,200,200,0.2)';
                    cloud.style.animationDelay = Math.random() * 30 + 's';
                    cloud.style.animationDuration = (Math.random() * 20 + 40) + 's';
                    
                    // Bulut parçacıkları ekle
                    for (let j = 0; j < 3; j++) {
                        const cloudPart = document.createElement('div');
                        cloudPart.style.position = 'absolute';
                        cloudPart.style.width = Math.random() * 60 + 40 + 'px';
                        cloudPart.style.height = Math.random() * 40 + 30 + 'px';
                        cloudPart.style.background = 'rgba(255,255,255,0.6)';
                        cloudPart.style.borderRadius = '50%';
                        cloudPart.style.top = Math.random() * 20 - 10 + 'px';
                        cloudPart.style.left = Math.random() * (cloudSize - 60) + 'px';
                        cloudPart.style.boxShadow = 'inset 0 -5px 10px rgba(200,200,200,0.3)';
                        cloud.appendChild(cloudPart);
                    }
                    
                    document.getElementById('clouds').appendChild(cloud);
                }, i * 6000);
            }
        }

        function endGame() {
            gameActive = false;
            document.getElementById('finalScore').textContent = score;
            document.getElementById('finalBirds').textContent = score;
            document.getElementById('gameOver').style.display = 'block';
        }

        function restartGame() {
            bullets = 20;
            score = 0;
            gameActive = true;
            birdId = 0;
            
            document.getElementById('bullets').textContent = bullets;
            document.getElementById('score').textContent = score;
            document.getElementById('gameOver').style.display = 'none';
            
            // Mevcut kuşları temizle
            birds.forEach(bird => bird.element.remove());
            birds = [];
            
            // Oyunu yeniden başlat
            startGame();
        }

        function startGame() {
            // Kuş oluşturma döngüsü
            const birdInterval = setInterval(() => {
                if (!gameActive) {
                    clearInterval(birdInterval);
                    return;
                }
                createBird();
            }, 2000);
            
            // İlk kuşu hemen oluştur
            createBird();
        }

        // Oyunu başlat
        createClouds();
        startGame();
    </script>
<script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'98613ca234bdaba6',t:'MTc1OTA0MTQ5NS4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
