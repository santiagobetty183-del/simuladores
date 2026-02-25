<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Simulador de Examen USICAMM - Marco Curricular Común EMS</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
            background: linear-gradient(135deg, #EFF6FF 0%, #FFFFFF 50%, #EEF2FF 100%);
            min-height: 100vh;
            color: #1F2937;
            line-height: 1.6;
        }

        .container {
            max-width: 1100px;
            margin: 0 auto;
            padding: 20px;
        }

        .header {
            text-align: center;
            margin-bottom: 40px;
            padding-top: 30px;
        }

        .icon-circle {
            width: 80px;
            height: 80px;
            background: linear-gradient(135deg, #2563EB 0%, #4F46E5 100%);
            border-radius: 20px;
            margin: 0 auto 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 10px 25px rgba(37, 99, 235, 0.3);
        }

        .icon-circle svg {
            width: 40px;
            height: 40px;
            stroke: white;
        }

        h1 {
            font-size: 2.5rem;
            color: #111827;
            margin-bottom: 10px;
            font-weight: 700;
        }

        .subtitle {
            font-size: 1.25rem;
            color: #6B7280;
        }

        .card {
            background: white;
            border-radius: 20px;
            box-shadow: 0 10px 40px rgba(0, 0, 0, 0.08);
            padding: 40px;
            margin-bottom: 30px;
        }

        .card-small {
            padding: 20px;
        }

        .info-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
            margin-bottom: 30px;
        }

        .info-item {
            display: flex;
            align-items: flex-start;
            gap: 12px;
        }

        .info-icon {
            width: 45px;
            height: 45px;
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 24px;
            flex-shrink: 0;
        }

        .info-icon.blue { background: #DBEAFE; }
        .info-icon.purple { background: #E9D5FF; }
        .info-icon.green { background: #D1FAE5; }
        .info-icon.yellow { background: #FEF3C7; }

        .info-content h3 {
            font-size: 1rem;
            font-weight: 600;
            color: #111827;
            margin-bottom: 2px;
        }

        .info-content p {
            font-size: 0.95rem;
            color: #6B7280;
        }

        .themes-box {
            background: linear-gradient(135deg, #EFF6FF 0%, #E0E7FF 100%);
            border-radius: 15px;
            padding: 25px;
            margin-bottom: 30px;
        }

        .themes-box h3 {
            font-weight: 700;
            color: #111827;
            margin-bottom: 15px;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .themes-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(180px, 1fr));
            gap: 12px;
        }

        .theme-item {
            display: flex;
            align-items: center;
            gap: 8px;
            font-size: 0.9rem;
            color: #374151;
        }

        .theme-dot {
            width: 8px;
            height: 8px;
            background: #2563EB;
            border-radius: 50%;
            flex-shrink: 0;
        }

        .btn {
            width: 100%;
            padding: 18px 30px;
            font-size: 1.125rem;
            font-weight: 600;
            border: none;
            border-radius: 12px;
            cursor: pointer;
            transition: all 0.3s ease;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
        }

        .btn-primary {
            background: linear-gradient(135deg, #2563EB 0%, #4F46E5 100%);
            color: white;
            box-shadow: 0 6px 20px rgba(37, 99, 235, 0.3);
        }

        .btn-primary:hover {
            transform: translateY(-2px);
            box-shadow: 0 10px 30px rgba(37, 99, 235, 0.4);
        }

        .btn-secondary {
            background: #6B7280;
            color: white;
        }

        .btn-secondary:hover {
            background: #4B5563;
        }

        .btn-success {
            background: #10B981;
            color: white;
        }

        .btn-success:hover {
            background: #059669;
        }

        .btn-group {
            display: flex;
            gap: 15px;
            flex-wrap: wrap;
        }

        .btn-group .btn {
            flex: 1;
            min-width: 200px;
        }

        .tips-box {
            background: #FFFBEB;
            border: 2px solid #FCD34D;
            border-radius: 15px;
            padding: 25px;
        }

        .tips-box h3 {
            font-weight: 700;
            color: #92400E;
            margin-bottom: 15px;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .tips-box ul {
            list-style: none;
            color: #92400E;
        }

        .tips-box li {
            margin-bottom: 10px;
            display: flex;
            align-items: flex-start;
            gap: 8px;
        }

        .progress-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 12px;
        }

        .timer {
            display: flex;
            align-items: center;
            gap: 8px;
            font-weight: 600;
            color: #374151;
        }

        .question-counter {
            font-size: 0.9rem;
            font-weight: 500;
            color: #6B7280;
        }

        .progress-bar {
            width: 100%;
            height: 8px;
            background: #E5E7EB;
            border-radius: 10px;
            overflow: hidden;
        }

        .progress-fill {
            height: 100%;
            background: linear-gradient(90deg, #2563EB 0%, #4F46E5 100%);
            transition: width 0.5s ease;
        }

        .category-badge {
            display: inline-block;
            background: #DBEAFE;
            color: #1E40AF;
            padding: 6px 16px;
            border-radius: 20px;
            font-size: 0.875rem;
            font-weight: 600;
            margin-bottom: 20px;
        }

        .case-box {
            background: linear-gradient(135deg, #FFFBEB 0%, #FEF3C7 100%);
            border-left: 4px solid #F59E0B;
            border-radius: 12px;
            padding: 25px;
            margin-bottom: 25px;
        }

        .case-box strong {
            color: #92400E;
            font-size: 1.05rem;
        }

        .question-text {
            font-size: 1.25rem;
            font-weight: 700;
            color: #111827;
            margin-bottom: 25px;
        }

        .option {
            width: 100%;
            padding: 18px 20px;
            border: 2px solid #E5E7EB;
            border-radius: 12px;
            background: white;
            margin-bottom: 12px;
            cursor: pointer;
            transition: all 0.2s ease;
            display: flex;
            align-items: flex-start;
            text-align: left;
            font-size: 1rem;
        }

        .option:hover:not(:disabled) {
            border-color: #93C5FD;
            box-shadow: 0 4px 12px rgba(37, 99, 235, 0.1);
        }

        .option.selected {
            border-color: #2563EB;
            background: #EFF6FF;
        }

        .option.correct {
            border-color: #10B981;
            background: #ECFDF5;
        }

        .option.incorrect {
            border-color: #EF4444;
            background: #FEF2F2;
        }

        .option.disabled {
            background: #F9FAFB;
            cursor: default;
        }

        .option-radio {
            width: 24px;
            height: 24px;
            border: 2px solid #D1D5DB;
            border-radius: 50%;
            margin-right: 15px;
            flex-shrink: 0;
            display: flex;
            align-items: center;
            justify-content: center;
            margin-top: 2px;
        }

        .option.selected .option-radio {
            background: #2563EB;
            border-color: #2563EB;
        }

        .option.correct .option-radio {
            background: #10B981;
            border-color: #10B981;
        }

        .option.incorrect .option-radio {
            background: #EF4444;
            border-color: #EF4444;
        }

        .option-radio-inner {
            width: 12px;
            height: 12px;
            background: white;
            border-radius: 50%;
        }

        .justification-box {
            background: linear-gradient(135deg, #EFF6FF 0%, #E0E7FF 100%);
            border: 2px solid #93C5FD;
            border-radius: 15px;
            padding: 25px;
            margin-bottom: 25px;
        }

        .justification-box h3 {
            font-weight: 700;
            color: #1E3A8A;
            margin-bottom: 15px;
            display: flex;
            align-items: center;
            gap: 8px;
            font-size: 1.125rem;
        }

        .justification-content {
            color: #1F2937;
            line-height: 1.8;
        }

        .justification-content strong {
            color: #1E3A8A;
            font-size: 1.05rem;
        }

        .article-reference {
            background: white;
            border-left: 4px solid #2563EB;
            border-radius: 8px;
            padding: 15px;
            margin-top: 15px;
        }

        .article-reference p {
            font-size: 0.9rem;
            color: #374151;
        }

        .navigation-map {
            background: white;
            border-radius: 15px;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.05);
            padding: 25px;
        }

        .navigation-map h3 {
            font-weight: 700;
            color: #111827;
            margin-bottom: 20px;
        }

        .question-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(50px, 1fr));
            gap: 10px;
            margin-bottom: 20px;
        }

        .question-nav-btn {
            aspect-ratio: 1;
            border: none;
            border-radius: 8px;
            font-weight: 600;
            font-size: 0.9rem;
            cursor: pointer;
            transition: all 0.2s ease;
        }

        .question-nav-btn.current {
            background: #2563EB;
            color: white;
            box-shadow: 0 0 0 4px rgba(37, 99, 235, 0.2);
        }

        .question-nav-btn.answered {
            background: #D1FAE5;
            color: #065F46;
        }

        .question-nav-btn.answered:hover {
            background: #A7F3D0;
        }

        .question-nav-btn.unanswered {
            background: #F3F4F6;
            color: #6B7280;
        }

        .question-nav-btn.unanswered:hover {
            background: #E5E7EB;
        }

        .nav-legend {
            display: flex;
            justify-content: center;
            gap: 25px;
            flex-wrap: wrap;
            font-size: 0.875rem;
            color: #6B7280;
        }

        .legend-item {
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .legend-box {
            width: 16px;
            height: 16px;
            border-radius: 4px;
        }

        .results-header {
            text-align: center;
            margin-bottom: 40px;
        }

        .award-circle {
            width: 100px;
            height: 100px;
            border-radius: 50%;
            margin: 0 auto 25px;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.15);
        }

        .award-circle.success {
            background: linear-gradient(135deg, #10B981 0%, #059669 100%);
        }

        .award-circle.fail {
            background: linear-gradient(135deg, #EF4444 0%, #DC2626 100%);
        }

        .score-display {
            font-size: 4rem;
            font-weight: 700;
            margin-bottom: 10px;
        }

        .score-display.success { color: #10B981; }
        .score-display.fail { color: #EF4444; }

        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 15px;
            margin-bottom: 30px;
        }

        .stat-card {
            border-radius: 12px;
            padding: 20px;
            text-align: center;
        }

        .stat-card.correct { background: #ECFDF5; }
        .stat-card.incorrect { background: #FEF2F2; }
        .stat-card.unanswered { background: #F9FAFB; }

        .stat-number {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            margin-bottom: 8px;
        }

        .stat-value {
            font-size: 2rem;
            font-weight: 700;
        }

        .stat-value.correct { color: #10B981; }
        .stat-value.incorrect { color: #EF4444; }
        .stat-value.unanswered { color: #6B7280; }

        .stat-label {
            font-size: 0.875rem;
            color: #6B7280;
        }

        .category-stats h3 {
            font-weight: 700;
            color: #111827;
            margin-bottom: 20px;
        }

        .category-stat {
            margin-bottom: 15px;
        }

        .category-stat-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 6px;
        }

        .category-name {
            font-size: 0.9rem;
            font-weight: 500;
            color: #374151;
        }

        .category-score {
            font-size: 0.9rem;
            color: #6B7280;
        }

        .category-progress {
            width: 100%;
            height: 8px;
            background: #E5E7EB;
            border-radius: 10px;
            overflow: hidden;
        }

        .category-progress-fill {
            height: 100%;
            background: #2563EB;
            transition: width 0.5s ease;
        }

        .action-buttons {
            display: flex;
            gap: 12px;
            margin-top: 12px;
        }

        .btn-small {
            padding: 12px 20px;
            font-size: 0.95rem;
        }

        .btn-icon {
            width: 20px;
            height: 20px;
        }

        .hidden {
            display: none;
        }

        @media (max-width: 768px) {
            h1 {
                font-size: 2rem;
            }

            .subtitle {
                font-size: 1rem;
            }

            .card {
                padding: 25px;
            }

            .info-grid {
                grid-template-columns: 1fr;
            }

            .btn-group {
                flex-direction: column;
            }

            .btn-group .btn {
                min-width: 100%;
            }

            .question-grid {
                grid-template-columns: repeat(5, 1fr);
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <!-- PANTALLA DE INICIO -->
        <div id="inicio-screen">
            <div class="header">
                <div class="icon-circle">
                    <svg fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253" />
                    </svg>
                </div>
                <h1>Simulador de Examen USICAMM</h1>
                <p class="subtitle">Marco Curricular Común EMS - Acuerdo 09/05/24</p>
            </div>

            <div class="card">
                <h2 style="font-size: 1.75rem; font-weight: 700; margin-bottom: 25px;">📋 Información del Examen</h2>
                
                <div class="info-grid">
                    <div class="info-item">
                        <div class="info-icon blue">📝</div>
                        <div class="info-content">
                            <h3>Total de Reactivos</h3>
                            <p>10 preguntas</p>
                        </div>
                    </div>

                    <div class="info-item">
                        <div class="info-icon purple">🎯</div>
                        <div class="info-content">
                            <h3>Casos de Estudio</h3>
                            <p>7 casos situacionales detallados</p>
                        </div>
                    </div>

                    <div class="info-item">
                        <div class="info-icon green">⏱️</div>
                        <div class="info-content">
                            <h3>Sin Límite de Tiempo</h3>
                            <p>Practica a tu propio ritmo</p>
                        </div>
                    </div>

                    <div class="info-item">
                        <div class="info-icon yellow">✅</div>
                        <div class="info-content">
                            <h3>Retroalimentación</h3>
                            <p>Justificaciones detalladas</p>
                        </div>
                    </div>
                </div>

                <div class="themes-box">
                    <h3><span style="font-size: 1.25rem;">💡</span> Temas Evaluados</h3>
                    <div class="themes-grid">
                        <div class="theme-item"><span class="theme-dot"></span>Formación Integral</div>
                        <div class="theme-item"><span class="theme-dot"></span>Evaluación Formativa</div>
                        <div class="theme-item"><span class="theme-dot"></span>Inclusión</div>
                        <div class="theme-item"><span class="theme-dot"></span>Equidad</div>
                        <div class="theme-item"><span class="theme-dot"></span>Pensamiento Crítico</div>
                        <div class="theme-item"><span class="theme-dot"></span>Transversalidad</div>
                        <div class="theme-item"><span class="theme-dot"></span>Corresponsabilidad</div>
                        <div class="theme-item"><span class="theme-dot"></span>Currículo Flexible</div>
                        <div class="theme-item"><span class="theme-dot"></span>Interculturalidad</div>
                        <div class="theme-item"><span class="theme-dot"></span>Retroalimentación</div>
                    </div>
                </div>

                <button onclick="iniciarExamen()" class="btn btn-primary">
                    Comenzar Examen
                </button>
            </div>

            <div class="tips-box">
                <h3>
                    <svg width="20" height="20" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <circle cx="12" cy="12" r="10"></circle>
                        <path d="M12 16v-4M12 8h.01"></path>
                    </svg>
                    Consejos para el Examen
                </h3>
                <ul>
                    <li><span>•</span> Lee cuidadosamente cada caso de estudio antes de ver las opciones</li>
                    <li><span>•</span> Identifica palabras clave del MCCEMS en las opciones</li>
                    <li><span>•</span> Descarta opciones con términos absolutos (solo, nunca, siempre, exclusivamente)</li>
                    <li><span>•</span> Revisa las justificaciones para reforzar tu aprendizaje</li>
                </ul>
            </div>
        </div>

        <!-- PANTALLA DEL EXAMEN -->
        <div id="examen-screen" class="hidden">
            <!-- Progreso -->
            <div class="card card-small" style="margin-bottom: 25px;">
                <div class="progress-header">
                    <div class="timer">
                        <svg width="20" height="20" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                            <circle cx="12" cy="12" r="10"></circle>
                            <path d="M12 6v6l4 2"></path>
                        </svg>
                        <span id="timer-display">0:00</span>
                    </div>
                    <div class="question-counter">
                        Pregunta <span id="current-question-num">1</span> de <span id="total-questions">10</span>
                    </div>
                </div>
                <div class="progress-bar">
                    <div class="progress-fill" id="progress-fill" style="width: 10%;"></div>
                </div>
            </div>

            <!-- Reactivo -->
            <div class="card" id="reactivo-container">
                <!-- El contenido se genera dinámicamente -->
            </div>

            <!-- Mapa de navegación -->
            <div class="navigation-map">
                <h3>Navegación Rápida</h3>
                <div class="question-grid" id="question-nav-grid">
                    <!-- Se genera dinámicamente -->
                </div>
                <div class="nav-legend">
                    <div class="legend-item">
                        <div class="legend-box" style="background: #2563EB;"></div>
                        <span>Actual</span>
                    </div>
                    <div class="legend-item">
                        <div class="legend-box" style="background: #D1FAE5;"></div>
                        <span>Respondida</span>
                    </div>
                    <div class="legend-item">
                        <div class="legend-box" style="background: #F3F4F6;"></div>
                        <span>Sin responder</span>
                    </div>
                </div>
            </div>
        </div>

        <!-- PANTALLA DE RESULTADOS -->
        <div id="resultados-screen" class="hidden">
            <div class="results-header">
                <div class="award-circle" id="award-circle">
                    <svg width="60" height="60" fill="none" stroke="white" stroke-width="2" viewBox="0 0 24 24">
                        <path d="M12 15l-3.5 1.85L9 12.5 6 9.5l4.5-.5L12 5l1.5 4 4.5.5-3 3 .5 4.35L12 15z" fill="white"></path>
                    </svg>
                </div>
                <h1>Examen Finalizado</h1>
                <p class="subtitle">Tiempo total: <span id="final-time">0:00</span></p>
            </div>

            <div class="card">
                <div style="text-align: center; margin-bottom: 40px;">
                    <div class="score-display" id="score-display">0%</div>
                    <p style="font-size: 1.25rem; color: #6B7280;" id="score-message">¡Excelente trabajo!</p>
                </div>

                <div class="stats-grid">
                    <div class="stat-card correct">
                        <div class="stat-number">
                            <svg width="24" height="24" fill="none" stroke="#10B981" stroke-width="2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z" />
                            </svg>
                            <span class="stat-value correct" id="stat-correct">0</span>
                        </div>
                        <p class="stat-label">Correctas</p>
                    </div>

                    <div class="stat-card incorrect">
                        <div class="stat-number">
                            <svg width="24" height="24" fill="none" stroke="#EF4444" stroke-width="2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M10 14l2-2m0 0l2-2m-2 2l-2-2m2 2l2 2m7-2a9 9 0 11-18 0 9 9 0 0118 0z" />
                            </svg>
                            <span class="stat-value incorrect" id="stat-incorrect">0</span>
                        </div>
                        <p class="stat-label">Incorrectas</p>
                    </div>

                    <div class="stat-card unanswered">
                        <div class="stat-number">
                            <svg width="24" height="24" fill="none" stroke="#6B7280" stroke-width="2" viewBox="0 0 24 24">
                                <circle cx="12" cy="12" r="10"></circle>
                                <path d="M12 16v-4M12 8h.01"></path>
                            </svg>
                            <span class="stat-value unanswered" id="stat-unanswered">0</span>
                        </div>
                        <p class="stat-label">Sin responder</p>
                    </div>
                </div>

                <div class="category-stats">
                    <h3>Desempeño por Categoría</h3>
                    <div id="category-stats-container">
                        <!-- Se genera dinámicamente -->
                    </div>
                </div>

                <div class="btn-group" style="margin-top: 30px;">
                    <button onclick="revisarRespuestas()" class="btn btn-primary">
                        Revisar Respuestas
                    </button>
                    <button onclick="reiniciarExamen()" class="btn btn-secondary">
                        <svg class="btn-icon" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15" />
                        </svg>
                        Reiniciar
                    </button>
                </div>
            </div>
        </div>
    </div>

    <script>
        // Base de datos de reactivos
        const REACTIVOS = [
            {
                id: 1,
                tipo: 'caso',
                categoria: 'Formación Integral',
                caso: `<strong>CONTEXTO:</strong><br/>
El profesor Martínez imparte Filosofía en sexto semestre. Observa que sus estudiantes memorizan conceptos para el examen pero no los aplican a su vida. Decide cambiar su estrategia y propone que cada estudiante identifique un dilema ético personal o comunitario, investigue diferentes posturas filosóficas, reflexione sobre sus valores, debata con compañeros y presente una postura fundamentada.<br/><br/>
La evaluación incluye: capacidad de análisis filosófico (30%), reflexión personal y autoconocimiento (25%), argumentación en el debate (25%), y compromiso con acciones concretas derivadas de su reflexión (20%).`,
                pregunta: 'Esta estrategia del profesor Martínez ejemplifica principalmente la formación:',
                opciones: [
                    'A) Exclusivamente intelectual, porque se centra en el análisis filosófico de conceptos.',
                    'B) Integral, porque desarrolla dimensiones intelectual, ética, social y emocional simultáneamente.',
                    'C) Fragmentada, porque divide la evaluación en cuatro criterios independientes.',
                    'D) Tradicional, porque mantiene la estructura de investigación-debate-evaluación.'
                ],
                correcta: 1,
                justificacion: `<strong>RESPUESTA CORRECTA: B</strong><br/><br/>
Este caso ejemplifica perfectamente la <strong>formación integral</strong> del MCCEMS:<br/><br/>
✓ <strong>INTELECTUAL:</strong> Análisis filosófico de posturas (30%)<br/>
✓ <strong>ÉTICA:</strong> Reflexión sobre valores y dilemas morales (25%)<br/>
✓ <strong>SOCIAL:</strong> Debate y diálogo con compañeros (25%)<br/>
✓ <strong>EMOCIONAL:</strong> Autoconocimiento y reflexión personal (implícito en el 25%)<br/>
✓ <strong>PRÁCTICA:</strong> Compromiso con acciones concretas (20%)<br/><br/>
<strong>POR QUÉ LAS OTRAS SON INCORRECTAS:</strong><br/><br/>
• <span style="color: #dc2626; font-weight: 600;">Opción A - FALSO:</span> No es "exclusivamente intelectual". El análisis filosófico es solo 30% y se combina con dimensiones éticas, sociales y emocionales. Señal roja: "exclusivamente".<br/><br/>
• <span style="color: #dc2626; font-weight: 600;">Opción C - FALSO:</span> Los cuatro criterios NO son "independientes", están integrados en un mismo proyecto holístico. Señal roja: "fragmentada, independientes".<br/><br/>
• <span style="color: #dc2626; font-weight: 600;">Opción D - FALSO:</span> La estrategia NO es "tradicional". Conecta filosofía con vida personal, promueve acción concreta y evalúa múltiples dimensiones del ser humano.<br/><br/>
<strong>📌 APRENDIZAJE CLAVE:</strong> Formación integral = desarrollo simultáneo de TODAS las dimensiones del ser humano en una misma actividad.`,
                articuloReferencia: 'Artículo 3 - Educación integral y humanista'
            },
            {
                id: 2,
                tipo: 'caso',
                categoria: 'Inclusión',
                caso: `<strong>CONTEXTO:</strong><br/>
En el grupo de Historia Universal de la profesora Sánchez hay una estudiante sorda usuaria de Lengua de Señas Mexicana (LSM). La profesora:<br/>
• Solicita a la institución un intérprete de LSM<br/>
• Aprende señas básicas para saludar y comunicarse directamente<br/>
• Proporciona materiales visuales y presentaciones antes de clase<br/>
• Organiza equipos donde la estudiante aporta desde sus fortalezas (investigación visual, análisis de imágenes históricas)<br/>
• Sensibiliza al grupo sobre cultura sorda y todos aprenden algunas señas<br/><br/>
La estudiante participa activamente y obtiene calificaciones sobresalientes.`,
                pregunta: 'Las acciones de la profesora Sánchez demuestran principalmente el principio rector de:',
                opciones: [
                    'A) Equidad, porque proporciona recursos diferentes a una estudiante con necesidades especiales.',
                    'B) Inclusión, porque garantiza acceso, participación plena y elimina barreras para el aprendizaje.',
                    'C) Asistencialismo, porque ayuda a una estudiante que tiene dificultades.',
                    'D) Diferenciación, porque trata de manera distinta a una estudiante del resto del grupo.'
                ],
                correcta: 1,
                justificacion: `<strong>RESPUESTA CORRECTA: B</strong><br/><br/>
Este caso ejemplifica el principio de <strong>INCLUSIÓN</strong> (Artículo 6) en su forma más completa:<br/><br/>
✓ <strong>ACCESO:</strong> Intérprete de LSM garantiza acceso a la información<br/>
✓ <strong>PARTICIPACIÓN PLENA:</strong> La estudiante participa activamente, no solo "está presente"<br/>
✓ <strong>ELIMINACIÓN DE BARRERAS:</strong> Materiales visuales previos, equipos estratégicos<br/>
✓ <strong>VALORACIÓN DE LA DIVERSIDAD:</strong> Sensibilización del grupo sobre cultura sorda<br/>
✓ <strong>APRENDIZAJE EFECTIVO:</strong> Calificaciones sobresalientes comprueban el aprendizaje<br/><br/>
<strong>DISTINCIÓN CRUCIAL:</strong><br/>
• <strong>Inclusión</strong> = Transformar el entorno para que TODOS participen plenamente<br/>
• <strong>Equidad</strong> = Recursos diferenciados según necesidades (complementaria, pero aquí el énfasis es inclusión)<br/><br/>
<strong>POR QUÉ LAS OTRAS SON INCORRECTAS:</strong><br/><br/>
• <span style="color: #dc2626; font-weight: 600;">Opción A - PARCIAL:</span> Sí hay equidad, pero el caso enfatiza la transformación del entorno completo (grupo aprende señas, sensibilización), que es característica de INCLUSIÓN.<br/><br/>
• <span style="color: #dc2626; font-weight: 600;">Opción C - INTERPRETACIÓN NEGATIVA:</span> "Asistencialismo" implica ayuda paternalista. La estudiante NO es pasiva, participa activamente y aporta desde sus fortalezas.<br/><br/>
• <span style="color: #dc2626; font-weight: 600;">Opción D - DISTRACTOR:</span> La diferenciación es medio para la inclusión, no el fin.<br/><br/>
<strong>📌 APRENDIZAJE CLAVE:</strong> Inclusión transforma el ENTORNO completo para que la diversidad sea valorada y todos participen plenamente.`,
                articuloReferencia: 'Artículo 6 - Principio de Inclusión'
            },
            {
                id: 3,
                tipo: 'directo',
                categoria: 'Evaluación Formativa',
                pregunta: 'Según el Artículo 68 del Acuerdo 09/05/24, el ciclo de evaluación formativa debe incluir:',
                opciones: [
                    'A) Únicamente evaluación sumativa al final de cada unidad temática.',
                    'B) Diagnóstico inicial, evaluación formativa continua, retroalimentación específica y ajustes pedagógicos.',
                    'C) Exámenes estandarizados aplicados trimestralmente.',
                    'D) Autoevaluación exclusiva por parte de los estudiantes.'
                ],
                correcta: 1,
                justificacion: `<strong>RESPUESTA CORRECTA: B</strong><br/><br/>
El Artículo 68 establece un <strong>ciclo integral de evaluación formativa</strong> con cuatro componentes esenciales:<br/><br/>
<strong>1. DIAGNÓSTICO INICIAL:</strong> Identificar conocimientos previos y necesidades al comenzar<br/>
<strong>2. EVALUACIÓN FORMATIVA CONTINUA:</strong> Monitorear progreso durante TODO el proceso<br/>
<strong>3. RETROALIMENTACIÓN ESPECÍFICA:</strong> Información constructiva sobre desempeño y mejora<br/>
<strong>4. AJUSTES PEDAGÓGICOS:</strong> Modificar enseñanza según resultados de la evaluación<br/><br/>
<strong>POR QUÉ LAS OTRAS SON INCORRECTAS:</strong><br/><br/>
• <span style="color: #dc2626; font-weight: 600;">Opción A:</span> "Únicamente sumativa" contradice directamente la evaluación FORMATIVA. Señal roja: "únicamente".<br/><br/>
• <span style="color: #dc2626; font-weight: 600;">Opción C:</span> Exámenes estandarizados trimestrales son evaluación sumativa periódica, NO formativa continua.<br/><br/>
• <span style="color: #dc2626; font-weight: 600;">Opción D:</span> La autoevaluación es valiosa pero NO es "exclusiva". El docente tiene rol fundamental. Señal roja: "exclusiva".<br/><br/>
<strong>📌 CONCEPTO CLAVE:</strong> Formativa = proceso CONTINUO que ACOMPAÑA el aprendizaje, no eventos aislados que lo miden al final.`,
                articuloReferencia: 'Artículo 68 - Evaluación formativa'
            },
            {
                id: 4,
                tipo: 'caso',
                categoria: 'Corresponsabilidad',
                caso: `<strong>CONTEXTO:</strong><br/>
En el plantel hay alto índice de reprobación en Matemáticas. El director convoca a una mesa de trabajo con: docentes de Matemáticas, el orientador educativo, representantes estudiantiles, coordinación académica y representantes de padres de familia.<br/><br/>
Juntos identifican causas (deficiencias en nivel previo, ansiedad matemática, desconexión con aplicaciones reales) y diseñan estrategias compartidas:<br/>
• Docentes: Implementan nuevas metodologías activas<br/>
• Orientador: Talleres de manejo de ansiedad y técnicas de estudio<br/>
• Coordinación: Curso propedéutico de nivelación<br/>
• Estudiantes: Grupos de estudio entre pares<br/>
• Padres: Acompañamiento emocional sin presión excesiva`,
                pregunta: 'Esta iniciativa del plantel refleja principalmente el principio de:',
                opciones: [
                    'A) Responsabilidad exclusiva de los docentes para mejorar sus métodos de enseñanza.',
                    'B) Corresponsabilidad compartida entre todos los actores educativos para mejorar el aprendizaje.',
                    'C) Descentralización administrativa que delega responsabilidades a diferentes áreas.',
                    'D) Sobrecarga de tareas para los estudiantes al involucrar múltiples actores.'
                ],
                correcta: 1,
                justificacion: `<strong>RESPUESTA CORRECTA: B</strong><br/><br/>
Este caso ejemplifica perfectamente el <strong>Artículo 70 sobre CORRESPONSABILIDAD</strong>:<br/><br/>
<strong>CORRESPONSABILIDAD = responsabilidad COMPARTIDA:</strong><br/><br/>
✓ <strong>AUTORIDADES:</strong> Convocan, facilitan recursos (curso propedéutico)<br/>
✓ <strong>DOCENTES:</strong> Innovan metodologías, implementan cambios pedagógicos<br/>
✓ <strong>ORIENTADOR:</strong> Atiende dimensión socioemocional (ansiedad)<br/>
✓ <strong>ESTUDIANTES:</strong> Participan activamente (grupos de estudio)<br/>
✓ <strong>FAMILIAS:</strong> Acompañan emocionalmente sin presión<br/><br/>
<strong>Característica clave:</strong> Todos aportan desde su rol específico hacia un objetivo común. Nadie carga solo con la responsabilidad.<br/><br/>
<strong>POR QUÉ LAS OTRAS SON INCORRECTAS:</strong><br/><br/>
• <span style="color: #dc2626; font-weight: 600;">Opción A:</span> Contradice el caso que muestra colaboración de TODOS, no "exclusiva" de docentes. Señal roja: "exclusiva".<br/><br/>
• <span style="color: #dc2626; font-weight: 600;">Opción C:</span> No es sobre descentralización administrativa, es sobre responsabilidad PEDAGÓGICA compartida.<br/><br/>
• <span style="color: #dc2626; font-weight: 600;">Opción D:</span> Los estudiantes participan voluntariamente, no es "sobrecarga". Es empoderamiento.<br/><br/>
<strong>📌 APRENDIZAJE CLAVE:</strong> Corresponsabilidad = cada actor contribuye desde su rol específico hacia un objetivo educativo común.`,
                articuloReferencia: 'Artículo 70 - Corresponsabilidad'
            },
            {
                id: 5,
                tipo: 'caso',
                categoria: 'Pensamiento Crítico',
                caso: `<strong>CONTEXTO:</strong><br/>
La profesora Jiménez enseña Estructura Socioeconómica de México. Para el tema "Desigualdad económica", en lugar de exponer datos, propone:<br/>
1. Estudiantes investigan en fuentes diversas (INEGI, CONEVAL, académicos, periodismo)<br/>
2. Comparan datos y detectan contradicciones o diferencias<br/>
3. Analizan la metodología y posibles sesgos de cada fuente<br/>
4. Debaten interpretaciones distintas del mismo fenómeno<br/>
5. Construyen su propia postura fundamentada en evidencia<br/>
6. Identifican qué información les falta y qué no pueden afirmar con certeza<br/><br/>
La profesora NO dice "cuál interpretación es correcta", sino que evalúa la calidad del razonamiento y la fundamentación.`,
                pregunta: 'Esta metodología de la profesora Jiménez desarrolla principalmente:',
                opciones: [
                    'A) Confusión en los estudiantes al presentar fuentes contradictorias sin dar la respuesta correcta.',
                    'B) Pensamiento crítico, análisis de fuentes, argumentación fundamentada y reconocimiento de límites del conocimiento.',
                    'C) Relativismo, porque sugiere que todas las interpretaciones son igualmente válidas.',
                    'D) Sobrecarga de información al exigir consultar múltiples fuentes sobre un mismo tema.'
                ],
                correcta: 1,
                justificacion: `<strong>RESPUESTA CORRECTA: B</strong><br/><br/>
Ejemplo magistral de desarrollo del <strong>PENSAMIENTO CRÍTICO</strong> (Artículo 6):<br/><br/>
<strong>ELEMENTOS PRESENTES:</strong><br/><br/>
✓ <strong>ANÁLISIS DE FUENTES:</strong> Comparan datos de diferentes orígenes<br/>
✓ <strong>DETECCIÓN DE SESGOS:</strong> Analizan metodología y posibles sesgos<br/>
✓ <strong>EVALUACIÓN DE EVIDENCIA:</strong> No aceptan información pasivamente<br/>
✓ <strong>ARGUMENTACIÓN FUNDAMENTADA:</strong> Construyen postura basada en evidencia<br/>
✓ <strong>METACOGNICIÓN:</strong> Identifican límites de su conocimiento<br/>
✓ <strong>AUTONOMÍA INTELECTUAL:</strong> El docente no impone "la respuesta correcta"<br/><br/>
<strong>POR QUÉ LAS OTRAS SON INCORRECTAS:</strong><br/><br/>
• <span style="color: #dc2626; font-weight: 600;">Opción A:</span> Presentar fuentes contradictorias NO genera confusión, genera análisis crítico. El pensamiento crítico requiere evaluar perspectivas múltiples.<br/><br/>
• <span style="color: #dc2626; font-weight: 600;">Opción C:</span> NO es relativismo. La profesora evalúa "calidad del razonamiento", no dice que todas son iguales. Pensamiento crítico ≠ Relativismo.<br/><br/>
• <span style="color: #dc2626; font-weight: 600;">Opción D:</span> Consultar múltiples fuentes es ESENCIAL para pensamiento crítico, no "sobrecarga".<br/><br/>
<strong>📌 APRENDIZAJE CLAVE:</strong> Pensamiento crítico = capacidad de analizar, evaluar evidencia, detectar sesgos y fundamentar posturas con razonamiento riguroso.`,
                articuloReferencia: 'Artículo 6 - Principio de Pensamiento Crítico'
            },
            {
                id: 6,
                tipo: 'directo',
                categoria: 'Currículo Flexible',
                pregunta: 'El Artículo 40 sobre estructura curricular flexible implica principalmente que:',
                opciones: [
                    'A) Todos los estudiantes deben cursar exactamente las mismas asignaturas en el mismo orden.',
                    'B) Los estudiantes pueden elegir trayectorias personalizadas según sus intereses, necesidades y proyecto de vida.',
                    'C) Se elimina toda estructura curricular para que cada quien estudie lo que quiera.',
                    'D) Solo los estudiantes destacados pueden acceder a opciones curriculares especiales.'
                ],
                correcta: 1,
                justificacion: `<strong>RESPUESTA CORRECTA: B</strong><br/><br/>
El <strong>Artículo 40 sobre currículo flexible</strong> establece:<br/><br/>
<strong>FLEXIBILIDAD CURRICULAR significa:</strong><br/><br/>
✓ <strong>TRAYECTORIAS PERSONALIZADAS:</strong> Estudiantes eligen según intereses y proyecto de vida<br/>
✓ <strong>ADAPTACIÓN A NECESIDADES:</strong> Reconoce diversidad de contextos y características<br/>
✓ <strong>INTEGRACIÓN ARTICULADA:</strong> Flexibilidad dentro de marco coherente, no caos<br/>
✓ <strong>EQUIDAD:</strong> Todos tienen acceso a opciones, no solo "destacados"<br/><br/>
<strong>POR QUÉ LAS OTRAS SON INCORRECTAS:</strong><br/><br/>
• <span style="color: #dc2626; font-weight: 600;">Opción A:</span> "Exactamente las mismas... mismo orden" es lo OPUESTO a flexibilidad. Es rigidez. Señal roja: "exactamente".<br/><br/>
• <span style="color: #dc2626; font-weight: 600;">Opción C:</span> Flexibilidad NO es anarquía curricular. Hay estructura y marco común (MCCEMS), pero con opciones de trayectorias.<br/><br/>
• <span style="color: #dc2626; font-weight: 600;">Opción D:</span> Contradice EQUIDAD. La flexibilidad es para TODOS, no "solo destacados". Señal roja: "solo".<br/><br/>
<strong>📌 CONCEPTO CLAVE:</strong> Flexible = múltiples trayectorias posibles dentro de un marco coherente. NO es "sin estructura" ni "todos igual".`,
                articuloReferencia: 'Artículo 40 - Estructura curricular flexible'
            },
            {
                id: 7,
                tipo: 'caso',
                categoria: 'Transversalidad',
                caso: `<strong>CONTEXTO:</strong><br/>
El plantel organiza la "Semana de la Sustentabilidad". En lugar de actividades aisladas por materia, diseñan un proyecto transversal donde TODAS las asignaturas abordan el tema desde su perspectiva:<br/>
• BIOLOGÍA: Ecosistemas locales y biodiversidad<br/>
• QUÍMICA: Contaminantes y energías alternativas<br/>
• MATEMÁTICAS: Estadísticas de consumo y huella ecológica<br/>
• HISTORIA: Movimientos ambientalistas<br/>
• ÉTICA: Responsabilidad con generaciones futuras<br/>
• COMUNICACIÓN: Campañas de concientización<br/>
• ARTE: Instalaciones con material reciclado<br/><br/>
El producto final es un "Diagnóstico y Plan de Acción Sustentable" para el plantel que integra todos los saberes.`,
                pregunta: 'Esta iniciativa del plantel ejemplifica principalmente:',
                opciones: [
                    'A) Fragmentación del conocimiento al dividir la sustentabilidad entre múltiples asignaturas.',
                    'B) Transversalidad e integración curricular al abordar un tema complejo desde múltiples campos del saber.',
                    'C) Confusión para los estudiantes al mezclar contenidos de diferentes materias.',
                    'D) Evaluación sumativa interdisciplinaria centrada en el producto final.'
                ],
                correcta: 1,
                justificacion: `<strong>RESPUESTA CORRECTA: B</strong><br/><br/>
Ejemplo perfecto de <strong>TRANSVERSALIDAD e INTEGRACIÓN CURRICULAR</strong> (Artículos 51-53):<br/><br/>
<strong>CARACTERÍSTICAS PRESENTES:</strong><br/><br/>
✓ <strong>UN OBJETO DE ESTUDIO COMPLEJO:</strong> Sustentabilidad (fenómeno multidimensional)<br/>
✓ <strong>MÚLTIPLES PERSPECTIVAS:</strong> Ciencias + humanidades + artes<br/>
✓ <strong>INTEGRACIÓN:</strong> Todas las perspectivas convergen en UN producto integrado<br/>
✓ <strong>CONTEXTUALIZADO:</strong> Problema real del plantel<br/>
✓ <strong>APLICACIÓN PRÁCTICA:</strong> Plan de acción concreto<br/><br/>
<strong>DISTINCIÓN CRUCIAL:</strong><br/>
• <strong>Fragmentación</strong> = Cada materia trabaja independiente, sin conexión<br/>
• <strong>Transversalidad</strong> = Todas las materias dialogan sobre UN mismo fenómeno complejo<br/><br/>
<strong>POR QUÉ LAS OTRAS SON INCORRECTAS:</strong><br/><br/>
• <span style="color: #dc2626; font-weight: 600;">Opción A:</span> Lo OPUESTO a fragmentación. Precisamente INTEGRA conocimientos. Señal roja: "fragmentación".<br/><br/>
• <span style="color: #dc2626; font-weight: 600;">Opción C:</span> Abordar desde múltiples campos NO genera confusión, genera comprensión profunda de problemas complejos.<br/><br/>
• <span style="color: #dc2626; font-weight: 600;">Opción D:</span> No sabemos si es solo sumativa. La transversalidad es el concepto central.<br/><br/>
<strong>📌 APRENDIZAJE CLAVE:</strong> Transversalidad = múltiples campos formativos abordando UN mismo problema complejo de forma integrada.`,
                articuloReferencia: 'Artículos 51-53 - Integración curricular y transversalidad'
            },
            {
                id: 8,
                tipo: 'directo',
                categoria: 'Interculturalidad',
                pregunta: 'El principio de interculturalidad establecido en el Artículo 6 implica:',
                opciones: [
                    'A) Tolerar pasivamente la diversidad cultural sin interacción activa.',
                    'B) Diálogo respetuoso y enriquecimiento mutuo entre distintas culturas reconociendo la pluralidad.',
                    'C) Imponer la cultura mayoritaria sobre las minoritarias para lograr cohesión social.',
                    'D) Segregar a estudiantes según su origen cultural en grupos homogéneos.'
                ],
                correcta: 1,
                justificacion: `<strong>RESPUESTA CORRECTA: B</strong><br/><br/>
El principio de <strong>INTERCULTURALIDAD</strong> (Artículo 6) se caracteriza por:<br/><br/>
✓ <strong>DIÁLOGO ACTIVO:</strong> NO es tolerancia pasiva, es intercambio genuino<br/>
✓ <strong>RESPETO MUTUO:</strong> Todas las culturas tienen igual valor y dignidad<br/>
✓ <strong>ENRIQUECIMIENTO RECÍPROCO:</strong> Aprender unos de otros, no solo "aceptar"<br/>
✓ <strong>RECONOCIMIENTO DE PLURALIDAD:</strong> México es país pluricultural<br/>
✓ <strong>CONVIVENCIA ARMÓNICA:</strong> Construir juntos, no solo coexistir<br/><br/>
<strong>DIFERENCIAS IMPORTANTES:</strong><br/>
• <strong>Tolerancia:</strong> "Te acepto aunque eres diferente" (pasivo, jerárquico)<br/>
• <strong>Interculturalidad:</strong> "Aprendemos juntos desde nuestras diferencias" (activo, horizontal)<br/><br/>
<strong>POR QUÉ LAS OTRAS SON INCORRECTAS:</strong><br/><br/>
• <span style="color: #dc2626; font-weight: 600;">Opción A:</span> Tolerancia pasiva NO es interculturalidad. Falta el diálogo activo y enriquecimiento mutuo.<br/><br/>
• <span style="color: #dc2626; font-weight: 600;">Opción C:</span> Imponer una cultura sobre otras es lo OPUESTO. Es asimilacionismo o colonialismo cultural.<br/><br/>
• <span style="color: #dc2626; font-weight: 600;">Opción D:</span> Segregar en grupos homogéneos es multiculturalismo separatista. La interculturalidad requiere INTERACCIÓN.<br/><br/>
<strong>📌 CONCEPTO CLAVE:</strong> Interculturalidad = diálogo horizontal y enriquecimiento mutuo entre culturas.`,
                articuloReferencia: 'Artículo 6 - Principio de Interculturalidad'
            },
            {
                id: 9,
                tipo: 'caso',
                categoria: 'Retroalimentación',
                caso: `<strong>CONTEXTO:</strong><br/>
El profesor Rodríguez enseña Taller de Lectura y Redacción. Después de que los estudiantes entregan un ensayo argumentativo, implementa:<br/>
1. Comentarios específicos en el margen sobre cada párrafo ("Este argumento necesita más evidencia", "Excelente uso de conectores")<br/>
2. Retroalimentación oral individual de 5 minutos con cada estudiante<br/>
3. Identifica patrones de error comunes y da una sesión grupal al respecto<br/>
4. Ofrece oportunidad de reescribir con base en la retroalimentación<br/>
5. Al final, los estudiantes escriben qué aprendieron del proceso (metacognición)`,
                pregunta: 'La práctica del profesor Rodríguez sobre retroalimentación es consistente con el MCCEMS porque:',
                opciones: [
                    'A) Consume demasiado tiempo del docente en comentarios individuales.',
                    'B) Proporciona retroalimentación específica, constructiva y orientada a la mejora continua del aprendizaje.',
                    'C) Genera dependencia de los estudiantes hacia el docente al ofrecer reescritura.',
                    'D) Se centra en la calificación al permitir que mejore con la nueva versión.'
                ],
                correcta: 1,
                justificacion: `<strong>RESPUESTA CORRECTA: B</strong><br/><br/>
Esta práctica ejemplifica la <strong>RETROALIMENTACIÓN de calidad</strong> según el Artículo 68:<br/><br/>
<strong>CARACTERÍSTICAS PRESENTES:</strong><br/><br/>
✓ <strong>ESPECÍFICA:</strong> Comentarios concretos, no genéricos<br/>
✓ <strong>CONSTRUCTIVA:</strong> Señala qué mejorar y cómo<br/>
✓ <strong>OPORTUNA:</strong> Individual oral + grupal según patrones<br/>
✓ <strong>ORIENTADA A MEJORA:</strong> Oportunidad de reescribir aplicando aprendizajes<br/>
✓ <strong>PROMUEVE METACOGNICIÓN:</strong> Reflexión sobre qué aprendieron<br/>
✓ <strong>FORMATIVA:</strong> El proceso importa tanto como el producto<br/><br/>
<strong>POR QUÉ LAS OTRAS SON INCORRECTAS:</strong><br/><br/>
• <span style="color: #dc2626; font-weight: 600;">Opción A:</span> "Consume tiempo" es objeción logística, NO pedagógica. El MCCEMS prioriza calidad del aprendizaje.<br/><br/>
• <span style="color: #dc2626; font-weight: 600;">Opción C:</span> Ofrecer oportunidad de mejorar NO genera "dependencia", genera AUTONOMÍA al aprender del error.<br/><br/>
• <span style="color: #dc2626; font-weight: 600;">Opción D:</span> Permitir mejorar calificación NO significa centrarse en calificación. Se centra en APRENDIZAJE.<br/><br/>
<strong>📌 APRENDIZAJE CLAVE:</strong> Retroalimentación de calidad es específica, constructiva, oportuna y orientada a la mejora.`,
                articuloReferencia: 'Artículo 68 - Retroalimentación en evaluación formativa'
            },
            {
                id: 10,
                tipo: 'caso',
                categoria: 'Equidad',
                caso: `<strong>CONTEXTO:</strong><br/>
En un grupo de Informática, la profesora detecta que algunos estudiantes tienen computadora e internet en casa, mientras otros no. Para el proyecto final de programación, implementa:<br/>
• Estudiantes CON recursos en casa: Pueden trabajar en horarios flexibles<br/>
• Estudiantes SIN recursos: Acceso prioritario al laboratorio en horarios extendidos y fines de semana<br/>
• Todos reciben el mismo tiempo EFECTIVO de acceso a equipos (20 horas)<br/>
• Todos desarrollan el mismo tipo de proyecto con los mismos criterios de calidad<br/>
• Forma equipos mixtos para compartir conocimientos`,
                pregunta: 'Esta estrategia de la profesora ejemplifica el principio de:',
                opciones: [
                    'A) Igualdad, porque todos reciben el mismo tiempo efectivo de acceso (20 horas).',
                    'B) Equidad, porque proporciona condiciones diferenciadas para que todos tengan las mismas oportunidades reales.',
                    'C) Privilegio, porque da acceso prioritario al laboratorio a un grupo de estudiantes.',
                    'D) Desigualdad, porque algunos trabajan en casa y otros en el laboratorio.'
                ],
                correcta: 1,
                justificacion: `<strong>RESPUESTA CORRECTA: B</strong><br/><br/>
Caso clásico de <strong>EQUIDAD</strong> (Artículo 6):<br/><br/>
<strong>¿POR QUÉ ES EQUIDAD Y NO IGUALDAD?</strong><br/><br/>
• <strong>IGUALDAD:</strong> "Todos acceden en mismo horario, mismo tiempo"<br/>
• <strong>EQUIDAD:</strong> "Ajusto condiciones según necesidades para oportunidades REALES"<br/><br/>
<strong>ELEMENTOS DE EQUIDAD:</strong><br/><br/>
✓ <strong>RECONOCE DESIGUALDAD PREVIA:</strong> Algunos tienen recursos, otros no<br/>
✓ <strong>AJUSTA CONDICIONES:</strong> Acceso prioritario para quien lo necesita<br/>
✓ <strong>IGUALA OPORTUNIDADES REALES:</strong> Todos tienen 20 horas EFECTIVAS<br/>
✓ <strong>MANTIENE EXPECTATIVAS:</strong> Mismo proyecto, mismos criterios<br/>
✓ <strong>INCLUSIÓN:</strong> Equipos mixtos para compartir<br/><br/>
<strong>POR QUÉ LAS OTRAS SON INCORRECTAS:</strong><br/><br/>
• <span style="color: #dc2626; font-weight: 600;">Opción A:</span> Las 20 horas son resultado de EQUIDAD, no de igualdad. Error común: confundir igualdad de resultado con igualdad de trato.<br/><br/>
• <span style="color: #dc2626; font-weight: 600;">Opción C:</span> Acceso prioritario NO es "privilegio" injusto, es COMPENSACIÓN equitativa de desventaja previa.<br/><br/>
• <span style="color: #dc2626; font-weight: 600;">Opción D:</span> Sí hay diferencia en DÓNDE, pero NO en OPORTUNIDADES. La equidad iguala oportunidades reales.<br/><br/>
<strong>📌 APRENDIZAJE CLAVE:</strong> Equidad = ajustar condiciones según necesidades para igualar oportunidades REALES, no solo formales.`,
                articuloReferencia: 'Artículo 6 - Principio de Equidad'
            }
        ];

        // Estado global
        let estado = {
            preguntaActual: 0,
            respuestas: {},
            tiempoInicio: null,
            tiempoTranscurrido: 0,
            intervaloTimer: null,
            mostrarJustificacion: false,
            finalizado: false
        };

        // Funciones de utilidad
        function formatearTiempo(segundos) {
            const mins = Math.floor(segundos / 60);
            const secs = segundos % 60;
            return `${mins}:${secs.toString().padStart(2, '0')}`;
        }

        // Funciones principales
        function iniciarExamen() {
            document.getElementById('inicio-screen').classList.add('hidden');
            document.getElementById('examen-screen').classList.remove('hidden');
            
            estado.tiempoInicio = Date.now();
            estado.preguntaActual = 0;
            estado.respuestas = {};
            estado.mostrarJustificacion = false;
            estado.finalizado = false;

            // Iniciar timer
            estado.intervaloTimer = setInterval(() => {
                estado.tiempoTranscurrido = Math.floor((Date.now() - estado.tiempoInicio) / 1000);
                document.getElementById('timer-display').textContent = formatearTiempo(estado.tiempoTranscurrido);
            }, 1000);

            generarNavegacion();
            mostrarReactivo();
        }

        function generarNavegacion() {
            const grid = document.getElementById('question-nav-grid');
            grid.innerHTML = '';
            
            REACTIVOS.forEach((_, index) => {
                const btn = document.createElement('button');
                btn.className = 'question-nav-btn';
                btn.textContent = index + 1;
                btn.onclick = () => irAPregunta(index);
                actualizarBotonNavegacion(btn, index);
                grid.appendChild(btn);
            });
        }

        function actualizarBotonNavegacion(btn, index) {
            btn.classList.remove('current', 'answered', 'unanswered');
            
            if (index === estado.preguntaActual) {
                btn.classList.add('current');
            } else if (estado.respuestas[index] !== undefined) {
                btn.classList.add('answered');
            } else {
                btn.classList.add('unanswered');
            }
        }

        function actualizarNavegacionCompleta() {
            const buttons = document.querySelectorAll('.question-nav-btn');
            buttons.forEach((btn, index) => {
                actualizarBotonNavegacion(btn, index);
            });
        }

        function irAPregunta(index) {
            estado.preguntaActual = index;
            estado.mostrarJustificacion = false;
            mostrarReactivo();
            actualizarNavegacionCompleta();
        }

        function mostrarReactivo() {
            const reactivo = REACTIVOS[estado.preguntaActual];
            const container = document.getElementById('reactivo-container');
            
            // Actualizar contador y progreso
            document.getElementById('current-question-num').textContent = estado.preguntaActual + 1;
            document.getElementById('total-questions').textContent = REACTIVOS.length;
            const progreso = ((estado.preguntaActual + 1) / REACTIVOS.length) * 100;
            document.getElementById('progress-fill').style.width = progreso + '%';
            
            let html = `
                <div class="category-badge">${reactivo.categoria}</div>
            `;
            
            // Caso (si existe)
            if (reactivo.caso) {
                html += `<div class="case-box">${reactivo.caso}</div>`;
            }
            
            // Pregunta
            html += `<div class="question-text">${reactivo.pregunta}</div>`;
            
            // Opciones
            html += '<div style="margin-bottom: 25px;">';
            reactivo.opciones.forEach((opcion, index) => {
                const esSeleccionada = estado.respuestas[estado.preguntaActual] === index;
                const esCorrecta = reactivo.correcta === index;
                
                let clases = 'option';
                if (estado.mostrarJustificacion) {
                    clases += ' disabled';
                    if (esCorrecta) clases += ' correct';
                    else if (esSeleccionada && !esCorrecta) clases += ' incorrect';
                    else clases += ' disabled';
                } else if (esSeleccionada) {
                    clases += ' selected';
                }
                
                html += `
                    <button class="${clases}" onclick="${!estado.mostrarJustificacion ? `seleccionarOpcion(${index})` : ''}" ${estado.mostrarJustificacion ? 'disabled' : ''}>
                        <div class="option-radio">
                            ${esSeleccionada || (estado.mostrarJustificacion && esCorrecta) ? '<div class="option-radio-inner"></div>' : ''}
                        </div>
                        <span>${opcion}</span>
                        ${estado.mostrarJustificacion && esCorrecta ? '<svg style="width: 24px; height: 24px; margin-left: auto; stroke: #10B981; flex-shrink: 0;" fill="none" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z" /></svg>' : ''}
                        ${estado.mostrarJustificacion && esSeleccionada && !esCorrecta ? '<svg style="width: 24px; height: 24px; margin-left: auto; stroke: #EF4444; flex-shrink: 0;" fill="none" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M10 14l2-2m0 0l2-2m-2 2l-2-2m2 2l2 2m7-2a9 9 0 11-18 0 9 9 0 0118 0z" /></svg>' : ''}
                    </button>
                `;
            });
            html += '</div>';
            
            // Justificación
            if (estado.mostrarJustificacion) {
                html += `
                    <div class="justification-box">
                        <h3><span style="font-size: 1.5rem;">📚</span> Justificación Detallada</h3>
                        <div class="justification-content">
                            ${reactivo.justificacion}
                        </div>
                        <div class="article-reference">
                            <p><strong>Artículo de Referencia:</strong> ${reactivo.articuloReferencia}</p>
                        </div>
                    </div>
                `;
            }
            
            // Botones de acción
            html += '<div class="action-buttons">';
            
            // Botón Anterior
            html += `
                <button onclick="preguntaAnterior()" class="btn btn-secondary btn-small" ${estado.preguntaActual === 0 ? 'disabled style="opacity: 0.5; cursor: not-allowed;"' : ''}>
                    <svg class="btn-icon" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7" />
                    </svg>
                    Anterior
                </button>
            `;
            
            // Botón Ver Justificación
            if (!estado.mostrarJustificacion && estado.respuestas[estado.preguntaActual] !== undefined) {
                html += `
                    <button onclick="verJustificacion()" class="btn btn-small" style="background: #F59E0B; color: white;">
                        Ver Justificación
                    </button>
                `;
            }
            
            // Botón Siguiente o Finalizar
            if (estado.preguntaActual < REACTIVOS.length - 1) {
                html += `
                    <button onclick="siguientePregunta()" class="btn btn-primary btn-small" style="margin-left: auto;">
                        Siguiente
                        <svg class="btn-icon" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7" />
                        </svg>
                    </button>
                `;
            } else {
                html += `
                    <button onclick="finalizarExamen()" class="btn btn-success btn-small" style="margin-left: auto;">
                        <svg class="btn-icon" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                            <path d="M12 15l-3.5 1.85L9 12.5 6 9.5l4.5-.5L12 5l1.5 4 4.5.5-3 3 .5 4.35L12 15z" fill="currentColor"></path>
                        </svg>
                        Finalizar Examen
                    </button>
                `;
            }
            
            html += '</div>';
            
            container.innerHTML = html;
        }

        function seleccionarOpcion(index) {
            estado.respuestas[estado.preguntaActual] = index;
            mostrarReactivo();
            actualizarNavegacionCompleta();
        }

        function verJustificacion() {
            estado.mostrarJustificacion = true;
            mostrarReactivo();
        }

        function siguientePregunta() {
            if (estado.preguntaActual < REACTIVOS.length - 1) {
                estado.preguntaActual++;
                estado.mostrarJustificacion = false;
                mostrarReactivo();
                actualizarNavegacionCompleta();
                window.scrollTo({ top: 0, behavior: 'smooth' });
            }
        }

        function preguntaAnterior() {
            if (estado.preguntaActual > 0) {
                estado.preguntaActual--;
                estado.mostrarJustificacion = false;
                mostrarReactivo();
                actualizarNavegacionCompleta();
                window.scrollTo({ top: 0, behavior: 'smooth' });
            }
        }

        function finalizarExamen() {
            clearInterval(estado.intervaloTimer);
            estado.finalizado = true;
            
            document.getElementById('examen-screen').classList.add('hidden');
            document.getElementById('resultados-screen').classList.remove('hidden');
            
            mostrarResultados();
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        function calcularResultados() {
            let correctas = 0;
            let incorrectas = 0;
            let sinResponder = 0;
            
            REACTIVOS.forEach((reactivo, index) => {
                const respuesta = estado.respuestas[index];
                if (respuesta === undefined) {
                    sinResponder++;
                } else if (respuesta === reactivo.correcta) {
                    correctas++;
                } else {
                    incorrectas++;
                }
            });
            
            const calificacion = ((correctas / REACTIVOS.length) * 100).toFixed(1);
            
            return { correctas, incorrectas, sinResponder, calificacion };
        }

        function mostrarResultados() {
            const { correctas, incorrectas, sinResponder, calificacion } = calcularResultados();
            const aprobado = parseFloat(calificacion) >= 70;
            
            // Award circle
            const awardCircle = document.getElementById('award-circle');
            awardCircle.className = 'award-circle ' + (aprobado ? 'success' : 'fail');
            
            // Tiempo final
            document.getElementById('final-time').textContent = formatearTiempo(estado.tiempoTranscurrido);
            
            // Score
            const scoreDisplay = document.getElementById('score-display');
            scoreDisplay.textContent = calificacion + '%';
            scoreDisplay.className = 'score-display ' + (aprobado ? 'success' : 'fail');
            
            // Mensaje
            document.getElementById('score-message').textContent = aprobado ? '¡Excelente trabajo!' : 'Sigue estudiando';
            
            // Stats
            document.getElementById('stat-correct').textContent = correctas;
            document.getElementById('stat-incorrect').textContent = incorrectas;
            document.getElementById('stat-unanswered').textContent = sinResponder;
            
            // Stats por categoría
            const categorias = {};
            REACTIVOS.forEach((reactivo, index) => {
                const cat = reactivo.categoria;
                if (!categorias[cat]) categorias[cat] = { total: 0, correctas: 0 };
                categorias[cat].total++;
                if (estado.respuestas[index] === reactivo.correcta) {
                    categorias[cat].correctas++;
                }
            });
            
            const categoryContainer = document.getElementById('category-stats-container');
            categoryContainer.innerHTML = '';
            
            Object.entries(categorias).forEach(([categoria, stats]) => {
                const porcentaje = (stats.correctas / stats.total) * 100;
                categoryContainer.innerHTML += `
                    <div class="category-stat">
                        <div class="category-stat-header">
                            <span class="category-name">${categoria}</span>
                            <span class="category-score">${stats.correctas}/${stats.total}</span>
                        </div>
                        <div class="category-progress">
                            <div class="category-progress-fill" style="width: ${porcentaje}%;"></div>
                        </div>
                    </div>
                `;
            });
        }

        function revisarRespuestas() {
            document.getElementById('resultados-screen').classList.add('hidden');
            document.getElementById('examen-screen').classList.remove('hidden');
            estado.preguntaActual = 0;
            estado.mostrarJustificacion = true;
            mostrarReactivo();
            actualizarNavegacionCompleta();
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        function reiniciarExamen() {
            clearInterval(estado.intervaloTimer);
            estado = {
                preguntaActual: 0,
                respuestas: {},
                tiempoInicio: null,
                tiempoTranscurrido: 0,
                intervaloTimer: null,
                mostrarJustificacion: false,
                finalizado: false
            };
            
            document.getElementById('resultados-screen').classList.add('hidden');
            document.getElementById('examen-screen').classList.add('hidden');
            document.getElementById('inicio-screen').classList.remove('hidden');
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }
    </script>
</body>
</html>
