# site-2-<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>Voz Segura | Colégio Visconde</title>

  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: Arial, Helvetica, sans-serif;
    }

    body {
      background: #fff5f8;
      color: #3d2630;
      line-height: 1.6;
    }

    header {
      background: linear-gradient(135deg, #731b49, #c94f7c);
      color: white;
      text-align: center;
      padding: 45px 20px;
    }

    header h1 {
      font-size: 42px;
    }

    header p {
      font-size: 18px;
      margin-top: 8px;
    }

    nav {
      background: white;
      padding: 15px;
      text-align: center;
      box-shadow: 0 2px 10px rgba(0,0,0,.08);
      position: sticky;
      top: 0;
      z-index: 20;
    }

    nav a {
      color: #8e2457;
      text-decoration: none;
      margin: 0 12px;
      font-weight: bold;
    }

    .container {
      max-width: 1100px;
      margin: auto;
      padding: 45px 20px;
    }

    .hero {
      text-align: center;
    }

    .hero h2 {
      color: #8e2457;
      font-size: 34px;
      margin-bottom: 15px;
    }

    .hero p {
      max-width: 750px;
      margin: auto;
      font-size: 18px;
    }

    .button {
      display: inline-block;
      margin-top: 25px;
      padding: 15px 28px;
      background: #8e2457;
      color: white;
      border-radius: 30px;
      text-decoration: none;
      font-weight: bold;
      border: none;
      cursor: pointer;
    }

    .button:hover {
      background: #65183f;
    }

    .emergency-area {
      background: #fff;
      border: 2px solid #e74c3c;
      border-radius: 20px;
      padding: 30px;
      margin-top: 35px;
      text-align: center;
      box-shadow: 0 5px 20px rgba(0,0,0,.08);
    }

    .emergency-area h2 {
      color: #c62828;
      margin-bottom: 10px;
    }

    .emergency-button {
      display: inline-block;
      background: #d62828;
      color: white;
      text-decoration: none;
      padding: 18px 35px;
      border-radius: 40px;
      font-size: 20px;
      font-weight: bold;
      margin-top: 18px;
      box-shadow: 0 4px 12px rgba(214,40,40,.3);
    }

    .emergency-button:hover {
      background: #a71919;
    }

    .secondary-button {
      display: inline-block;
      background: #8e2457;
      color: white;
      text-decoration: none;
      padding: 14px 25px;
      border-radius: 30px;
      font-weight: bold;
      margin: 10px;
    }

    section h2 {
      text-align: center;
      color: #8e2457;
      margin-bottom: 25px;
    }

    .cards {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 20px;
    }

    .card {
      background: white;
      padding: 25px;
      border-radius: 15px;
      box-shadow: 0 4px 15px rgba(0,0,0,.08);
    }

    .card h3 {
      color: #a52e61;
      margin-bottom: 10px;
    }

    /* MONITORAMENTO */

    .monitoramento {
      background: #241820;
      color: white;
      border-radius: 20px;
      padding: 30px;
      margin-top: 20px;
      box-shadow: 0 5px 20px rgba(0,0,0,.2);
    }

    .monitoramento h2 {
      color: #ff9fc0;
    }

    .status {
      display: flex;
      align-items: center;
      gap: 10px;
      background: #30242b;
      padding: 15px;
      border-radius: 10px;
      margin-bottom: 20px;
    }

    .bolinha {
      width: 14px;
      height: 14px;
      background: #35d07f;
      border-radius: 50%;
      box-shadow: 0 0 10px #35d07f;
    }

    .painel {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
      gap: 15px;
    }

    .painel-card {
      background: #30242b;
      padding: 20px;
      border-radius: 12px;
    }

    .painel-card span {
      display: block;
      font-size: 28px;
      font-weight: bold;
      color: #ff9fc0;
    }

    .aviso-monitoramento {
      background: #fff4d6;
      color: #5b4311;
      padding: 15px;
      border-radius: 10px;
      margin-top: 20px;
      font-size: 14px;
    }

    /* CHAT */

    .chat {
      background: white;
      border-radius: 18px;
      padding: 25px;
      max-width: 700px;
      margin: 30px auto;
      box-shadow: 0 5px 20px rgba(0,0,0,.1);
    }

    #mensagens {
      height: 300px;
      overflow-y: auto;
      border: 1px solid #ead3dc;
      border-radius: 10px;
      padding: 15px;
      background: #fffafd;
    }

    .mensagem {
      margin-bottom: 12px;
      padding: 10px 14px;
      border-radius: 12px;
      max-width: 85%;
    }

    .bot {
      background: #f3dce6;
    }

    .usuario {
      background: #8e2457;
      color: white;
      margin-left: auto;
    }

    .entrada {
      display: flex;
      gap: 10px;
      margin-top: 15px;
    }

    .entrada input {
      flex: 1;
      padding: 14px;
      border: 1px solid #d8b9c5;
      border-radius: 25px;
      outline: none;
    }

    .entrada button {
      border: none;
      border-radius: 25px;
      background: #8e2457;
      color: white;
      padding: 12px 22px;
      cursor: pointer;
      font-weight: bold;
    }

    .alerta {
      background: #fff0f0;
      border-left: 5px solid #c62828;
      padding: 20px;
      margin-top: 25px;
      border-radius: 8px;
    }

    footer {
      background: #3d2630;
      color: white;
      text-align: center;
      padding: 30px;
      margin-top: 40px;
    }

    footer strong {
      color: #ff9fc0;
    }

    /* BOTÃO FIXO */

    .botao-flutuante {
      position: fixed;
      right: 20px;
      bottom: 20px;
      z-index: 100;
      background: #d62828;
      color: white;
      border: none;
      padding: 17px 22px;
      border-radius: 50px;
      font-weight: bold;
      cursor: pointer;
      box-shadow: 0 5px 20px rgba(0,0,0,.3);
    }

    @media (max-width: 600px) {

      header h1 {
        font-size: 32px;
      }

      nav a {
        display: inline-block;
        margin: 5px;
      }

      .entrada {
        flex-direction: column;
      }

      .botao-flutuante {
        right: 10px;
        bottom: 10px;
      }
    }
  </style>
