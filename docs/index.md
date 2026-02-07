---
title: Documentación API YOM
description: Documentación completa de la API de YOM para integración B2B
---

<style>
  .md-typeset h1, .md-content__inner h1 {
    font-weight: 700;
    margin-top: 0.5em;
    margin-bottom: 0.7em;
  }
  .hero-description {
    font-size: 1.2em;
    color: var(--md-default-fg-color--light);
    margin-bottom: 3em;
  }
  
  /* Nuevos estilos para las tarjetas inspirados en Reten */
  .grid-container {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
    gap: 24px;
    margin: 40px 0;
  }
  
  .feature-card {
    position: relative;
    display: block;
    text-decoration: none !important;
    color: var(--md-default-fg-color) !important;
    background-color: #f0e8ff;
    border: 1px solid rgba(107, 70, 193, 0.15);
    border-radius: 6px;
    box-shadow: 0 4px 8px rgba(107, 70, 193, 0.08);
    overflow: hidden;
    transition: all 0.2s ease-in-out;
  }
  
  .feature-card:hover {
    text-decoration: none !important;
    border-color: var(--md-primary-fg-color);
    transform: translateY(-5px);
    box-shadow: 0 8px 15px rgba(107, 70, 193, 0.15);
    background-color: #e6d9ff;
  }
  
  .feature-card::after {
    content: "";
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    z-index: 1;
  }
  
  .feature-card .feature-card-header,
  .feature-card .feature-card-content {
    position: relative;
    z-index: 2;
  }
  
  .feature-card-header {
    display: flex;
    align-items: center;
    padding: 16px;
    background-color: rgba(107, 70, 193, 0.05);
    border-bottom: 1px solid rgba(107, 70, 193, 0.1);
  }
  
  .feature-card-content {
    padding: 16px;
    background-color: #f0e8ff;
  }
  
  .feature-card-icon {
    margin-right: 8px;
    color: var(--md-primary-fg-color);
  }
  
  .feature-card-title {
    margin: 0;
    font-size: 1.1rem;
    font-weight: 600;
    color: var(--md-primary-fg-color);
  }
  
  .feature-card-description {
    margin-top: 8px;
    margin-bottom: 0;
    color: var(--md-default-fg-color--light);
    font-size: 0.9rem;
  }
  
  /* Los estilos para el modo oscuro ahora se manejan en el archivo CSS externo */
</style>

# ¡Bienvenido a la documentación de YOM!

<p class="hero-description">
Aquí puedes encontrar <strong>guías</strong>, <strong>recursos</strong> y <strong>referencias</strong> para integrarte con nuestros sistemas. ¡Descubre lo fácil que es empezar a trabajar con <strong>YOM</strong>!
</p>

## Empieza aquí

<div class="grid-container">
  <a href="guias-de-integracion/guias-de-integracion/" class="feature-card">
    <div class="feature-card-header">
      <div class="feature-card-icon">
        <span class="twemoji">
          <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path d="M19 3H5c-1.1 0-2 .9-2 2v14c0 1.1.9 2 2 2h14c1.1 0 2-.9 2-2V5c0-1.1-.9-2-2-2m0 16H5V5h14zm-2-9H7v-2h10zm-4 4H7v-2h6zm-6 4v-2h8v2z"/></svg>
        </span>
      </div>
      <h3 class="feature-card-title">Guías de Integración</h3>
    </div>
    <div class="feature-card-content">
      <p class="feature-card-description">Pasos detallados y requisitos para conectar tus sistemas con YOM.</p>
    </div>
  </a>
  <a href="configuraciones/" class="feature-card">
    <div class="feature-card-header">
      <div class="feature-card-icon">
        <span class="twemoji">
          <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path d="M12 15.5A3.5 3.5 0 0 1 8.5 12 3.5 3.5 0 0 1 12 8.5a3.5 3.5 0 0 1 3.5 3.5 3.5 3.5 0 0 1-3.5 3.5m7.43-2.53c.04-.32.07-.64.07-.97 0-.33-.03-.66-.07-.97l2.11-1.65c.19-.15.24-.42.12-.64l-2-3.46c-.12-.22-.39-.3-.61-.22l-2.49 1c-.52-.4-1.08-.73-1.69-.98l-.38-2.65A.488.488 0 0 0 14 2h-4c-.25 0-.46.18-.49.42l-.38 2.65c-.61.25-1.17.59-1.69.98l-2.49-1c-.23-.09-.49 0-.61.22l-2 3.46c-.13.22-.07.49.12.64L4.57 11c-.04.32-.07.65-.07.98s.03.66.07.97l-2.11 1.66c-.19.15-.24.42-.12.64l2 3.46c.12.22.39.3.61.22l2.49-1c.52.4 1.08.73 1.69.98l.38 2.65c.03.24.24.42.49.42h4c.25 0 .46-.18.49-.42l.38-2.65c.61-.25 1.17-.59 1.69-.98l2.49 1c.23.09.49 0 .61-.22l2-3.46c.12-.22.07-.49-.12-.64z"/></svg>
        </span>
      </div>
      <h3 class="feature-card-title">Configuraciones</h3>
    </div>
    <div class="feature-card-content">
      <p class="feature-card-description">Ajustes iniciales importantes para operar con YOM correctamente.</p>
    </div>
  </a>
</div>