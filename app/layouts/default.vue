<template>
  <div class="shell">
    <AppSidebar />

    <main class="main">
      <AppTopbar />

      <section class="content">
        <div class="container">
          <slot />
        </div>
      </section>
    </main>
  </div>
</template>

<style scoped>
.shell {
  min-height: 100vh;
  display: grid;
  grid-template-columns: 220px 1fr; /* closer to reference */
  background: #f5f6f8;
}

.main {
  min-width: 0;
  display: flex;
  flex-direction: column;
}

.content {
  padding: 14px 18px 28px;
}

/* ✅ key: center content like reference */
.container {
  max-width: 1120px;
  margin: 0 auto;
}

@media (max-width: 980px) {
  .shell {
    grid-template-columns: 1fr;
  }
  .content {
    padding: 14px 14px 22px;
  }
}
</style>