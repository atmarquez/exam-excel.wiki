<!-- =========================
     HEADER – Exam‑Excel
     ========================= -->

<style>
/* Header layout */
.header {
  position: fixed;
  top: 0;
  left: 220px;              /* ancho del sidebar */
  right: 0;
  height: 56px;
  background: #020617;
  border-bottom: 1px solid #1e293b;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 1.5rem;
  box-sizing: border-box;
  z-index: 1000;
}

/* Header left section */
.header-left {
  display: flex;
  align-items: center;
  gap: 0.75rem;
}

.logo {
  font-weight: bold;
  font-size: 1.15rem;
  letter-spacing: 0.03em;
}

.logo-x {
  color: #00a3ff; /* Azul Excel */
}

.logo-rest {
  color: #16a34a; /* Verde Excel */
}

.header-title {
  font-size: 1.05rem;
  color: #e5e7eb;
}

/* Header right section */
.header-right {
  display: flex;
  align-items: center;
  gap: 1.2rem;
  font-size: 0.92rem;
}

.header-version {
  color: #9ca3af;
}

.header-link {
  color: #93c5fd;
  text-decoration: none;
  font-weight: 500;
}

.header-link:hover {
  text-decoration: underline;
}

/* Ajuste del contenido principal */
section {
  margin-left: 240px;
  padding-top: 3.8rem;
}
</style>

<header class="header">
  <div class="header-left">
    <span class="logo">
      <span class="logo-x">X</span><span class="logo-rest">EXCEL</span>
    </span>
    <span class="header-title">Exam‑Excel</span>
  </div>

  <div class="header-right">
    <span class="header-version">v1.0.0</span>
    <a class="header-link"
       href="https://github.com/atmarquez/exam-excel"
       target="_blank"
       rel="noopener noreferrer">
      GitHub
    </a>
  </div>
</header>