<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Metrologia: A Ciência que Molda o Mundo</title>
    <style>
        /* Estilos gerais */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background-color: #f5f5f5;
            color: #333;
            line-height: 1.6;
        }
        
        .container {
            width: 90%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
        }
        
        /* Cabeçalho */
        header {
            background: linear-gradient(135deg, #1a5276, #2e86c1);
            color: white;
            padding: 1rem 0;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }
        
        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .logo {
            display: flex;
            align-items: center;
        }
        
        .logo img {
            height: 50px;
            margin-right: 15px;
        }
        
        .logo h1 {
            font-size: 1.5rem;
        }
        
        /* Navegação */
        nav ul {
            display: flex;
            list-style: none;
        }
        
        nav ul li {
            margin-left: 20px;
        }
        
        nav ul li a {
            color: white;
            text-decoration: none;
            font-weight: 500;
            transition: color 0.3s;
        }
        
        nav ul li a:hover {
            color: #aed6f1;
        }
        
        /* Seção Hero */
        .hero {
            background: url('https://via.placeholder.com/1200x600') no-repeat center center/cover;
            height: 60vh;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            color: white;
            position: relative;
        }
        
        .hero::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.5);
        }
        
        .hero-content {
            position: relative;
            z-index: 1;
            max-width: 800px;
        }
        
        .hero h2 {
            font-size: 2.5rem;
            margin-bottom: 20px;
        }
        
        .hero p {
            font-size: 1.2rem;
            margin-bottom: 30px;
        }
        
        .cta-button {
            display: inline-block;
            background-color: #2e86c1;
            color: white;
            padding: 12px 30px;
            border-radius: 5px;
            text-decoration: none;
            font-weight: bold;
            transition: background-color 0.3s;
        }
        
        .cta-button:hover {
            background-color: #1a5276;
        }
        
        /* Seções de conteúdo */
        section {
            padding: 60px 0;
        }
        
        .section-title {
            text-align: center;
            margin-bottom: 40px;
            color: #1a5276;
        }
        
        .cards {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
        }
        
        .card {
            background: white;
            border-radius: 8px;
            padding: 25px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            transition: transform 0.3s;
        }
        
        .card:hover {
            transform: translateY(-5px);
        }
        
        .card h3 {
            color: #2e86c1;
            margin-bottom: 15px;
        }
        
        .card-icon {
            font-size: 2.5rem;
            color: #2e86c1;
            margin-bottom: 15px;
        }
        
        /* Seção sobre metrologia */
        .metrology-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 40px;
            align-items: center;
        }
        
        .metrology-image {
            width: 100%;
            border-radius: 8px;
            overflow: hidden;
        }
        
        .metrology-image img {
            width: 100%;
            height: auto;
            display: block;
        }
        
        /* Seção de carreira */
        .career-highlights {
            background-color: #eaf2f8;
            padding: 40px;
            border-radius: 8px;
            margin-top: 30px;
        }
        
        /* Seção de quiz */
        .quiz-container {
            background: white;
            border-radius: 8px;
            padding: 30px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            max-width: 800px;
            margin: 0 auto;
        }
        
        .quiz-question {
            margin-bottom: 20px;
        }
        
        .quiz-options {
            margin-bottom: 20px;
        }
        
        .quiz-option {
            margin-bottom: 10px;
        }
        
        .quiz-button {
            background-color: #2e86c1;
            color: white;
            border: none;
            padding: 10px 20px;
            border-radius: 5px;
            cursor: pointer;
            font-weight: bold;
        }
        
        .quiz-result {
            margin-top: 20px;
            padding: 15px;
            border-radius: 5px;
            display: none;
        }
        
        /* Rodapé */
        footer {
            background-color: #1a5276;
            color: white;
            padding: 40px 0 20px;
        }
        
        .footer-content {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 30px;
            margin-bottom: 30px;
        }
        
        .footer-section h3 {
            margin-bottom: 20px;
            font-size: 1.2rem;
        }
        
        .footer-section ul {
            list-style: none;
        }
        
        .footer-section ul li {
            margin-bottom: 10px;
        }
        
        .footer-section a {
            color: #aed6f1;
            text-decoration: none;
        }
        
        .footer-section a:hover {
            text-decoration: underline;
        }
        
        .copyright {
            text-align: center;
            padding-top: 20px;
            border-top: 1px solid #2e86c1;
        }
        
        /* Responsividade */
        @media (max-width: 768px) {
            .header-content {
                flex-direction: column;
                text-align: center;
            }
            
            nav ul {
                margin-top: 15px;
                justify-content: center;
            }
            
            .hero h2 {
                font-size: 2rem;
            }
            
            .metrology-content {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <!-- Cabeçalho -->
    <header>
        <div class="container header-content">
            <div class="logo">
                <!-- Inserir logo da universidade aqui -->
                <h1>Metrologia em Foco</h1>
            </div>
            <nav>
                <ul>
                    <li><a href="#sobre">Sobre</a></li>
                    <li><a href="#importancia">Importância</a></li>
                    <li><a href="#carreira">Carreira</a></li>
                    <li><a href="#quiz">Teste seu conhecimento</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <!-- Seção Hero -->
    <section class="hero">
        <div class="container hero-content">
            <h2>Metrologia: A Ciência que Molda o Mundo</h2>
            <p>Descubra como a ciência das medições impacta sua vida diária e oferece oportunidades profissionais fascinantes.</p>
            <a href="#sobre" class="cta-button">Saiba Mais</a>
        </div>
    </section>

    <!-- Seção Sobre -->
    <section id="sobre">
        <div class="container">
            <h2 class="section-title">O que é Metrologia?</h2>
            <div class="metrology-content">
                <div class="metrology-text">
                    <p>A metrologia é a ciência das medições, abrangendo todos os aspectos teóricos e práticos que asseguram a precisão e a confiabilidade das medições em todas as áreas da sociedade.</p>
                    <p>Ela está presente em nosso cotidiano, desde a medição da temperatura do ar condicionado até a calibração de instrumentos médicos que salvam vidas.</p>
                    <p>Através de conceitos como calibração e rastreabilidade, a metrologia garante que os produtos que consumimos tenham qualidade e que os serviços que utilizamos sejam confiáveis.</p>
                </div>
                <div class="metrology-image">
                    <!-- Imagem ilustrativa sobre metrologia -->
                    <img src="https://via.placeholder.com/500x300" alt="Instrumentos de medição">
                </div>
            </div>
        </div>
    </section>

    <!-- Seção Importância -->
    <section id="importancia" style="background-color: #eaf2f8;">
        <div class="container">
            <h2 class="section-title">Por que a Metrologia é Importante?</h2>
            <div class="cards">
                <div class="card">
                    <div class="card-icon">⚖️</div>
                    <h3>Qualidade dos Produtos</h3>
                    <p>Garante que os produtos que consumimos atendam aos padrões de qualidade e segurança estabelecidos.</p>
                </div>
                <div class="card">
                    <div class="card-icon">🏭</div>
                    <h3>Inovação Industrial</h3>
                    <p>É fundamental para o desenvolvimento de novas tecnologias e processos industriais mais eficientes.</p>
                </div>
                <div class="card">
                    <div class="card-icon">🌍</div>
                    <h3>Sustentabilidade</h3>
                    <p>Ajuda a reduzir desperdícios através de medições precisas, contribuindo para um consumo mais responsável.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Seção Carreira -->
    <section id="carreira">
        <div class="container">
            <h2 class="section-title">Carreira em Metrologia</h2>
            <p>A metrologia oferece diversas oportunidades profissionais em setores como indústria, saúde, meio ambiente e pesquisa. Profissionais da área são altamente valorizados e essenciais para o progresso tecnológico.</p>
            
            <div class="career-highlights">
                <h3>Oportunidades Profissionais</h3>
                <ul>
                    <li>Metrologista industrial</li>
                    <li>Especialista em calibração</li>
                    <li>Consultor em qualidade</li>
                    <li>Pesquisador em instituições científicas</li>
                    <li>Auditor de sistemas de medição</li>
                </ul>
                
                <h3 style="margin-top: 20px;">Vantagens da Carreira</h3>
                <ul>
                    <li>Área em crescimento com alta demanda</li>
                    <li>Salários competitivos</li>
                    <li>Oportunidades em diversos setores</li>
                    <li>Contribuição direta para inovação e qualidade</li>
                </ul>
            </div>
        </div>
    </section>

    <!-- Seção Quiz -->
    <section id="quiz" style="background-color: #f8f9fa;">
        <div class="container">
            <h2 class="section-title">Teste seu Conhecimento</h2>
            <div class="quiz-container">
                <div class="quiz-question">
                    <h3>O que é calibração na metrologia?</h3>
                </div>
                <div class="quiz-options">
                    <div class="quiz-option">
                        <input type="radio" id="option1" name="quiz" value="1">
                        <label for="option1">Ajustar um instrumento para que ele mostre valores corretos</label>
                    </div>
                    <div class="quiz-option">
                        <input type="radio" id="option2" name="quiz" value="2">
                        <label for="option2">Comparar um instrumento com um padrão conhecido para verificar sua precisão</label>
                    </div>
                    <div class="quiz-option">
                        <input type="radio" id="option3" name="quiz" value="3">
                        <label for="option3">Limpar e manter instrumentos de medição</label>
                    </div>
                </div>
                <button class="quiz-button" onclick="checkAnswer()">Verificar Resposta</button>
                <div class="quiz-result" id="quiz-result"></div>
            </div>
        </div>
    </section>

    <!-- Rodapé -->
    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="footer-section">
                    <h3>Projeto de Extensão</h3>
                    <p>Universidade Estácio - Campus Manaus</p>
                    <p>Cursos de Engenharia Mecânica e áreas afins</p>
                </div>
                <div class="footer-section">
                    <h3>Contato</h3>
                    <ul>
                        <li>Email: projeto.metrologia@estacio.br</li>
                        <li>Telefone: (92) XXXX-XXXX</li>
                    </ul>
                </div>
                <div class="footer-section">
                    <h3>Links Úteis</h3>
                    <ul>
                        <li><a href="#">Inmetro</a></li>
                        <li><a href="#">Sistema Brasileiro de Metrologia</a></li>
                        <li><a href="#">Oportunidades na área</a></li>
                    </ul>
                </div>
            </div>
            <div class="copyright">
                <p>&copy; 2023 Projeto de Extensão em Metrologia - Universidade Estácio. Todos os direitos reservados.</p>
            </div>
        </div>
    </footer>

    <script>
        // Função para verificar resposta do quiz
        function checkAnswer() {
            const selectedOption = document.querySelector('input[name="quiz"]:checked');
            const resultDiv = document.getElementById('quiz-result');
            
            if (!selectedOption) {
                resultDiv.textContent = "Por favor, selecione uma opção.";
                resultDiv.style.display = 'block';
                resultDiv.style.backgroundColor = '#fff3cd';
                resultDiv.style.color = '#856404';
                return;
            }
            
            if (selectedOption.value === '2') {
                resultDiv.innerHTML = "<strong>Resposta Correta!</strong> A calibração é o processo de comparar um instrumento de medição com um padrão conhecido para verificar e documentar sua precisão.";
                resultDiv.style.display = 'block';
                resultDiv.style.backgroundColor = '#d4edda';
                resultDiv.style.color = '#155724';
            } else {
                resultDiv.innerHTML = "<strong>Resposta Incorreta.</strong> A calibração é o processo de comparar um instrumento de medição com um padrão conhecido para verificar e documentar sua precisão.";
                resultDiv.style.display = 'block';
                resultDiv.style.backgroundColor = '#f8d7da';
                resultDiv.style.color = '#721c24';
            }
        }
        
        // Contador de visitas (simulado para demonstração)
        window.onload = function() {
            // Em um cenário real, isso seria feito no servidor
            console.log('Página carregada - visita registrada');
        };
    </script>
</body>
</html>
