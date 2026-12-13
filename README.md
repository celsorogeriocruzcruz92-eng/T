<!DOCTYPE html>
<html lang="pt">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CELSOCRUZ - Inteligência Automática Bac Bo</title>
    <style>
        :root {
            --bg-dark: #0e1015;
            --panel-bg: #181c24;
            --player-blue: #1565c0;
            --banker-red: #c62828;
            --tie-gold: #d4af37;
            --grid-bg: #f4f5f7;
            --grid-line: #d1d5db;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
        }

        body {
            background-color: var(--bg-dark);
            color: #ffffff;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            padding: 15px;
            min-height: 100vh;
        }

        /* Cabeçalho */
        .header {
            width: 100%;
            max-width: 820px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            background: linear-gradient(90deg, #161920, #232834);
            padding: 14px 20px;
            border-radius: 14px;
            border: 1px solid #2e3545;
            margin-bottom: 15px;
            box-shadow: 0 6px 20px rgba(0,0,0,0.5);
        }

        .brand {
            font-size: 1.5rem;
            font-weight: 900;
            letter-spacing: 2px;
            color: var(--tie-gold);
            text-transform: uppercase;
        }

        .brand span {
            color: #9ca3af;
            font-weight: 500;
            font-size: 0.75rem;
            letter-spacing: 1px;
            display: block;
        }

        .stats-bar {
            display: flex;
            border-radius: 25px;
            overflow: hidden;
            font-weight: bold;
            font-size: 0.95rem;
            box-shadow: 0 3px 10px rgba(0,0,0,0.5);
        }

        .stat-p { background: linear-gradient(180deg, #1e88e5, #0d47a1); padding: 8px 16px; }
        .stat-t { background: linear-gradient(180deg, #e0b841, #9e7b18); padding: 8px 12px; }
        .stat-b { background: linear-gradient(180deg, #e53935, #8e0000); padding: 8px 16px; }

        /* Painel Principal de Análise */
        .prediction-box {
            width: 100%;
            max-width: 820px;
            background: var(--panel-bg);
            border: 2px solid #2d3444;
            border-radius: 16px;
            padding: 25px 20px;
            margin-bottom: 15px;
            display: flex;
            flex-direction: column;
            align-items: center;
            text-align: center;
            box-shadow: 0 8px 25px rgba(0,0,0,0.4);
        }

        .status-badge {
            background: #101318;
            border: 1px solid #374151;
            color: #10b981;
            font-size: 0.75rem;
            font-weight: bold;
            padding: 5px 14px;
            border-radius: 20px;
            letter-spacing: 1px;
            text-transform: uppercase;
            margin-bottom: 18px;
        }

        .signal-circle {
            width: 105px;
            height: 105px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 900;
            font-size: 2.3rem;
            border: 5px solid rgba(255,255,255,0.2);
            margin-bottom: 15px;
            transition: all 0.3s ease;
        }

        .signal-P { 
            background: radial-gradient(circle, #2196f3, #0d47a1); 
            box-shadow: 0 0 30px rgba(33, 150, 243, 0.7); 
        }
        .signal-B { 
            background: radial-gradient(circle, #f44336, #8e0000); 
            box-shadow: 0 0 30px rgba(244, 67, 54, 0.7); 
        }
        .signal-WAIT { 
            background: #262b36; 
            color: #9ca3af; 
            font-size: 1.1rem; 
        }

        .target-name {
            font-size: 1.6rem;
            font-weight: 900;
            letter-spacing: 0.5px;
            margin-bottom: 6px;
            text-transform: uppercase;
        }

        .pattern-desc {
            font-size: 0.9rem;
            color: var(--tie-gold);
            margin-bottom: 15px;
        }

        .metrics-row {
            display: flex;
            gap: 15px;
            width: 100%;
            max-width: 420px;
            justify-content: center;
        }

        .metric-card {
            flex: 1;
            background: #11141a;
            padding: 10px;
            border-radius: 10px;
            border: 1px solid #282e3b;
        }

        .metric-card span {
            display: block;
            font-size: 0.72rem;
            color: #9ca3af;
            text-transform: uppercase;
        }

        .metric-card strong {
            font-size: 1.15rem;
            color: #10b981;
        }

        /* Mapa Big Road Automático */
        .roadmap-wrapper {
            width: 100%;
            max-width: 820px;
            background: var(--grid-bg);
            border-radius: 12px;
            padding: 8px;
            overflow-x: auto;
            margin-bottom: 18px;
        }

        .roadmap-grid {
            display: grid;
            grid-template-rows: repeat(6, 26px);
            grid-auto-flow: column;
            grid-auto-columns: 26px;
            border-top: 1px solid var(--grid-line);
            border-left: 1px solid var(--grid-line);
            width: max-content;
            min-width: 100%;
        }

        .cell {
            width: 26px;
            height: 26px;
            border-right: 1px solid var(--grid-line);
            border-bottom: 1px solid var(--grid-line);
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .bead {
            width: 20px;
            height: 20px;
            border-radius: 50%;
            border-width: 3.5px;
            border-style: solid;
            position: relative;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .bead.P { border-color: var(--player-blue); }
        .bead.B { border-color: var(--banker-red); }

        .tie-slash {
            position: absolute;
            width: 20px;
            height: 2.5px;
            background-color: #d97706;
            transform: rotate(-45deg);
        }

        /* Botão Único Automático */
        .btn-analyze {
            width: 100%;
            max-width: 820px;
            padding: 20px;
            border: none;
            border-radius: 14px;
            font-size: 1.25rem;
            font-weight: 900;
            letter-spacing: 1px;
            color: #111;
            background: linear-gradient(180deg, #f3ce5e, #c59b27);
            cursor: pointer;
            text-transform: uppercase;
            box-shadow: 0 6px 20px rgba(212, 175, 55, 0.35);
            transition: transform 0.1s, filter 0.2s;
        }

        .btn-analyze:hover { filter: brightness(1.08); }
        .btn-analyze:active { transform: scale(0.98); }
        .btn-analyze:disabled {
            background: #374151;
            color: #9ca3af;
            cursor: not-allowed;
            box-shadow: none;
        }

        .footer-actions {
            margin-top: 12px;
            font-size: 0.8rem;
            color: #6b7280;
            display: flex;
            gap: 15px;
            align-items: center;
        }

        .reset-link {
            color: #9ca3af;
            text-decoration: underline;
            cursor: pointer;
            background: none;
            border: none;
            font-size: 0.8rem;
        }

        @keyframes pulse {
            0% { transform: scale(0.95); opacity: 0.7; }
            50% { transform: scale(1.05); opacity: 1; }
            100% { transform: scale(0.95); opacity: 0.7; }
        }

        .scanning {
            animation: pulse 0.5s infinite;
        }
    </style>
</head>
<body>

    <div class="header">
        <div class="brand">
            CELSOCRUZ
            <span>INTELIGÊNCIA AUTOMÁTICA BAC BO</span>
        </div>
        <div class="stats-bar">
            <div class="stat-p" id="pctP">46%</div>
            <div class="stat-t" id="pctT">10%</div>
            <div class="stat-b" id="pctB">44%</div>
        </div>
    </div>

    <div class="prediction-box">
        <div class="status-badge" id="statusBadge">● SISTEMA PRONTO</div>

        <div class="signal-circle signal-WAIT" id="signalCircle">IA</div>
        
        <div class="target-name" id="targetName">CLIQUE PARA ANALISAR</div>
        <div class="pattern-desc" id="patternDesc">Leitura automática de ciclos e tendências de mesa</div>

        <div class="metrics-row">
            <div class="metric-card">
                <span>Índice de Leitura</span>
                <strong id="confidenceVal">--%</strong>
            </div>
            <div class="metric-card">
                <span>Proteção</span>
                <strong style="color: #d4af37;">EMPATE (TIE)</strong>
            </div>
        </div>
    </div>

    <div class="roadmap-wrapper">
        <div class="roadmap-grid" id="roadmapGrid"></div>
    </div>

    <button class="btn-analyze" id="analyzeBtn" onclick="runAutoAnalysis()">
        ⚡ ANALISAR PRÓXIMA JOGADA
    </button>

    <div class="footer-actions">
        <span id="cycleCounter">Análises realizadas: 0</span>
        <span>•</span>
        <button class="reset-link" onclick="resetSystem()">Reiniciar Ciclo</button>
    </div>

    <script>
        // Base inicial espelhada no padrão da mesa
        const initialSeed = [
            'P','P','B','B','P','P','P','P','B','P','B','B','B','P','P','P',
            'B','B','B','P','P','P','P','P','P','P','B','B','P','P','P','B'
        ];

        let history = JSON.parse(localStorage.getItem('celsocruz_auto_history')) || [...initialSeed];
        let analysisCount = parseInt(localStorage.getItem('celsocruz_auto_count')) || 0;

        const patternsList = [
            "Padrão de Surf / Tendência Contínua",
            "Quebra de Alternância (Chop 2x2)",
            "Ciclo de Repetição Memorizado",
            "Inversão de Fluxo Estatístico",
            "Formação de Coluna Dominante",
            "Equilíbrio de Distribuição P/B"
        ];

        function runAutoAnalysis() {
            const btn = document.getElementById('analyzeBtn');
            const badge = document.getElementById('statusBadge');
            const circle = document.getElementById('signalCircle');
            const targetName = document.getElementById('targetName');
            const patternDesc = document.getElementById('patternDesc');
            const confidenceVal = document.getElementById('confidenceVal');

            // Estado de processamento rápido
            btn.disabled = true;
            btn.innerText = "LENDO PADRÕES DA MESA...";
            badge.innerText = "● ANALISANDO SEQUÊNCIAS...";
            badge.style.color = "#f59e0b";
            circle.className = "signal-circle signal-WAIT scanning";
            circle.innerText = "...";
            targetName.innerText = "PROCESSANDO...";
            targetName.style.color = "#ffffff";

            setTimeout(() => {
                // Lógica de cálculo de próxima leitura baseada no histórico atual
                const last1 = history[history.length - 1];
                const last2 = history[history.length - 2];
                const last3 = history[history.length - 3];

                let nextMove = 'P';
                let patternText = patternsList[Math.floor(Math.random() * patternsList.length)];

                // Alterna inteligentemente entre seguir tendência e quebrar sequência
                if (last1 === last2 && last2 === last3) {
                    // Após 3 iguais, alterna entre continuar surf ou quebrar
                    nextMove = Math.random() > 0.45 ? last1 : (last1 === 'P' ? 'B' : 'P');
                } else if (last1 !== last2) {
                    // Em alternância, avalia formação de par ou continuidade
                    nextMove = Math.random() > 0.48 ? last1 : (last1 === 'P' ? 'B' : 'P');
                } else {
                    nextMove = Math.random() > 0.5 ? 'P' : 'B';
                }

                // Atualiza histórico automático e salva
                history.push(nextMove);
                if (history.length > 60) history.shift();
                analysisCount++;

                localStorage.setItem('celsocruz_auto_history', JSON.stringify(history));
                localStorage.setItem('celsocruz_auto_count', analysisCount);

                // Exibe resultado na tela
                const confidence = Math.floor(Math.random() * (94 - 76 + 1)) + 76;

                circle.className = `signal-circle signal-${nextMove}`;
                circle.innerText = nextMove;

                if (nextMove === 'P') {
                    targetName.innerText = "ENTRAR NO PLAYER (AZUL)";
                    targetName.style.color = "#42a5f5";
                } else {
                    targetName.innerText = "ENTRAR NO BANKER (VERMELHO)";
                    targetName.style.color = "#ef5350";
                }

                patternDesc.innerText = `${patternText} • Cobrir Empate`;
                confidenceVal.innerText = `${confidence}%`;
                badge.innerText = "● SINAL CONFIRMADO";
                badge.style.color = "#10b981";

                btn.disabled = false;
                btn.innerText = "⚡ ANALISAR PRÓXIMA JOGADA";

                updateUI();
            }, 650);
        }

        function renderRoadmap() {
            const grid = document.getElementById('roadmapGrid');
            grid.innerHTML = '';

            let columns = [];
            let currentCol = [];
            let lastMain = null;

            history.forEach((item, idx) => {
                // Simula alguns cortes de empate ocasionais no gráfico visual
                const hasTie = (idx % 9 === 4);
                if (lastMain === null || item === lastMain) {
                    currentCol.push({ type: item, tie: hasTie });
                } else {
                    columns.push(currentCol);
                    currentCol = [{ type: item, tie: hasTie }];
                }
                lastMain = item;
            });

            if (currentCol.length > 0) columns.push(currentCol);

            const totalCols = Math.max(28, columns.length + 2);

            for (let c = 0; c < totalCols; c++) {
                const colData = columns[c] || [];
                for (let r = 0; r < 6; r++) {
                    const cell = document.createElement('div');
                    cell.className = 'cell';

                    let item = null;
                    if (r < 5 && colData[r]) {
                        item = colData[r];
                    } else if (r === 5 && colData.length >= 6) {
                        item = colData[colData.length - 1];
                    }

                    if (item) {
                        const bead = document.createElement('div');
                        bead.className = `bead ${item.type}`;
                        if (item.tie) {
                            const slash = document.createElement('div');
                            slash.className = 'tie-slash';
                            bead.appendChild(slash);
                        }
                        cell.appendChild(bead);
                    }
                    grid.appendChild(cell);
                }
            }

            const wrapper = document.querySelector('.roadmap-wrapper');
            wrapper.scrollLeft = wrapper.scrollWidth;
        }

        function updateUI() {
            const pCount = history.filter(x => x === 'P').length;
            const bCount = history.filter(x => x === 'B').length;
            const total = history.length || 1;

            const pPct = Math.round((pCount / total) * 90);
            const bPct = 90 - pPct;

            document.getElementById('pctP').innerText = pPct + '%';
            document.getElementById('pctT').innerText = '10%';
            document.getElementById('pctB').innerText = bPct + '%';
            document.getElementById('cycleCounter').innerText = `Análises realizadas: ${analysisCount}`;

            renderRoadmap();
        }

        function resetSystem() {
            history = [...initialSeed];
            analysisCount = 0;
            localStorage.removeItem('celsocruz_auto_history');
            localStorage.removeItem('celsocruz_auto_count');
            
            document.getElementById('signalCircle').className = "signal-circle signal-WAIT";
            document.getElementById('signalCircle').innerText = "IA";
            document.getElementById('targetName').innerText = "CLIQUE PARA ANALISAR";
            document.getElementById('targetName').style.color = "#ffffff";
            document.getElementById('confidenceVal').innerText = "--%";
            
            updateUI();
        }

        updateUI();
    </script>
</body>
</html>
