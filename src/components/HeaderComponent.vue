<script setup>
import { ref, onMounted, onUnmounted } from "vue";
import { PhMagnifyingGlass, PhShoppingCartSimple } from "@phosphor-icons/vue";

const isScrolled = ref(false);
const isMenuOpen = ref(false);

const navLinks = [
  { name: "Phones", path: "/phones" },
  { name: "Laptops", path: "/laptops" },
  { name: "Gaming", path: "/gaming" },
  { name: "Accessories", path: "/accessories" },
];

const handleScroll = () => {
  isScrolled.value = window.scrollY > 20;
};

onMounted(() => {
  window.addEventListener("scroll", handleScroll);
});

onUnmounted(() => {
  window.removeEventListener("scroll", handleScroll);
});
</script>

<template>
  <header :class="['main-header', { 'is-scrolled': isScrolled }]">
    <div class="header-container">
      <div class="logo-section">
        <a href="/" class="logo-link">
          <span class="bolt-icon">⚡</span>
          <span class="brand-text">VoltEdge</span>
        </a>
      </div>

      <nav class="desktop-nav">
        <ul class="nav-list">
          <li v-for="link in navLinks" :key="link.name">
            <a :href="link.path" class="nav-item">
              {{ link.name }}
              <span class="dot"></span>
            </a>
          </li>
        </ul>
      </nav>

      <div class="action-group">
        <button class="icon-btn search-trigger">
          <PhMagnifyingGlass :size="24" />
        </button>

        <div class="cart-wrapper">
          <button class="icon-btn cart-trigger">
            <PhShoppingCartSimple :size="24" />
            <span class="cart-badge">3</span>
          </button>
        </div>

        <button class="cta-button">Sign In</button>

        <button class="mobile-toggle" @click="isMenuOpen = !isMenuOpen">
          <i class="ph-bold ph-list"></i>
        </button>
      </div>
    </div>
  </header>
</template>

<style scoped>
@import url("https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@600;700;800&display=swap");

.main-header {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  z-index: 1000;
  padding: 24px 0;
  transition: all 0.4s cubic-bezier(0.16, 1, 0.3, 1);
  font-family: "Plus Jakarta Sans", sans-serif;
}

/* --- THE GLASS EFFECT (ON SCROLL) --- */
.main-header.is-scrolled {
  padding: 14px 0;
  background: rgba(255, 255, 255, 0.7);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border-bottom: 1px solid rgba(0, 122, 255, 0.1);
  box-shadow: 0 4px 30px rgba(0, 0, 0, 0.03);
}

.header-container {
  max-width: 1400px;
  margin: 0 auto;
  padding: 0 5%;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

/* --- LOGO --- */
.logo-link {
  display: flex;
  align-items: center;
  gap: 8px;
  text-decoration: none;
  color: #1a1c1e; /* Dark Slate */
}

.bolt-icon {
  font-size: 1.5rem;
  color: #007aff; /* Electric Blue */
  filter: drop-shadow(0 0 8px rgba(0, 122, 255, 0.3));
}

.brand-text {
  font-size: 1.3rem;
  font-weight: 800;
  letter-spacing: -1px;
}

/* --- NAV LIST --- */
.nav-list {
  display: flex;
  list-style: none;
  gap: 32px;
}

.nav-item {
  text-decoration: none;
  color: #64748b; /* Muted Slate */
  font-size: 0.95rem;
  font-weight: 700;
  position: relative;
  transition: color 0.3s ease;
}

.nav-item:hover {
  color: #1a1c1e;
}

/* The hover dot (Modern Startup Detail) */
.dot {
  position: absolute;
  bottom: -8px;
  left: 50%;
  transform: translateX(-50%) scale(0);
  width: 4px;
  height: 4px;
  background-color: #007aff;
  border-radius: 50%;
  transition: transform 0.3s ease;
}

.nav-item:hover .dot {
  transform: translateX(-50%) scale(1);
}

/* --- ACTION GROUP --- */
.action-group {
  display: flex;
  align-items: center;
  gap: 16px;
}

.icon-btn {
  background: transparent;
  border: none;
  font-size: 1.3rem;
  color: #1a1c1e;
  cursor: pointer;
  padding: 8px;
  border-radius: 10px;
  transition: background 0.3s ease;
}

.icon-btn:hover {
  background: rgba(0, 122, 255, 0.05);
  color: #007aff;
}

.cart-wrapper {
  position: relative;
}

.cart-badge {
  position: absolute;
  top: 2px;
  right: 2px;
  background: #ff5c00; /* Sunset Orange for high contrast notification */
  color: white;
  font-size: 10px;
  font-weight: 800;
  width: 16px;
  height: 16px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  border: 2px solid white;
}

.cta-button {
  background: #007aff; /* Primary: Electric Blue */
  color: white;
  padding: 10px 24px;
  border-radius: 12px;
  border: none;
  font-weight: 700;
  font-size: 0.9rem;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 4px 15px rgba(0, 122, 255, 0.2);
}

.cta-button:hover {
  background: #0066d1;
  transform: translateY(-2px);
  box-shadow: 0 8px 20px rgba(0, 122, 255, 0.3);
}

.mobile-toggle {
  display: none;
  background: transparent;
  border: none;
  font-size: 1.5rem;
}

/* --- RESPONSIVE --- */
@media (max-width: 968px) {
  .desktop-nav {
    display: none;
  }
  .mobile-toggle {
    display: block;
  }
  .cta-button {
    display: none;
  }
}
</style>
