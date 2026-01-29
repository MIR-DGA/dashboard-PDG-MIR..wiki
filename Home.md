<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <title>Painel PGD – MIR</title>

  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    * {
      box-sizing: border-box;
      font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
    }

    body {
      margin: 0;
      background: linear-gradient(135deg, #0f2027, #203a43, #2c5364);
      color: #333;
    }

    header {
      padding: 30px 40px;
      color: #fff;
    }

    header h1 {
      margin: 0;
      font-size: 28px;
      font-weight: 600;
    }

    header p {
      margin-top: 10px;
      max-width: 900px;
      font-size: 15px;
      line-height: 1.6;
      opacity: 0.9;
    }

    main {
      padding: 20px 40px 40px;
    }

    .card {
      background: #ffffff;
      border-radius: 12px;
      padding: 15px;
      box-shadow: 0 10px 30px rgba(0,0,0,0.25);
    }

    .iframe-container {
      position: relative;
      width: 100%;
      padding-bottom: 56.25%; /* 16:9 */
      height: 0;
      overflow: hidden;
      border-radius: 10px;
    }

    .iframe-container iframe {
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      border: none;
    }

    footer {
      text-align: center;
      padding: 15px;
      color: #ccc;
      font-size: 13px;
    }

    @media (max-width: 768px) {
      header, main {
        padding: 20px;
      }

      header h1 {
        font-size: 22px;
      }
    }
  </style>
</head>

<body>

  <header>
    <h1>Painel de Acompanhamento – PGD</h1>
    <p>
      O Programa de Gestão e Desempenho (PGD) fundamenta-se na definição prévia
      de metas, atividades e entregas, com critérios objetivos de mensuração,
      promovendo transparência, controle e avaliação do desempenho individual
      e das unidades organizacionais.
    </p>
  </header>

  <main>
    <div class="card">
      <div class="iframe-container">
        <iframe 
          title="Relatório - Planos -Trabalho PGD MIR. Final"
          src="https://app.powerbi.com/view?r=eyJrIjoiMTM4MDE0YmItNmUwOS00N2YwLWJmYzYtOTg3YjFkNGU0NDJjIiwidCI6ImZiYTViMTc4LTNhZjEtNDQyMC05NjZiLWJmNTE2M2U2YjFkYSJ9"
          allowfullscreen="true">
        </iframe>
      </div>
    </div>
  </main>

  <footer>
    © 2026 – Painel PGD | MIR
  </footer>

</body>
</html>

