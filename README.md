<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>CV - Luis Gustavo Ponciano Moya</title>
<style>
  @page { size: A4; margin: 0; }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body {
    font-family: 'Segoe UI', Arial, sans-serif;
    color: #2b2b2b;
    background: #e9ecef;
  }
  .page {
    width: 210mm;
    min-height: 297mm;
    margin: 20px auto;
    display: grid;
    grid-template-columns: 68mm 1fr;
    background: white;
    box-shadow: 0 0 12px rgba(0,0,0,0.15);
  }
  /* SIDEBAR */
  .sidebar {
    background: #1f3a4d;
    color: #e8edf1;
    padding: 32px 22px;
  }
  .avatar {
    width: 110px;
    height: 110px;
    border-radius: 50%;
    display: block;
    margin: 0 auto 24px;
  }
  .sidebar h3 {
    font-size: 12px;
    letter-spacing: 1.5px;
    text-transform: uppercase;
    color: #7fb3d5;
    margin-bottom: 10px;
    margin-top: 26px;
    border-bottom: 1px solid #3d6b8a;
    padding-bottom: 6px;
  }
  .sidebar h3:first-of-type { margin-top: 0; }
  .sidebar p, .sidebar li {
    font-size: 12.5px;
    line-height: 1.6;
    color: #d4dde3;
  }
  .contact-item {
    display: flex;
    gap: 8px;
    margin-bottom: 8px;
    align-items: flex-start;
  }
  .contact-item .icon {
    flex-shrink: 0;
    width: 16px;
    text-align: center;
  }
  .datos p { margin-bottom: 6px; }
  .datos b { color: #ffffff; font-weight: 600; }
  .skill-tags {
    display: flex;
    flex-wrap: wrap;
    gap: 6px;
  }
  .skill-tag {
    background: #2d5670;
    color: #cfe3ee;
    font-size: 10.5px;
    padding: 3px 9px;
    border-radius: 10px;
  }
  .apt-list { list-style: none; }
  .apt-list li { margin-bottom: 5px; padding-left: 14px; position: relative; }
  .apt-list li::before { content: "\2013"; position: absolute; left: 0; color: #7fb3d5; }

  /* MAIN */
  .main { padding: 26px 38px; }
  .name-block { margin-bottom: 4px; }
  .name-block h1 {
    font-size: 27px;
    font-weight: 600;
    color: #1f3a4d;
    letter-spacing: 0.3px;
  }
  .name-block .role {
    font-size: 13px;
    color: #3d6b8a;
    font-weight: 500;
    letter-spacing: 0.5px;
    text-transform: uppercase;
    margin-top: 4px;
  }
  .divider {
    height: 3px;
    width: 46px;
    background: #3d6b8a;
    margin: 14px 0 18px;
  }
  .section { margin-bottom: 14px; }
  .section h2 {
    font-size: 13.5px;
    text-transform: uppercase;
    letter-spacing: 1px;
    color: #1f3a4d;
    margin-bottom: 8px;
    padding-bottom: 5px;
    border-bottom: 2px solid #eef1f3;
  }
  .section p {
    font-size: 12.3px;
    line-height: 1.55;
    color: #444;
    text-align: left;
  }
  .job {
    margin-bottom: 10px;
  }
  .job-header {
    display: flex;
    justify-content: space-between;
    align-items: baseline;
    margin-bottom: 4px;
  }
  .job-title { font-size: 13.5px; font-weight: 600; color: #222; }
  .job-date { font-size: 11.5px; color: #3d6b8a; font-weight: 500; white-space: nowrap; }
  .job ul { margin-left: 16px; margin-top: 3px; }
  .job li { font-size: 12px; color: #444; line-height: 1.45; margin-bottom: 2px; }
  .job ul ul { margin-top: 2px; margin-bottom: 2px; }
  .job ul ul li { font-size: 11.5px; color: #555; }

  .skills-grid { display: grid; grid-template-columns: 1fr; gap: 6px; }
  .skill-row { font-size: 12.3px; line-height: 1.45; }
  .skill-row b { color: #1f3a4d; }
</style>
</head>
<body>
<div class="page">

  <aside class="sidebar">
    <svg class="avatar" viewBox="0 0 110 110" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Foto de perfil (marcador)">
      <circle cx="55" cy="55" r="52" fill="#2d5670" stroke="#3d6b8a" stroke-width="3"/>
      <circle cx="55" cy="42" r="18" fill="#7fb3d5"/>
      <path d="M20 95 Q55 62 90 95 L90 108 L20 108 Z" fill="#7fb3d5"/>
    </svg>

    <h3>Contacto</h3>
    <div class="contact-item"><span class="icon">&#128222;</span><p>+52 552 314 8834</p></div>
    <div class="contact-item"><span class="icon">&#9993;</span><p>tavolgoficial@gmail.com</p></div>
    <div class="contact-item"><span class="icon">&#128187;</span><p>github.com/tavolg</p></div>
    <div class="contact-item"><span class="icon">&#128279;</span><p>linkedin.com/in/tu-usuario</p></div>

    <h3>Datos</h3>
    <div class="datos">
      <p><b>Título:</b> Ingeniería Informática</p>
    </div>

    <h3>Formación académica</h3>
    <p>Tecnológico de Estudios Superiores de Chalco<br><span style="color:#9db3c1; font-size:11.5px;">2022 &ndash; 2026 &middot; Titulado</span></p>

    <h3>Aptitudes</h3>
    <ul class="apt-list">
      <li>Responsabilidad</li>
      <li>Trabajo en equipo</li>
      <li>Honestidad</li>
      <li>Creatividad</li>
    </ul>

    <h3>Lenguajes y stack</h3>
    <div class="skill-tags">
      <span class="skill-tag">JavaScript</span>
      <span class="skill-tag">TypeScript</span>
      <span class="skill-tag">Python</span>
      <span class="skill-tag">React</span>
      <span class="skill-tag">Kotlin</span>
      <span class="skill-tag">Swift</span>
      <span class="skill-tag">MySQL</span>
    </div>
  </aside>

  <main class="main">
    <div class="name-block">
      <h1>Luis Gustavo Ponciano Moya</h1>
      <div class="role">Ingeniero informático &middot; Desarrollador full stack</div>
    </div>
    <div class="divider"></div>

    <section class="section">
      <h2>Perfil profesional</h2>
      <p>Desarrollador full stack e ingeniero informático titulado, especializado en el diseño y la optimización de aplicaciones web y móviles orientadas a operación, ventas y gestión de procesos. Domino React, ECMAScript y el consumo de APIs REST, con bases sólidas en arquitectura por componentes e integración de servicios. Desarrollo también en Kotlin para Android y Swift para iOS. Construyo soluciones escalables y mantenibles, optimizando interfaces y módulos funcionales alineados a objetivos de negocio.</p>
    </section>

    <section class="section">
      <h2>Experiencia laboral</h2>
      <div class="job">
        <div class="job-header">
          <span class="job-title">Full Stack Jr &mdash; Dixi Project</span>
          <span class="job-date">Feb 2025 &ndash; Mar 2026</span>
        </div>
        <ul>
          <li>Desarrollo de funcionalidades para marketplace y sistemas internos.</li>
          <li>Creación de aplicaciones móviles para iOS y Android.</li>
          <li>Participación en proyectos como:
            <ul>
              <li>App SR22: seguimiento fitness a socios (compras, planes de entrenamiento, Spinning, autenticación OAuth).</li>
              <li>M4TMX: sistema de registro de ciudadanos simpatizantes a un movimiento.</li>
            </ul>
          </li>
          <li>Soporte técnico y mejoras evolutivas sobre plataformas existentes.</li>
          <li>Implementación de páginas y módulos con Python, PHP, HTML5, CSS3 y MySQL.</li>
        </ul>
      </div>
    </section>

    <section class="section">
      <h2>Habilidades técnicas</h2>
      <div class="skills-grid">
        <div class="skill-row"><b>Lenguajes:</b> JavaScript, Python, TypeScript, HTML5, CSS3, Dart, Swift.</div>
        <div class="skill-row"><b>Frontend:</b> React, Vite, Tailwind CSS.</div>
        <div class="skill-row"><b>Consumo de APIs:</b> Axios, Redux, integración de APIs REST, manejo de errores, flujos de autenticación con token (OAuth).</div>
        <div class="skill-row"><b>Otros:</b> Git, Jira, Postman, Flutter, mantenimiento de módulos y trabajo colaborativo en equipos ágiles.</div>
      </div>
    </section>
  </main>

</div>
</body>
</html>
