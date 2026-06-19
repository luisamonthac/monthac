<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Monthac | FCE Pharma 2024</title>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Montserrat:wght@400;600;700;800&display=swap');

    * { margin: 0; padding: 0; box-sizing: border-box; }

    body {
      background-color: #f0f4f7;
      font-family: 'Montserrat', Arial, sans-serif;
    }

    .wrapper {
      max-width: 620px;
      margin: 0 auto;
      background-color: #ffffff;
    }

    /* ── HEADER ── */
    .header {
      background: linear-gradient(135deg, #ffffff 60%, #e8f6f5 100%);
      padding: 36px 40px 20px;
      border-top: 4px solid #00B8A9;
      position: relative;
      overflow: hidden;
    }

    .header-label {
      font-size: 9px;
      font-weight: 600;
      letter-spacing: 2px;
      color: #8fa8b2;
      text-transform: uppercase;
      margin-bottom: 8px;
    }

    .header-title {
      font-size: 58px;
      font-weight: 800;
      color: #00B8A9;
      letter-spacing: -1px;
      line-height: 1;
      position: relative;
    }

    /* Linhas de engenharia decorativas */
    .header-title::before {
      content: '';
      position: absolute;
      left: -40px;
      top: 50%;
      width: 30px;
      height: 1px;
      background: #00B8A9;
      opacity: 0.4;
    }

    .crosshair {
      display: inline-block;
      width: 14px;
      height: 14px;
      border: 1.5px solid #00B8A9;
      border-radius: 50%;
      position: relative;
      margin-left: 4px;
      vertical-align: middle;
      opacity: 0.5;
    }

    .header-subtitle {
      font-size: 20px;
      font-weight: 800;
      color: #1a2e3b;
      line-height: 1.3;
      margin-top: 16px;
      text-transform: uppercase;
      letter-spacing: 0.3px;
    }

    .header-tagline {
      font-size: 13px;
      font-weight: 400;
      color: #00B8A9;
      margin-top: 8px;
    }

    .header-tagline strong {
      font-weight: 700;
    }

    /* Decoração fundo técnico */
    .tech-lines {
      position: absolute;
      right: -10px;
      top: 0;
      width: 200px;
      height: 100%;
      opacity: 0.07;
      background-image:
        linear-gradient(#00B8A9 1px, transparent 1px),
        linear-gradient(90deg, #00B8A9 1px, transparent 1px);
      background-size: 20px 20px;
    }

    /* ── FEATURES ── */
    .features {
      background: #ffffff;
      padding: 28px 40px;
      border-bottom: 1px solid #e8eff3;
    }

    .feature-item {
      display: flex;
      align-items: flex-start;
      margin-bottom: 16px;
      gap: 14px;
    }

    .feature-item:last-child { margin-bottom: 0; }

    .feature-icon {
      width: 36px;
      height: 36px;
      border: 1.5px solid #00B8A9;
      border-radius: 8px;
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
      font-size: 16px;
      color: #00B8A9;
    }

    .feature-text {
      font-size: 13px;
      color: #3a4f5c;
      line-height: 1.5;
    }

    .feature-text strong {
      color: #1a2e3b;
      font-weight: 700;
    }

    /* ── DIVIDER ── */
    .divider {
      height: 3px;
      background: linear-gradient(90deg, #00B8A9, #1a3a5c, #00B8A9);
      opacity: 0.15;
    }

    /* ── PLACEHOLDER VENDEDORES ── */
    .photo-section {
      background: #f7fafb;
      padding: 32px 40px;
      text-align: center;
    }

    .photo-label {
      font-size: 10px;
      font-weight: 700;
      letter-spacing: 2px;
      color: #8fa8b2;
      text-transform: uppercase;
      margin-bottom: 14px;
    }

    .photo-placeholder {
      width: 100%;
      /* ✅ SUGESTÃO DE TAMANHO: 540px × 320px (proporção 16:9 adaptada) */
      height: 320px;
      background: #eaf4f3;
      border: 2.5px dashed #00B8A9;
      border-radius: 12px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 10px;
      color: #00B8A9;
    }

    .photo-placeholder-icon {
      font-size: 40px;
      opacity: 0.5;
    }

    .photo-placeholder-text {
      font-size: 13px;
      font-weight: 600;
      color: #00B8A9;
      opacity: 0.8;
    }

    .photo-placeholder-hint {
      font-size: 11px;
      color: #8fa8b2;
    }

    .photo-caption {
      font-size: 12px;
      color: #8fa8b2;
      margin-top: 12px;
      font-style: italic;
    }

    /* ── MENSAGEM PRINCIPAL ── */
    .message {
      background: #ffffff;
      padding: 32px 40px;
    }

    .message-intro {
      font-size: 13px;
      color: #3a4f5c;
      line-height: 1.7;
      margin-bottom: 20px;
    }

    .message-intro strong {
      color: #1a2e3b;
    }

    .highlight-box {
      background: linear-gradient(135deg, #e8f6f5, #f0f9f8);
      border-left: 4px solid #00B8A9;
      border-radius: 0 8px 8px 0;
      padding: 16px 20px;
      margin: 20px 0;
    }

    .highlight-box p {
      font-size: 14px;
      font-weight: 600;
      color: #1a2e3b;
      line-height: 1.5;
      font-style: italic;
    }

    /* ── CTA ── */
    .cta-section {
      text-align: center;
      padding: 10px 40px 32px;
    }

    .cta-btn {
      display: inline-block;
      background: linear-gradient(135deg, #00B8A9, #009d90);
      color: #ffffff !important;
      text-decoration: none;
      font-size: 13px;
      font-weight: 700;
      letter-spacing: 1px;
      text-transform: uppercase;
      padding: 14px 36px;
      border-radius: 30px;
      box-shadow: 0 4px 16px rgba(0,184,169,0.35);
    }

    /* ── INFO BAR (Stand / Datas) ── */
    .info-bar {
      background: #1a2e3b;
      padding: 20px 40px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 12px;
    }

    .info-item {
      display: flex;
      align-items: center;
      gap: 10px;
      color: #ffffff;
    }

    .info-icon {
      font-size: 20px;
      color: #00B8A9;
    }

    .info-text-label {
      font-size: 9px;
      font-weight: 600;
      letter-spacing: 1.5px;
      color: #8fa8b2;
      text-transform: uppercase;
    }

    .info-text-value {
      font-size: 14px;
      font-weight: 700;
      color: #ffffff;
    }

    .info-separator {
      width: 1px;
      height: 36px;
      background: rgba(255,255,255,0.15);
    }

    .fce-badge {
      display: flex;
      flex-direction: column;
      align-items: flex-end;
    }

    .fce-name {
      font-size: 15px;
      font-weight: 800;
      color: #00B8A9;
      letter-spacing: 1px;
    }

    .fce-sub {
      font-size: 8px;
      color: #8fa8b2;
      letter-spacing: 1px;
      text-transform: uppercase;
    }

    /* ── FOOTER ── */
    .footer {
      background: #0f1e28;
      padding: 28px 40px;
      text-align: center;
    }

    .footer-logo {
      font-size: 26px;
      font-weight: 900;
      color: #00B8A9;
      letter-spacing: 2px;
      margin-bottom: 6px;
    }

    .footer-tagline {
      font-size: 10px;
      color: #8fa8b2;
      letter-spacing: 2px;
      text-transform: uppercase;
      margin-bottom: 20px;
    }

    .footer-links {
      margin-bottom: 16px;
    }

    .footer-links a {
      color: #8fa8b2;
      text-decoration: none;
      font-size: 11px;
      margin: 0 10px;
    }

    .footer-copy {
      font-size: 10px;
      color: #3a4f5c;
    }
  </style>
</head>
<body>

<div class="wrapper">

  <!-- ══ HEADER ══ -->
  <div class="header">
    <div class="tech-lines"></div>
    <div class="header-label">Engenharia para Ambientes Críticos</div>
    <div class="header-title">INOVAÇÃO</div>
    <div class="header-subtitle">
      Inovação que vive onde não<br>há margem para erro.
    </div>
    <div class="header-tagline">Um novo momento para a <strong>Monthac</strong></div>
  </div>

  <!-- ══ FEATURES ══ -->
  <div class="features">
    <div class="feature-item">
      <div class="feature-icon">✔</div>
      <div class="feature-text">
        Da concepção à execução — <strong>tudo sob controle.</strong>
      </div>
    </div>
    <div class="feature-item">
      <div class="feature-icon">⚙</div>
      <div class="feature-text">
        <strong>Fabricação própria.</strong> Tecnologia de ponta.
      </div>
    </div>
    <div class="feature-item">
      <div class="feature-icon">🤝</div>
      <div class="feature-text">
        <strong>16 anos</strong> construindo cuidado.
      </div>
    </div>
  </div>

  <div class="divider"></div>

  <!-- ══ PLACEHOLDER FOTO DOS VENDEDORES ══ -->
  <div class="photo-section">
    <div class="photo-label">📸 Nossa equipe na FCE Pharma</div>

    <!--
      ✅ PLACEHOLDER — SUBSTITUIR PELA FOTO DOS VENDEDORES
      Tamanho recomendado: 540 × 320 px (mínimo), formato JPG ou PNG
      Posição: centralizada, ocupando toda a largura do bloco
    -->
    <div class="photo-placeholder">
      <div class="photo-placeholder-icon">📷</div>
      <div class="photo-placeholder-text">[ INSERIR FOTO DOS VENDEDORES ]</div>
      <div class="photo-placeholder-hint">Tamanho recomendado: 540 × 320 px · JPG ou PNG</div>
    </div>

    <div class="photo-caption">
      Nossa equipe no Stand J127 — FCE Pharma 2024 · São Paulo
    </div>
  </div>

  <div class="divider"></div>

  <!-- ══ MENSAGEM ══ -->
  <div class="message">
    <p class="message-intro">
      A <strong>FCE Pharma 2024</strong> foi mais do que uma feira — foi a confirmação
      de que ambientes críticos exigem parceiros que dominam cada detalhe, do projeto
      à entrega. Foram três dias de conexões, tecnologia e propósito.
    </p>

    <div class="highlight-box">
      <p>
        "Engenharia que transforma confiança em estrutura —<br>
        porque onde a margem para erro é zero, a excelência é obrigatória."
      </p>
    </div>

    <p class="message-intro">
      Obrigado a todos que nos visitaram no <strong>Stand J127</strong>.
      O diálogo começa na feira, mas a parceria é construída todos os dias.
      Estamos prontos para o próximo passo. <strong>Você também?</strong>
    </p>
  </div>

  <!-- ══ CTA ══ -->
  <div class="cta-section">
    <a href="#" class="cta-btn">Fale com um especialista Monthac →</a>
  </div>

  <!-- ══ INFO BAR ══ -->
  <div class="info-bar">
    <div class="info-item">
      <div class="info-icon">📅</div>
      <div>
        <div class="info-text-label">Período</div>
        <div class="info-text-value">01 a 03 de Junho</div>
      </div>
    </div>
    <div class="info-separator"></div>
    <div class="info-item">
      <div class="info-icon">📍</div>
      <div>
        <div class="info-text-label">Localização</div>
        <div class="info-text-value">Stand J127</div>
      </div>
    </div>
    <div class="info-separator"></div>
    <div class="fce-badge">
      <div class="fce-name">FCEPharma</div>
      <div class="fce-sub">A maior feira farmacêutica da América Latina</div>
    </div>
  </div>

  <!-- ══ FOOTER ══ -->
  <div class="footer">
    <div class="footer-logo">MONTHAC</div>
    <div class="footer-tagline">Ambientes que cuidam</div>
    <div class="footer-links">
      <a href="#">Site</a>
      <a href="#">LinkedIn</a>
      <a href="#">Instagram</a>
      <a href="#">Contato</a>
    </div>
    <div class="footer-copy">
      © 2024 Monthac Engenharia · Todos os direitos reservados<br>
      <a href="#" style="color:#3a4f5c; font-size:10px;">Descadastrar</a>
    </div>
  </div>

</div>
</body>
</html>
