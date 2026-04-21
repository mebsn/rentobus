<template>
  <footer class="app-footer">
    <div class="footer-content">
      <div class="footer-links">
        <a href="/terms">Terms of Use</a>
        <a href="/privacy">Privacy Policy</a>
        <a href="/contact">Contact Info</a>
      </div>
      <div class="footer-copy">
        © {{ currentYear }} Your Company
      </div>
    </div>
  </footer>
</template>

<script setup>
const currentYear = new Date().getFullYear();
</script>

<style scoped>
.app-footer {
  width: 100%;
  background: #1f1f1f;
  color: #ccc;
  padding: 20px 0;
  margin-top: auto; /* keeps it at bottom */
}

.footer-content {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 16px;

  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
}

.footer-links a {
  color: #ccc;
  margin-right: 16px;
  text-decoration: none;
  font-size: 14px;
}

.footer-links a:hover {
  color: #fff;
}

.footer-copy {
  font-size: 13px;
  margin-top: 8px;
}
</style>

