<template>
  <header class="main-header-wrapper">
    <!-- Main Header -->
    <div class="main-header">
      <h1 class="title" @click="goHome">Rento Bus</h1>
    </div>

    <!-- Sub Header Navigation -->
    <nav class="sub-header">
      <ul class="sub-header-list">
        <li @click="select('services')">Services</li>
        <li @click="select('fleet')">Fleet</li>
        <li @click="select('contact')">Contact</li>
        <li @click="select('privacy')">Privacy & Policy</li>
      </ul>
    </nav>
  </header>
</template>

<script setup>
const emit = defineEmits(['menu-click'])

// Emit the clicked menu
const select = (menu) => {
  emit('menu-click', menu)
}

// Clicking the title resets to empty page
const goHome = () => {
  emit('menu-click', null)
}
</script>

<style scoped>
/* Wrapper contains both headers */
.main-header-wrapper {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  z-index: 20;
  background-color: #fff;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

/* Main header */
.main-header {
  height: 40px;
  display: flex;
  justify-content: center;
  align-items: center;
}

.title {
  font-size: 1.1rem;
  font-weight: 600;
  margin: 0;
  cursor: pointer; /* indicate clickable */
}

.title:hover {
  color: #0077cc;
}

/* Sub-header */
.sub-header {
  width: 100%;
  background: #f5f5f5;
  padding: 8px 0;
}

.sub-header-list {
  display: flex;
  justify-content: center;
  gap: 25px;
  list-style: none;
  padding: 0;
  margin: 0;
}

.sub-header-list li {
  font-size: 0.95rem;
  font-weight: 500;
  cursor: pointer;
  transition: 0.2s;
}

.sub-header-list li:hover {
  color: #0077cc;
}

/* Mobile */
@media (max-width: 600px) {
  .sub-header-list {
    gap: 12px;
  }

  .sub-header-list li {
    font-size: 0.85rem;
  }
}
</style>