</head>

<body>

  <!-- CABEÇALHO -->

  <header>
    <h1>💜 Voz Segura</h1>
    <p>Prevenção, acolhimento e orientação</p>
    <p><strong>Colégio Visconde</strong></p>
  </header>

  <!-- MENU -->

  <nav>
    <a href="#inicio">Início</a>
    <a href="#prevencao">Prevenção</a>
    <a href="#assistente">Assistente</a>
    <a href="#monitoramento">Monitoramento</a>
    <a href="#emergencia">Emergência</a>
  </nav>

  <main>

    <!-- INÍCIO -->

    <section id="inicio" class="container hero">

      <h2>Você não precisa enfrentar isso sozinha.</h2>

      <p>
        O Voz Segura é um projeto do Colégio Visconde criado para
        promover informação, prevenção e acolhimento diante da
        violência contra a mulher.
      </p>

      <a href="#assistente" class="button">
        💬 Conversar com o assistente
      </a>

      <!-- ÁREA DE EMERGÊNCIA -->

      <div id="emergencia" class="emergency-area">

        <h2>🚨 Precisa de ajuda agora?</h2>

        <p>
          Se uma situação de violência estiver acontecendo neste momento
          e houver necessidade de intervenção policial imediata,
          entre em contato com a Polícia Militar.
        </p>

        <a class="emergency-button" href="tel:190">
          📞 CHAMAR POLÍCIA — 190
        </a>

        <br>

        <a class="secondary-button" href="tel:180">
          💜 LIGUE 180
        </a>

        <p style="margin-top:15px; font-size:13px;">
          O botão 190 abre o aplicativo de telefone do dispositivo.
        </p>

      </div>

    </section>


    <!-- PREVENÇÃO -->

    <section id="prevencao" class="container">

      <h2>🛡️ Prevenção</h2>

      <div class="cards">

        <div class="card">
          <h3>🤝 Acolhimento</h3>
          <p>
            Um espaço para conversar sobre situações difíceis
            sem julgamentos.
          </p>
        </div>

        <div class="card">
          <h3>🔎 Identifique sinais</h3>
          <p>
            Controle, ameaças, humilhações e agressões podem
            ser sinais de violência.
          </p>
        </div>

        <div class="card">
          <h3>🛡️ Segurança</h3>
          <p>
            Receba informações para reconhecer situações de risco
            e procurar ajuda.
          </p>
        </div>

        <div class="card">
          <h3>💜 Informação</h3>
          <p>
            Conhecer os direitos e os canais de apoio ajuda
            na prevenção da violência.
          </p>
        </div>

      </div>

    </section>


    <!-- ASSISTENTE -->

    <section id="assistente" class="container">

      <h2>💬 Assistente Voz Segura</h2>

      <div class="chat">

        <div id="mensagens">

          <div class="mensagem bot">
            Olá! 💜 Estou aqui para ouvir você com respeito
            e sem julgamentos. Como posso ajudar?
          </div>

        </div>

        <div class="entrada">

          <input
            type="text"
            id="entrada"
            placeholder="Digite sua mensagem..."
          >

          <button onclick="enviarMensagem()">
            Enviar
          </button>

        </div>

      </div>

      <div class="alerta">

        <strong>Importante:</strong>

        Este assistente é um protótipo educativo.
        Ele não substitui profissionais, policiais ou serviços
        especializados.

        Em uma emergência real, utilize os canais oficiais de ajuda.

      </div>

    </section>


    <!-- MONITORAMENTO POLICIAL -->

    <section id="monitoramento" class="container">

      <div class="monitoramento">

        <h2>👮 Monitoramento e Segurança</h2>

        <div class="status">

          <div class="bolinha"></div>

          <strong>
            Sistema de segurança demonstrativo ativo
          </strong>

        </div>

        <div class="painel">

          <div class="painel-card">

            <small>Status</small>

            <span>ATIVO</span>

            Sistema funcionando

          </div>

          <div class="painel-card">

            <small>Ocorrências</small>

            <span id="ocorrencias">03</span>

            Registros demonstrativos

          </div>

          <div class="painel-card">

            <small>Alertas</small>

            <span id="alertas">01</span>

            Alerta preventivo

          </div>

          <div class="painel-card">

            <small>Proteção</small>

            <span>24h</span>

            Informação e orientação

          </div>

        </div>

        <div class="aviso-monitoramento">

          ⚠️ <strong>Importante:</strong>
          este painel é apenas uma simulação para o projeto escolar.
          O site não possui conexão direta com a Polícia Militar,
          não acompanha viaturas e não realiza rastreamento policial
          em tempo real.

        </div>

      </div>

    </section>


    <!-- COMO FUNCIONA -->

    <section class="container">

      <h2>Como agir em uma situação de risco?</h2>

      <div class="cards">

        <div class="card">

          <h3>1️⃣ Procure um local seguro</h3>

          <p>
            Se for possível, afaste-se da situação de perigo
            e procure uma pessoa de confiança.
          </p>

        </div>

        <div class="card">

          <h3>2️⃣ Peça ajuda</h3>

          <p>
            Utilize os canais oficiais de emergência quando
            houver risco imediato.
          </p>

        </div>

        <div class="card">

          <h3>3️⃣ Converse com alguém</h3>

          <p>
            Familiares, amigos, professores e profissionais
            podem fazer parte da sua rede de apoio.
          </p>

        </div>

      </div>

    </section>


    <!-- SOBRE -->

    <section class="container">

      <h2>Sobre o projeto</h2>

      <div class="card">

        <p>
          O <strong>Voz Segura</strong> foi desenvolvido como
          projeto do <strong>Colégio Visconde</strong>.
        </p>

        <br>

        <p>
          O objetivo é incentivar a prevenção da violência
          contra a mulher por meio da informação, acolhimento
          e orientação segura.
        </p>

        <br>

        <p>
          <strong>Autora:</strong> Brenda
        </p>

        <p>
          <strong>Instituição:</strong> Colégio Visconde
        </p>

      </div>nigbu

    </section>

  </main>


  <!-- BOTÃO DE EMERGÊNCIA FIXO -->

  <button
    class="botao-flutuante"
    onclick="chamarEmergencia()"
  >
    🚨 EMERGÊNCIA
  </button>

