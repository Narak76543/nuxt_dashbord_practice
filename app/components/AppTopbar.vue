<template>
  <header class="topbar">
    <div class="search">
      <input type="text" placeholder="Search..." />
      <button aria-label="Search">🔍</button>
    </div>

    <div class="actions">
      <button class="icon-btn" title="Notifications">🔔</button>

      <div class="user">
        <div class="avatar" />
        <div class="text">
          <div class="name">Soham Miles</div>
          <div class="role">Doctor</div>
        </div>
      </div>
    </div>
  </header>
</template>

<style scoped>
.topbar {
  position: sticky;
  top: 0;
  z-index: 10;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 14px;
  padding: 14px 18px;
  border-bottom: 1px solid #eaecf0;
  background: rgba(245, 246, 248, 0.9);
  backdrop-filter: blur(10px);
}

.search {
  display: flex;
  align-items: center;
  gap: 8px;
  background: #fff;
  border: 1px solid #eaecf0;
  border-radius: 12px;
  padding: 10px 12px;
  width: 520px; /* closer */
  max-width: 100%;
}

.search input {
  width: 100%;
  border: none;
  outline: none;
  font-size: 14px;
  color: #101828;
}

.search button {
  border: none;
  background: transparent;
  cursor: pointer;
  font-size: 16px;
}

.actions {
  display: flex;
  align-items: center;
  gap: 12px;
}

.icon-btn {
  width: 40px;
  height: 40px;
  border-radius: 12px;
  border: 1px solid #eaecf0;
  background: #fff;
  cursor: pointer;
}

.user {
  display: flex;
  align-items: center;
  gap: 10px;
}

.avatar {
  width: 40px;
  height: 40px;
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
</style>