# MapaTenochtitlan
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mapa Temático: Tenochtitlán y sus Enemigos</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Fondamento&family=Almendra:wght@400;700&display=swap');

        :root {
            --paper-bg: #e2cfb6;
            --ocean-blue: #8eb9c2;
            --mountain-green: #525c31;
            --jungle-green: #1b4332;
            --mexica-red: #8b0000;
            --enemy-purple: #4a306d;
            --ink-black: #2b2118;
        }

        body {
            background-color: #0f0f0f;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            margin: 0;
            font-family: 'Almendra', serif;
            color: var(--ink-black);
        }

        .map-canvas {
            width: 100%;
            max-width: 950px;
            aspect-ratio: 16 / 9;
            background: var(--paper-bg);
            border: 20px solid #2b2118;
            box-shadow: 0 0 60px rgba(0,0,0,0.8), inset 0 0 100px rgba(0,0,0,0.2);
            position: relative;
            overflow: hidden;
            /* Textura de pergamino antiguo */
            background-image: url('https://www.transparenttextures.com/patterns/old-map.png');
        }

        /* Efecto de borde quemado/antiguo */
        .map-canvas::after {
            content: "";
            position: absolute;
            top: 0; left: 0; right: 0; bottom: 0;
            box-shadow: inset 0 0 80px rgba(84, 56, 30, 0.4);
            pointer-events: none;
            z-index: 150;
        }

        /* Golfo de México (Estilo Carta Náutica) */
        .gulf-water {
            position: absolute;
            right: 0;
            top: 0;
            width: 38%;
            height: 100%;
            background: var(--ocean-blue);
            clip-path: polygon(100% 0, 100% 100%, 18% 100%, 38% 75%, 28% 50%, 42% 25%, 18% 0);
            z-index: 1;
            border-left: 2px solid rgba(0,0,0,0.1);
        }

        /* Líneas de rumbo (Rumbos de navegación) */
        .rhumb-lines {
            position: absolute;
            top: 0; left: 0; width: 100%; height: 100%;
            background-image: radial-gradient(circle, transparent 1px, transparent 1px);
            background-size: 100% 100%;
            opacity: 0.15;
            z-index: 0;
            pointer-events: none;
        }

        /* Zona de Selva Tropical (Tierra Firme) */
        .jungle-land {
            position: absolute;
            right: 30%; 
            top: 0;
            width: 20%;
            height: 100%;
            z-index: 2;
            pointer-events: none;
        }

        .tree-icon {
            position: absolute;
            fill: var(--jungle-green);
            opacity: 0.85;
            filter: drop-shadow(1px 1px 0px rgba(255,255,255,0.2));
        }

        /* Sierra Madre (Estilo acuarela antigua) */
        .mountains {
            position: absolute;
            left: 32%;
            top: 0;
            width: 38%;
            height: 100%;
            background: radial-gradient(ellipse at center, var(--mountain-green) 0%, transparent 70%);
            opacity: 0.25;
            z-index: 2;
        }

        /* Valle de México y Templo Mayor */
        .valley-lake {
            position: absolute;
            left: 8%;
            top: 32%;
            width: 180px;
            height: 200px;
            background: #6b9ca8;
            border-radius: 45% 55% 65% 35% / 45% 55% 65% 55%;
            z-index: 3;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: inset 2px 2px 15px rgba(0,0,0,0.3), 0 0 10px rgba(107, 156, 168, 0.4);
            border: 1px solid rgba(0,0,0,0.1);
        }

        .pyramid {
            width: 125px; 
            height: 125px;
            fill: #222;
            filter: drop-shadow(8px 8px 10px rgba(0,0,0,0.6));
        }

        /* Pueblos Enemigos */
        .enemy-settlement {
            position: absolute;
            z-index: 10;
            text-align: center;
            filter: drop-shadow(1px 1px 2px rgba(0,0,0,0.5));
        }

        .enemy-icon {
            width: 20px;
            height: 20px;
            background: var(--enemy-purple);
            border: 2px solid #dfd3c3;
            border-radius: 50%;
            margin: 0 auto 4px;
            box-shadow: 0 0 0 2px var(--enemy-purple);
        }

        .label {
            position: absolute;
            font-weight: bold;
            font-size: 0.85rem;
            color: var(--ink-black);
            text-transform: uppercase;
            z-index: 15;
            pointer-events: none;
            font-family: 'Fondamento', cursive;
        }

        .label-city { left: 8%; top: 25%; color: var(--mexica-red); font-size: 1.2rem; text-shadow: 1px 1px 2px rgba(255,255,255,0.8); }
        .label-gulf { right: 4%; top: 45%; font-size: 1.2rem; color: #1d3557; transform: rotate(90deg); letter-spacing: 3px; }
        
        /* Brújula Artística */
        .compass-container {
            position: absolute;
            bottom: 25px;
            left: 25px;
            width: 140px;
            height: 140px;
            z-index: 50;
            filter: drop-shadow(4px 4px 6px rgba(0,0,0,0.4));
        }

        /* Leyenda Estilizada */
        .legend {
            position: absolute;
            bottom: 25px;
            right: 25px;
            background: rgba(226, 207, 182, 0.9);
            padding: 15px;
            border: 3px double #5d4037;
            border-radius: 2px;
            z-index: 100;
            font-size: 0.8rem;
            box-shadow: 5px 5px 15px rgba(0,0,0,0.3);
            max-width: 200px;
        }

        .legend-title {
            font-family: 'Fondamento', cursive;
            font-size: 1rem;
            text-align: center;
            border-bottom: 1px solid #5d4037;
            margin-bottom: 10px;
            padding-bottom: 5px;
            color: #5d4037;
        }

        .legend-item {
            display: flex;
            align-items: center;
            margin-bottom: 8px;
        }

        .legend-circle {
            width: 14px;
            height: 14px;
            background: var(--enemy-purple);
            border: 1px solid #fff;
            border-radius: 50%;
            margin-right: 10px;
        }
    </style>
</head>
<body>

    <div class="map-canvas">
        <!-- Líneas de navegación decorativas -->
        <div class="rhumb-lines">
            <svg width="100%" height="100%">
                <line x1="0" y1="0" x2="100%" y2="100%" stroke="black" stroke-width="0.2" />
                <line x1="100%" y1="0" x2="0" y2="100%" stroke="black" stroke-width="0.2" />
                <line x1="50%" y1="0" x2="50%" y2="100%" stroke="black" stroke-width="0.2" />
                <line x1="0" y1="50%" x2="100%" y2="50%" stroke="black" stroke-width="0.2" />
            </svg>
        </div>

        <!-- Golfo -->
        <div class="gulf-water"></div>
        <div class="label label-gulf">Mare Nostrum / Golfo</div>

        <!-- Selva Tropical (Iconos más estilizados) -->
        <div class="jungle-land">
            <svg class="tree-icon" style="top:8%; left:15%; width:22px;" viewBox="0 0 24 24"><path d="M12,2L4,18H9V22H15V18H20L12,2Z"/></svg>
            <svg class="tree-icon" style="top:15%; left:45%; width:18px;" viewBox="0 0 24 24"><path d="M12,2L4,18H9V22H15V18H20L12,2Z"/></svg>
            <svg class="tree-icon" style="top:22%; left:20%; width:25px;" viewBox="0 0 24 24"><path d="M12,2L4,18H9V22H15V18H20L12,2Z"/></svg>
            <svg class="tree-icon" style="top:30%; left:50%; width:20px;" viewBox="0 0 24 24"><path d="M12,2L4,18H9V22H15V18H20L12,2Z"/></svg>
            <svg class="tree-icon" style="top:38%; left:10%; width:22px;" viewBox="0 0 24 24"><path d="M12,2L4,18H9V22H15V18H20L12,2Z"/></svg>
            <svg class="tree-icon" style="top:45%; left:35%; width:24px;" viewBox="0 0 24 24"><path d="M12,2L4,18H9V22H15V18H20L12,2Z"/></svg>
            <svg class="tree-icon" style="top:52%; left:55%; width:19px;" viewBox="0 0 24 24"><path d="M12,2L4,18H9V22H15V18H20L12,2Z"/></svg>
            <svg class="tree-icon" style="top:60%; left:15%; width:26px;" viewBox="0 0 24 24"><path d="M12,2L4,18H9V22H15V18H20L12,2Z"/></svg>
            <svg class="tree-icon" style="top:68%; left:40%; width:21px;" viewBox="0 0 24 24"><path d="M12,2L4,18H9V22H15V18H20L12,2Z"/></svg>
            <svg class="tree-icon" style="top:75%; left:5%; width:23px;" viewBox="0 0 24 24"><path d="M12,2L4,18H9V22H15V18H20L12,2Z"/></svg>
            <svg class="tree-icon" style="top:85%; left:45%; width:25px;" viewBox="0 0 24 24"><path d="M12,2L4,18H9V22H15V18H20L12,2Z"/></svg>
            <svg class="tree-icon" style="top:90%; left:15%; width:20px;" viewBox="0 0 24 24"><path d="M12,2L4,18H9V22H15V18H20L12,2Z"/></svg>
        </div>

        <div class="mountains"></div>

        <!-- Tenochtitlán y Pirámide Monumental -->
        <div class="valley-lake">
            <svg class="pyramid" viewBox="0 0 100 100">
                <defs>
                    <linearGradient id="grad" x1="0%" y1="0%" x2="100%" y2="100%">
                        <stop offset="0%" style="stop-color:#444;stop-opacity:1" />
                        <stop offset="100%" style="stop-color:#111;stop-opacity:1" />
                    </linearGradient>
                </defs>
                <path d="M5,95 L50,5 L95,95 Z" fill="url(#grad)"/>
                <path d="M20,95 L20,65 L80,65 L80,95" fill="#333" stroke="#000" stroke-width="1"/>
                <path d="M35,65 L35,40 L65,40 L65,65" fill="#555" stroke="#000" stroke-width="1"/>
                <!-- Templo Superior -->
                <rect x="44" y="20" width="12" height="20" fill="#000"/>
                <rect x="42" y="15" width="16" height="5" fill="#8b0000"/>
            </svg>
        </div>
        <div class="label label-city">Gran Tenochtitlán</div>

        <!-- Pueblos Enemigos -->
        <div class="enemy-settlement" style="left: 38%; top: 52%;">
            <div class="enemy-icon"></div>
            <span class="label" style="position:static; font-size: 0.8rem;">Tlaxcala</span>
        </div>

        <div class="enemy-settlement" style="right: 32%; top: 32%;">
            <div class="enemy-icon"></div>
            <span class="label" style="position:static; font-size: 0.8rem;">Cempoala</span>
        </div>

        <!-- Brújula / Rosa de los Vientos Temática -->
        <div class="compass-container">
            <svg viewBox="0 0 100 100">
                <circle cx="50" cy="50" r="48" fill="none" stroke="#5d4037" stroke-width="2"/>
                <circle cx="50" cy="50" r="44" fill="none" stroke="#5d4037" stroke-width="0.5" stroke-dasharray="1,2"/>
                
                <!-- Estrella de fondo -->
                <path d="M50 10 L55 45 L90 50 L55 55 L50 90 L45 55 L10 50 L45 45 Z" fill="#5d4037" opacity="0.3"/>
                
                <!-- Puntos principales -->
                <path d="M50 0 L58 42 L100 50 L58 58 L50 100 L42 58 L0 50 L42 42 Z" fill="#2b2118"/>
                
                <!-- Letra Norte Estilizada -->
                <text x="42" y="18" font-size="20" font-family="'Fondamento', cursive" font-weight="bold" fill="#f2e8cf">N</text>
                
                <circle cx="50" cy="50" r="5" fill="#8b0000" stroke="#f2e8cf" stroke-width="1"/>
            </svg>
        </div>

        <!-- Leyenda Temática -->
        <div class="legend">
            <div class="legend-title">Simbología Real</div>
            <div class="legend-item">
                <div class="legend-circle"></div>
                <span>Naciones Enemigas</span>
            </div>
            <div class="legend-item">
                <svg width="16" height="16" viewBox="0 0 24 24" class="mr-2" style="fill:var(--jungle-green)"><path d="M12,2L4,18H9V22H15V18H20L12,2Z"/></svg>
                <span>Selvas de las Tierras Bajas</span>
            </div>
            <div class="legend-item">
                <div style="width:16px; height:16px; background:#6b9ca8; border-radius:3px; margin-right:10px; border:1px solid #2b2118;"></div>
                <span>Cuenca de Anáhuac</span>
            </div>
            <div class="legend-item" style="margin-top: 5px; opacity: 0.7; font-style: italic;">
                <span>Anno Domini 1521</span>
            </div>
        </div>
    </div>

</body>
</html>
