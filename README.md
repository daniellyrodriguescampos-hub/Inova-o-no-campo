# Inova-o-no-campo
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Inovação no Campo</title>
    <style>
        /* Reset e Configurações Gerais */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: #f4f7f5;
            color: #333;
            line-height: 1.6;
        }

        /* Cabeçalho / Menu */
        header {
            background-color: #1b4332;
            color: white;
            padding: 20px 10%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }

        header .logo {
            font-size: 24px;
            font-weight: bold;
            color: #52b788;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin-left: 20px;
            font-weight: 500;
            transition: color 0.3s;
        }

        nav a:hover {
            color: #52b788;
        }

        /* Seção Principal (Hero) */
        .hero {
            background: linear-gradient(rgba(27, 67, 50, 0.8), rgba(27, 67, 50, 0.8)), url('https://unsplash.com') no-repeat center center/cover;
            height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            color: white;
            padding: 0 20px;
            margin-top: 60px;
        }

        .hero h1 {
            font-size: 48px;
            margin-bottom: 20px;
            max-width: 800px;
        }

        .hero p {
            font-size: 20px;
            margin-bottom: 30px;
            max-width: 600px;
        }

        .btn {
            background-color: #52b788;
            color: #1b4332;
            padding: 12px 30px;
            text-decoration: none;
            font-weight: bold;
            border-radius: 5px;
            transition: background 0.3s, transform 0.2s;
        }

        .btn:hover {
            background-color: #74c69d;
            transform: scale(1.05);
        }

        /* Seção de Recursos (Inovações) */
        .features {
            padding: 80px 10%;
            text-align: center;
        }

        .features h2 {
            font-size: 36px;
            color: #1b4332;
            margin-bottom: 40px;
        }

        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 30px;
        }

        .card {
            background: white;
            padding: 30px;
            border-radius: 8px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.05);
            transition: transform 0.3s;
        }

        .card:hover {
            transform: translateY(-5px);
        }

        .card-icon {
            font-size: 40px;
            margin-bottom: 15px;
        }

        .card h3 {
            color: #2d6a4f;
            margin-bottom: 15px;
        }

        /* Rodapé */
        footer {
            background-color: #1b4332;
            color: white;
            text-align: center;
            padding: 20px;
            font-size: 14px;
        }
    </style>
</head>
<body>

    <!-- Menu Superior -->
    <header>
        <div class="logo">AgroInova</div>
        <nav>
            <a href="#inicio">Início</a>
            <a href="#tecnologias">Tecnologias</a>
            <a href="#contato">Contato</a>
        </nav>
    </header>

    <!-- Banner Principal -->
    <section class="hero" id="inicio">
        <h1>Inovação Tecnológica no Campo</h1>
        <p>Transformando o agronegócio com soluções inteligentes, inteligência artificial e sustentabilidade.</p>
        <a href="#tecnologias" class="btn">Conhecer Soluções</a>
    </section>

    <!-- Pilares de Inovação -->
    <section class="features" id="tecnologias">
        <h2>Nossas Tecnologias</h2>
        <div class="grid">
            <div class="card">
                <div class="card-icon">🚜</div>
                <h3>Automação e Robótica</h3>
                <p>Maquinários autônomos e drones que otimizam o plantio e a colheita em tempo real.</p>
            </div>
            <div class="card">
                <div class="card-icon">📊</div>
                <h3>Análise de Dados</h3>
                <p>Monitoramento climático e previsão de safra usando Big Data e sensores IoT.</p>
            </div>
            <div class="card">
                <div class="card-icon">🌱</div>
                <h3>Sustentabilidade</h3>
                <p>Técnicas inovadoras para reduzir o impacto ambiental e economizar recursos hídricos.</p>
            </div>
        </div>
    </section>

    <!-- Rodapé -->
    <footer>
        <p>&copy; 2026 AgroInova - Inovação no Campos. Todos os direitos reservados.</p>
    </footer>

</body>
</html>
