<script setup>
import {
  PhFacebookLogo,
  PhXLogo,
  PhInstagramLogo,
  PhLinkedinLogo,
} from "@phosphor-icons/vue";
</script>
<template>
  <footer class="voltedge-footer">
    <div class="footer-container">
      <div class="footer-brand">
        <div class="logo-wrapper">
          <span class="bolt">⚡</span>
          <span class="brand-name">VoltEdge</span>
        </div>
      </div>

      <nav class="footer-nav">
        <a href="/" class="nav-link">Homepage</a>
        <a href="/shop" class="nav-link">Products</a>
        <a href="/services" class="nav-link">Services</a>
        <a href="/about" class="nav-link">About Us</a>
        <a href="/contact" class="nav-link">Contact Us</a>
      </nav>

      <div class="footer-socials">
        <a href="#" class="social-icon"
          ><PhFacebookLogo :size="32" color="#ffffff"
        /></a>
        <a href="#" class="social-icon"
          ><PhXLogo :size="32" color="#ffffff"
        /></a>
        <a href="#" class="social-icon"
          ><PhInstagramLogo :size="32" color="#ffffff"
        /></a>
        <a href="#" class="social-icon"
          ><PhLinkedinLogo :size="32" color="#ffffff"
        /></a>
      </div>

      <div class="footer-bottom">
        <p>
          &copy; 2026 VoltEdge Technologies. Powering Your Digital Lifestyle.
        </p>
        <div class="footer-glow"></div>
      </div>
    </div>
  </footer>
</template>

<style scoped>
@import url("https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;600;700&display=swap");

.voltedge-footer {
  padding: 80px 5% 40px;
  /* Secondary: Dark Slate/Charcoal */
  background-color: #1a1c1e;
  color: #ffffff;
  font-family: "Plus Jakarta Sans", sans-serif;
  position: relative;
  overflow: hidden;
}

.footer-container {
  max-width: 1200px;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 50px; /* Precise vertical spacing from inspiration */
}

/* --- LOGO STYLING --- */
.logo-wrapper {
  display: flex;
  align-items: center;
  gap: 12px;
  transition: transform 0.3s ease;
}

.bolt {
  font-size: 1.8rem;
  /* Primary: Electric Blue */
  color: #007aff;
  filter: drop-shadow(0 0 10px rgba(0, 122, 255, 0.4));
}

.brand-name {
  font-size: 1.5rem;
  font-weight: 800;
  letter-spacing: -1px;
}

/* --- NAVIGATION LINKS --- */
.footer-nav {
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  gap: clamp(20px, 5vw, 40px);
}

.nav-link {
  color: #94a3b8; /* Muted slate for non-active */
  text-decoration: none;
  font-size: 1rem;
  font-weight: 600;
  transition: all 0.3s ease;
}

.nav-link:hover {
  color: #ffffff;
  /* Primary: Electric Blue for hover state */
  text-shadow: 0 0 8px rgba(0, 122, 255, 0.5);
}

/* --- SOCIAL ICONS --- */
.footer-socials {
  display: flex;
  gap: 25px;
}

.social-icon {
  color: #ffffff;
  font-size: 1.4rem;
  transition: all 0.3s ease;
  opacity: 0.8;
}

.social-icon:hover {
  opacity: 1;
  /* Accent: Sunset Orange for a playful tech pop */
  color: #ff5c00;
  transform: translateY(-3px);
}

/* --- BOTTOM DECORATION --- */
.footer-bottom {
  margin-top: 20px;
  text-align: center;
  font-size: 0.8rem;
  color: #475569;
}

/* Subtle glowing light at the bottom center to simulate "Tech Power" */
.footer-glow {
  position: absolute;
  bottom: -50px;
  left: 50%;
  transform: translateX(-50%);
  width: 300px;
  height: 100px;
  background: radial-gradient(
    circle,
    rgba(0, 122, 255, 0.15) 0%,
    transparent 70%
  );
  filter: blur(40px);
  pointer-events: none;
}

/* Responsive adjustments */
@media (max-width: 600px) {
  .footer-container {
    gap: 40px;
  }
  .footer-nav {
    flex-direction: column;
    align-items: center;
    gap: 20px;
  }
}
</style>
