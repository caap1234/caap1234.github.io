---
layout: tool
title: "Tools Investigator Suite"
category: "SecOps / Incident Response"
language: "Python, cPanel, DirectAdmin, Windows"
description: "Suite integral y generador interactivo de comandos One-Liner para peritaje forense e investigación de incidentes de abuso en servidores cPanel, DirectAdmin y Windows Server."
usage_summary: "10 módulos forenses (Exim, Domlogs, Webshells, Logins, Colector, DNS, Correlador, Windows IIS, Salud, Cambios DNS/Subdominios) ejecutables directamente en memoria sin clonar repositorios."
generator_url: "/tools/investigator/"
custom_button_text: "Abrir Generador de Comandos One-Liner"
---

<div class="content-body">
  <div class="card-tag-row" style="margin-bottom: 1.25rem;">
    <span class="badge badge-secops"><i class="fab fa-python"></i> Python 2.7 / 3.6+</span>
    <span class="badge badge-tech"><i class="fas fa-server"></i> cPanel / WHM</span>
    <span class="badge badge-secops"><i class="fas fa-network-wired"></i> DirectAdmin</span>
    <span class="badge badge-tech"><i class="fab fa-windows"></i> Windows Server</span>
    <span class="badge badge-secops"><i class="fas fa-file-invoice"></i> Formato IRIS</span>
    <span class="badge badge-tech"><i class="fas fa-bolt"></i> Zero Dependencies</span>
  </div>
  <h2><i class="fas fa-layer-group"></i> Módulos Forenses Incluidos</h2>
    <p>
      La suite <strong>Tools Investigator</strong> fue concebida para que analistas de SecOps y soporte avanzado puedan auditar servidores en tiempo real sin requerir instalaciones pesadas ni clonar repositorios completos en los servidores de los clientes.
    </p>

    <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 1rem; margin: 1.5rem 0;">
      <div class="card" style="padding: 1.25rem;">
        <h3 style="font-size: 1.05rem; margin-top: 0; color: var(--autumn-orange);"><i class="fas fa-envelope"></i> 01. Abuse Mail Investigator</h3>
        <p style="font-size: 0.85rem; color: var(--text-dim); margin-bottom: 0;">
          Exim y Dovecot saliente. Rastreo de Webmail (127.0.0.1) extrayendo IP real vía <code>X-Forwarded-For</code>.
        </p>
      </div>

      <div class="card" style="padding: 1.25rem;">
        <h3 style="font-size: 1.05rem; margin-top: 0; color: var(--autumn-orange);"><i class="fas fa-globe"></i> 02. Web Access Investigator</h3>
        <p style="font-size: 0.85rem; color: var(--text-dim); margin-bottom: 0;">
          Domlogs Apache/Nginx, peticiones POST, detección de webshells y reconstrucción de accesos antes/después.
        </p>
      </div>

      <div class="card" style="padding: 1.25rem;">
        <h3 style="font-size: 1.05rem; margin-top: 0; color: var(--autumn-orange);"><i class="fas fa-file-code"></i> 03. Malware & File Investigator</h3>
        <p style="font-size: 0.85rem; color: var(--text-dim); margin-bottom: 0;">
          Archivos recientes, permisos 777, hashes MD5/SHA256 y detección de persistencia en crontabs y llaves SSH.
        </p>
      </div>

      <div class="card" style="padding: 1.25rem;">
        <h3 style="font-size: 1.05rem; margin-top: 0; color: var(--autumn-orange);"><i class="fas fa-user-shield"></i> 04. Account Access Investigator</h3>
        <p style="font-size: 0.85rem; color: var(--text-dim); margin-bottom: 0;">
          Correlación de <code>login_log</code>, <code>session_log</code>, <code>access_log</code> y SSH: sesiones SSO, <code>possessed</code>, <code>path=form</code>, API, root/reseller y XFF.
        </p>
      </div>

      <div class="card" style="padding: 1.25rem;">
        <h3 style="font-size: 1.05rem; margin-top: 0; color: var(--autumn-orange);"><i class="fas fa-briefcase"></i> 05. Abuse Evidence Collector</h3>
        <p style="font-size: 0.85rem; color: var(--text-dim); margin-bottom: 0;">
          Consolidación estructurada de evidencia técnica y fragmentos de logs lista para pegar en el sistema IRIS.
        </p>
      </div>

      <div class="card" style="padding: 1.25rem;">
        <h3 style="font-size: 1.05rem; margin-top: 0; color: var(--autumn-orange);"><i class="fas fa-network-wired"></i> 06. DNS & Domain Investigator</h3>
        <p style="font-size: 0.85rem; color: var(--text-dim); margin-bottom: 0;">
          Resolución DNS (A, MX, SPF, DMARC), detección de proveedores CDN y validación de apuntamiento local vs externo.
        </p>
      </div>

      <div class="card" style="padding: 1.25rem;">
        <h3 style="font-size: 1.05rem; margin-top: 0; color: var(--autumn-orange);"><i class="fas fa-stream"></i> 07. Suspicious Activity Correlator</h3>
        <p style="font-size: 0.85rem; color: var(--text-dim); margin-bottom: 0;">
          Timeline unificado: Cruza IP, usuario, logs web, envíos de correo y archivos modificados cronológicamente.
        </p>
      </div>

      <div class="card" style="padding: 1.25rem;">
        <h3 style="font-size: 1.05rem; margin-top: 0; color: var(--autumn-orange);"><i class="fab fa-windows"></i> 08. Windows Server Investigator</h3>
        <p style="font-size: 0.85rem; color: var(--text-dim); margin-bottom: 0;">
          Logs IIS W3C, Eventos Windows 4624/4625, inicios RDP, tareas programadas y auditoría de servicios en Windows.
        </p>
      </div>

      <div class="card" style="padding: 1.25rem;">
        <h3 style="font-size: 1.05rem; margin-top: 0; color: var(--autumn-orange);"><i class="fas fa-heartbeat"></i> 09. Service Health Check</h3>
        <p style="font-size: 0.85rem; color: var(--text-dim); margin-bottom: 0;">
          Detección de procesos anómalos, crypto-miners en /tmp, saturación de inodos y conexiones directas al puerto 25.
        </p>
      </div>

      <div class="card" style="padding: 1.25rem;">
        <h3 style="font-size: 1.05rem; margin-top: 0; color: var(--autumn-orange);"><i class="fas fa-history"></i> 10. DNS & Subdomain Changes</h3>
        <p style="font-size: 0.85rem; color: var(--text-dim); margin-bottom: 0;">
          Auditoría cronológica de cambios DNS confirmados vs consultas/redirecciones, subdominios, <code>X-Forwarded-For</code> y <code>.lastlogin</code>.
        </p>
      </div>
    </div>

    <h2><i class="fas fa-terminal"></i> Lanzador Rápido Todo-en-Uno (Runner)</h2>
    <p>Para abrir el menú interactivo directamente en cualquier servidor remoto:</p>
    <div class="cmd-box" style="margin: 1rem 0;">
      <span class="cmd-text">python3 &lt;(wget -qO- https://raw.githubusercontent.com/caap1234/Chamba/main/investigators/run_investigator.py)</span>
    </div>
</div>

