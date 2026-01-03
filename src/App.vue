<script setup>
</script>

<template>
  <div class="app">
    
    <!-- CONTEÚDO -->
    <main class="main">
      <section class="hero">
        <h1 class="logo">CONECTA</h1>
        <p>🔨 Em construção</p>
        <h2 class="title">🌉 A ponte entre estudantes e oportunidades</h2>

        <p class="question">
          Já quis fazer a diferença na sua escola mas não soube por onde começar?
        </p>

        <p class="text">
          Nós também já passamos por isso — e foi exatamente assim que o Conecta começou.
        </p>

        <p class="text">
          Por isso estamos criando um <strong>caminho claro com passos simples</strong> para quem quer:
        </p>

        <ul class="list">
          <li>✅ Causar impacto em sua comunidade</li>
          <li>✅ Criar projetos que fazem sentido</li>
          <li>✅ Se conectar com oportunidades e orientação</li>
        </ul>

        <div class="cta">
          <p class="cta-text"><strong>Estamos reunindo os primeiros estudantes que querem criar impacto de verdade.</strong></p>

          <div class="form">
            <input
              type="email"
              placeholder="Seu melhor email"
              class="input"
            />
            <button class="button">Quero participar do começo</button>
          </div>
        </div>

        
        <p class="instagram">
          👉 Enquanto isso, nos segue no Instagram:
          <strong>@conecta</strong>
        </p>
      </section>
    </main>
  </div>
</template>

<style scoped>
/* RESET BÁSICO */
.app {
  width: 100%;
  min-height: 100vh;
  font-family: system-ui, -apple-system, BlinkMacSystemFont, sans-serif;
  color: #111827;
}


/* HEADER */
.header {
  position: sticky;
  top: 0;
  z-index: 50;

  display: flex;
  justify-content: center;
  align-items: center;

  padding: 16px;
  background-color: #ffffff;
  border-bottom: 1px solid #e5e7eb;
}

.logo {
  font-size: 1.65rem;
  font-weight: 700;
  color: #1d4ed8;
}

/* MAIN */
.main {
  display: flex;
  justify-content: center;
  padding: 48px 16px;
}

.hero {
  max-width: 720px;
}

/* TEXTOS */
.title {
  font-size: 2rem;
  font-weight: 700;
  margin-bottom: 24px;
}

.question {
  font-size: 1.5rem;
  font-weight: 500;
  margin-bottom: 16px;
}

.text {
  font-size: 1rem;
  margin-bottom: 16px;
}

.list {
  margin: 16px 0 24px;
  padding-left: 0;
  list-style: none;
}

.list li {
  margin-bottom: 8px;
}

/* CTA */
.cta {
  margin: 32px 0;
}

.cta-text {
  margin-bottom: 12px;
}

.form {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
}

.input {
  flex: 1;
  min-width: 220px;
  padding: 12px;
  border: 1px solid #d1d5db;
  border-radius: 6px;
  font-size: 1rem;
}

.button {
  padding: 12px 20px;
  background: linear-gradient(
    to right,
    #2563eb, /* blue-600 */
    #059669  /* emerald-600 */
  );
  color: white;
  border: none;
  border-radius: 6px;
  font-weight: 600;
  cursor: pointer;
}

.button:hover {
  opacity: 0.9;
}


/* BONUS */
.bonus {
  margin-top: 32px;
}

/* INSTAGRAM */
.instagram {
  margin-top: 40px;
  font-size: 0.95rem;
}
</style>