nigbu
  <!-- RODAPÉ -->

  <footer>

    <p>
      <strong>Voz Segura</strong>
      — Colégio Visconde
    </p>

    <p>
      Projeto desenvolvido por Brenda 💜
    </p>

    <p style="margin-top:10px;">
      Informação • Prevenção • Acolhimento
    </p>

  </footer>
nigbu

  <script>

    /* ================================
       ASSISTENTE VIRTUAL
    ================================= */

    function enviarMensagem() {

      const entrada =
        document.getElementById("entrada");

      const mensagens =
        document.getElementById("mensagens");

      const texto =
        entrada.value.trim();

      if (texto === "") {
        return;
      }

      const mensagemUsuario =
        document.createElement("div");

      mensagemUsuario.className =
        "mensagem usuario";

      mensagemUsuario.textContent =
        texto;

      mensagens.appendChild(
        mensagemUsuario
      );

      entrada.value = "";

      setTimeout(function() {

        const resposta =
          document.createElement("div");

        resposta.className =
          "mensagem bot";

        const textoMinusculo =
          texto.toLowerCase();

        if (
          textoMinusculo.includes("perigo") ||
          textoMinusculo.includes("agressão") ||
          textoMinusculo.includes("ameaça") ||
          textoMinusculo.includes("emergência")
        ) {

          resposta.innerHTML =
            "💜 Sinto muito que você esteja passando por isso. " +
            "Se houver perigo imediato, procure um local seguro " +
            "e acione a emergência policial pelo <strong>190</strong>. " +
            "Você também pode buscar orientação pelo <strong>180</strong>.";

        } else if (
          textoMinusculo.includes("medo") ||
          textoMinusculo.includes("assustada")
        ) {

          resposta.textContent =
            "Se você está com medo, seus sentimentos são importantes. " +
            "Se puder, procure uma pessoa de confiança e vá para " +
            "um local onde se sinta segura. 💜";

        } else {

          resposta.textContent =
            "Obrigada por confiar em mim. 💜 " +
            "Você merece ser ouvida e respeitada. " +
            "Se quiser, pode contar um pouco mais sobre o que " +
            "está acontecendo.";

        }

        mensagens.appendChild(resposta);

        mensagens.scrollTop =
          mensagens.scrollHeight;

      }, 500);

      mensagens.scrollTop =
        mensagens.scrollHeight;
    }


    /* ENTER PARA ENVIAR */

    document
      .getElementById("entrada")
      .addEventListener("keypress", function(event) {

        if (event.key === "Enter") {
          enviarMensagem();
        }

      });


    /* ================================
       BOTÃO DE EMERGÊNCIA
    ================================= */

    function chamarEmergencia() {

      const confirmar =
        confirm(
          "🚨 EMERGÊNCIA\n\n" +
          "Você será direcionada para uma chamada " +
          "à Polícia Militar (190).\n\n" +
          "Deseja continuar?"
        );

      if (confirmar) {

        window.location.href =
          "tel:190";

      }

    }


    /* ================================
       SIMULAÇÃO DO PAINEL
    ================================= */

    let ocorrencias = 3;
    let alertas = 1;

    function atualizarPainel() {

      ocorrencias++;

      if (ocorrencias > 99) {
        ocorrencias = 3;
      }

      document.getElementById(
        "ocorrencias"
      ).textContent =
        String(ocorrencias).padStart(2, "0");

    }

    // Atualização apenas visual/demonstrativa.
    setInterval(
      atualizarPainel,
      15000
    );

  </script>

</body>
</html>