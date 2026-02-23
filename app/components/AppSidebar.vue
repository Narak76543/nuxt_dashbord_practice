<script setup lang="ts">
const mainLinks = [
  { label: 'Dashboard', to: '/' },
  { label: 'Profile', to: '/profile' },
  { label: 'My Account', to: '/account' },
  { label: 'Payment History', to: '/payments' },
  { label: 'Beneficiaries', to: '/beneficiaries' },
  { label: 'Documents', to: '/documents' },
  { label: 'Applications', to: '/applications' }
]

const quickLinks = [{ label: 'Support', to: '/support' }]
</script>

<template>
  <aside class="sidebar">
    <div class="brand">PayPen</div>

    <nav class="nav">
      <div class="group-title">Main Menu</div>

      <NuxtLink v-for="l in mainLinks" :key="l.to" :to="l.to" class="nav-link">
        {{ l.label }}
      </NuxtLink>

      <div class="divider" />

      <div class="group-title">Quick Links</div>

      <NuxtLink
        v-for="l in quickLinks"
        :key="l.to"
        :to="l.to"
        class="nav-link"
      >
        {{ l.label }}
      </NuxtLink>
    </nav>

    <div class="footer">
      <div class="mini-user">
        <div class="avatar" />
        <div class="text">
          <div class="name">Soham Miles</div>
          <div class="role">Doctor</div>
        </div>
      </div>
    </div>
  </aside>
</template>

<style scoped>
.sidebar {
  min-height: 100vh;
  background: #fff;
  border-right: 1px solid #eaecf0;
  padding: 16px 14px;
  position: sticky;
  top: 0;
  display: flex;
  flex-direction: column;
}

.brand {
  font-weight: 900;
  font-size: 16px;
  padding: 10px 10px 14px;
  color: #101828;
}

.nav {
  display: flex;
  flex-direction: column;
  gap: 6px;
  padding: 6px;
}

.group-title {
  margin: 10px 8px 6px;
  font-size: 11px;
  color: #98a2b3;
  font-weight: 900;
  text-transform: uppercase;
  letter-spacing: 0.08em;
}

.nav-link {
  text-decoration: none;
  color: #667085;
  padding: 9px 10px; /* tighter */
  border-radius: 10px;
  font-weight: 700;
  font-size: 13px;
}

.nav-link:hover {
  background: #f2f4f7;
  color: #101828;
}

.nav-link.router-link-exact-active {
  background: #eef2ff;
  color: #1d4ed8;
}

.divider {
  height: 1px;
  background: #eaecf0;
  margin: 10px 0;
}

.footer {
  margin-top: auto;
  padding: 12px 6px 6px;
}

.mini-user {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 10px;
  border: 1px solid #eaecf0;
  border-radius: 12px;
  background: #fff;
}

.avatar {
  width: 36px;
  height: 36px;
  border-radius: 14px;
  border: 1px solid #eaecf0;
  background: linear-gradient(135deg, #e5e7eb, #f3f4f6);
}

.name {
  font-weight: 900;
  font-size: 13px;
  color: #101828;
}

.role {
  font-size: 12px;
  color: #667085;
}

@media (max-width: 980px) {
  .sidebar {
    position: relative;
    height: auto;
  }
}
</style>