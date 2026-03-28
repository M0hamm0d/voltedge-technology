<script setup>
import { PhArrowRight, PhLightning } from "@phosphor-icons/vue";
import FlashSales from "../components/FlashSales.vue";
import TrustSection from "../components/TrustSection.vue";
import FeaturedProduct from "../components/FeaturedProduct.vue";
import TestimonialSection from "../components/TestimonialSection.vue";
const logos = [
  { id: 1, name: "Samsung", url: "/lenovo.jpeg" },
  { id: 2, name: "Apple", url: "/hp.webp" },
  { id: 3, name: "Sony", url: "/infinix.webp" },
  { id: 4, name: "Samsung", url: "/lenovo.jpeg" },
  { id: 5, name: "Apple", url: "/hp.webp" },
  { id: 6, name: "Sony", url: "/infinix.webp" },
];
</script>
<template>
  <section class="hero-minimal">
    <div class="badge-container">
      <div class="glass-badge">
        <span class="emoji"><PhLightning :size="26" /></span>
        <p>What's new? Discover the VoltEdge X Pro</p>
        <span class="arrow"><PhArrowRight :size="26" /></span>
      </div>
    </div>

    <div class="hero-main">
      <h1 class="headline">
        Powering Your <br />
        Digital Lifestyle
      </h1>
      <p class="subtext">
        Upgrade your tech game with the latest smartphones and smart devices
        designed for modern professionals and tech lovers.
      </p>

      <div class="button-group">
        <button class="btn-primary-tech">Get Started</button>
        <button class="btn-white">Explore Deals</button>
      </div>
    </div>

    <div class="category-nav">
      <div class="nav-item">Smartphones</div>
      <div class="divider">|</div>
      <div class="nav-item">Laptops</div>
      <div class="divider">|</div>
      <div class="nav-item">Gaming</div>
      <div class="divider">|</div>
      <div class="nav-item">Accessories</div>
      <div class="divider">|</div>
      <div class="nav-item">More+</div>
    </div>
  </section>
  <section class="bento-category-section">
    <div class="header-container">
      <h2 class="title">Explore Our <span>Gadget Hub</span></h2>
      <p class="subtitle">
        Hand-picked categories for the modern digital lifestyle.
      </p>
    </div>

    <section class="bento-grid-container">
      <div class="bento-card smartphones">
        <div class="category-info">
          <div class="glass-badge">Explore</div>
          <h3>Smartphones</h3>
          <p>Latest Android & iOS devices for connectivity</p>
        </div>
        <img src="/smartphones.webp" alt="Smartphone" class="card-img" />
      </div>

      <div class="bento-card gaming">
        <div class="category-info">
          <h3>Gaming Gear</h3>
          <p>Consoles & setup accessories</p>
        </div>
        <img src="/gaminggears.webp" alt="Gaming Controller" class="card-img" />
      </div>

      <div class="bento-card accessories">
        <div class="category-info">
          <h3>Accessories</h3>
          <p>Chargers, cables, and cases</p>
        </div>
        <img
          src="/accessories.webp"
          alt="Wireless Earbuds"
          class="card-img small"
        />
      </div>

      <div class="bento-card smarthome">
        <div class="category-info">
          <h3>Smart Home</h3>
          <p>Automate your space</p>
        </div>
        <img
          src="/smart-speakers.webp"
          alt="Smart Speaker"
          class="card-img small"
        />
      </div>

      <div class="bento-card laptops">
        <div class="category-info">
          <div class="glass-badge">Powerful Performance</div>
          <h3>Laptops</h3>
          <p>Pro machines for work & creative gaming</p>
        </div>
        <img src="/laptops.webp" alt="Laptop" class="card-img" />
      </div>
    </section>
  </section>
  <FeaturedProduct />
  <TrustSection />
  <section class="trust-bar-wrapper">
    <div class="trust-header">
      <h2>
        Trusted by over <span>50,000+</span> tech enthusiasts across Africa
      </h2>
    </div>

    <div class="ticker-container">
      <div class="ticker-track">
        <div class="logo-group">
          <div class="logo-card" v-for="logo in logos" :key="logo.id">
            <img :src="logo.url" :alt="logo.name" />
          </div>
        </div>
        <div class="logo-group">
          <div class="logo-card" v-for="logo in logos" :key="'dup-' + logo.id">
            <img :src="logo.url" :alt="logo.name" />
          </div>
        </div>
      </div>
    </div>
  </section>
  <TestimonialSection />
  <!-- <FlashSales /> -->
</template>

<style scoped>
@import url("https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;600;800&display=swap");

.hero-minimal {
  /* font-family: var(--font-main); */
  font-family:
    Plus Jakarta Sans,
    sans-serif;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  /* min-height: 90vh; */
  text-align: center;
  padding: 0 5%;
  margin: 120px 0;
  background-color: #ffffff;
  /* Tech-heavy subtle dot grid */
  background-image: radial-gradient(#e5e7eb 1px, transparent 1px);
  background-size: 30px 30px;
}

/* --- Floating Badge --- */
.badge-container {
  margin-bottom: 15px;
}

.glass-badge {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 8px 18px;
  background: rgba(255, 255, 255, 0.7);
  backdrop-filter: blur(10px); /* Premium glass effect */
  border: 1px solid rgba(0, 122, 255, 0.2); /* Subtle blue tint border */
  border-radius: 100px;
  font-size: 0.85rem;
  font-weight: 600;
  color: #007aff; /* Tech energy color */
  box-shadow: 0 4px 20px rgba(0, 122, 255, 0.08);
}

/* --- Headline --- */
.headline {
  font-family:
    Plus Jakarta Sans,
    sans-serif;
  font-size: clamp(2.8rem, 7vw, 5.5rem);
  font-weight: 800;
  letter-spacing: -0.04em; /* Standard modern spacing for Jakarta Sans */
  line-height: 0.95;
  color: #1a1c1e; /* Premium Dark Slate */
  margin-bottom: 24px;
}

.subtext {
  font-family:
    Plus Jakarta Sans,
    sans-serif;
  font-size: 1.15rem;
  font-weight: 400;
  color: #5e6266;
  max-width: 600px;
  margin: 0 auto 40px;
  line-height: 1.6;
}

/* --- Buttons --- */
.button-group {
  display: flex;
  gap: 15px;
  justify-content: center;
}

/* Main CTA - Now Electric Blue */
.btn-primary-tech {
  background: #007aff;
  color: #fff;
  border: none;
  padding: 18px 40px;
  border-radius: 14px;
  font-weight: 700;
  font-size: 1rem;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 8px 25px rgba(0, 122, 255, 0.3);
}

.btn-primary-tech:hover {
  transform: translateY(-2px);
  box-shadow: 0 12px 30px rgba(0, 122, 255, 0.4);
}

/* Secondary CTA - Clean Slate */
.btn-white {
  background: #fff;
  color: #1a1c1e;
  border: 1px solid #e2e8f0;
  padding: 18px 40px;
  border-radius: 14px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
}

.btn-white:hover {
  background: #f8fafc;
  border-color: #007aff;
}

/* --- Bottom Category Bar --- */
.category-nav {
  margin-top: 80px;
  display: flex;
  align-items: center;
  gap: 30px;
  font-size: 0.85rem;
  font-weight: 700;
  text-transform: uppercase;
  color: #5e6266;
  letter-spacing: 0.1em;
}

.divider {
  color: #e5e7eb;
  font-weight: 300;
}

.nav-item {
  transition: color 0.3s ease;
}

.nav-item:hover {
  color: #007aff;
  cursor: pointer;
}

/* --- Responsiveness --- */
@media (max-width: 768px) {
  .hero-minimal {
    margin: 120px 0 70px;
  }
  .headline {
    font-size: 3rem;
    letter-spacing: -2px;
  }
  .category-nav {
    display: none;
  }
  .button-group {
    flex-direction: column;
    width: 100%;
  }
  .btn-primary-tech,
  .btn-white {
    width: 100%;
  }
}
/* new section */
.trust-bar-wrapper {
  padding: 100px 0;
  background: #ffffff;
  overflow: hidden;
  font-family:
    Plus Jakarta Sans,
    sans-serif;
}

.trust-header {
  text-align: center;
  margin-bottom: 60px;
  max-width: 800px;
  margin-left: auto;
  margin-right: auto;
  padding: 0 20px;
}

.trust-header h2 {
  font-size: clamp(1.5rem, 4vw, 2.5rem);
  font-weight: 800;
  color: #1a1c1e;
  line-height: 1.2;
  letter-spacing: -0.03em;
}

.trust-header h2 span {
  color: #007aff;
}

.ticker-container {
  position: relative;
  width: 100%;
  mask-image: linear-gradient(
    to right,
    rgba(0, 0, 0, 0) 0%,
    rgba(0, 0, 0, 1) 15%,
    rgba(0, 0, 0, 1) 85%,
    rgba(0, 0, 0, 0) 100%
  );
  -webkit-mask-image: linear-gradient(
    to right,
    rgba(0, 0, 0, 0) 0%,
    rgba(0, 0, 0, 1) 15%,
    rgba(0, 0, 0, 1) 85%,
    rgba(0, 0, 0, 0) 100%
  );
}

.ticker-track {
  display: flex;
  width: max-content;
  animation: scroll 40s linear infinite;
}

.logo-group {
  display: flex;
  align-items: center;
  gap: 100px;
  padding: 0 50px;
}

.logo-card {
  height: 45px;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: transform 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
}

.logo-card img {
  height: 100%;
  width: auto;
  filter: grayscale(100%) contrast(0.5);
  opacity: 0.4;
  transition: all 0.4s ease;
}

.logo-card:hover {
  transform: scale(1.15) translateY(-5px);
}

.logo-card:hover img {
  filter: grayscale(0%) contrast(1);
  opacity: 1;
}

.ticker-container:hover .ticker-track {
  animation-play-state: paused;
}

@keyframes scroll {
  from {
    transform: translateX(0);
  }
  to {
    transform: translateX(-50%);
  }
}

@media (max-width: 768px) {
  .trust-bar-wrapper {
    padding: 0px 0 0px;
  }
  .trust-header h2 {
    font-size: 1.8rem;
  }
  .logo-group {
    gap: 50px;
  }
  .logo-card {
    height: 30px;
  }
}

.bento-category-section {
  padding: 100 5% 100px;
  background: #ffffff;
  font-family: "Plus Jakarta Sans", sans-serif;
}

.header-container {
  text-align: center;
  margin-bottom: 70px;
}

.title {
  font-size: clamp(2.2rem, 5vw, 3rem);
  font-weight: 800;
  color: #1a1c1e;
  letter-spacing: -0.04em;
  margin-bottom: 15px;
}

.title span {
  color: #007aff;
}

.subtitle {
  font-size: 1.1rem;
  color: #64748b;
  max-width: 500px;
  margin: 0 auto;
}

/* --- THE BENTO GRID --- */
.bento-grid-container {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  grid-template-rows: repeat(2, minmax(280px, auto));
  gap: 25px;
  /* max-width: 1300px; */
  width: 90%;
  margin: 0 auto;
}

/* Base styling for all cards */
.bento-card {
  background: #ffffff;
  border: 1px solid rgba(0, 0, 0, 0.08);
  border-radius: 28px;
  padding: 35px;
  position: relative;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  transition: all 0.5s cubic-bezier(0.175, 0.885, 0.32, 1.275);
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.08);
}

.bento-card:hover {
  transform: translateY(-8px) scale(1.02);
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.06);
  border-color: rgba(0, 122, 255, 0.2);
}

/* --- CARD-SPECIFIC POSITIONING --- */
.smartphones {
  grid-column: 1 / 3;
  grid-row: 1 / 2;
  background: radial-gradient(circle at top right, #fff, #f0f4f8);
}

.gaming {
  grid-column: 3 / 4;
  grid-row: 1 / 2;
}

.accessories {
  grid-column: 1 / 2;
  grid-row: 2 / 3;
}

.smarthome {
  grid-column: 2 / 3;
  grid-row: 2 / 3;
}

.laptops {
  grid-column: 3 / 4;
  grid-row: 2 / 3;
  background: radial-gradient(circle at bottom left, #fff, #f0f4f8);
}

/* --- TEXT CONTENT --- */
.category-info h3 {
  font-size: 1.6rem;
  font-weight: 700;
  color: #1a1c1e;
  letter-spacing: -0.02em;
  margin-bottom: 8px;
  margin-top: 15px;
}

.category-info p {
  font-size: 1rem;
  color: #64748b;
  max-width: 250px;
}

/* Glassmorphism Badge */
.glass-badge {
  display: inline-flex;
  padding: 6px 14px;
  background: rgba(0, 122, 255, 0.1);
  border: 1px solid rgba(0, 122, 255, 0.2);
  border-radius: 100px;
  font-size: 0.7rem;
  font-weight: 600;
  color: #007aff;
  text-transform: uppercase;
  letter-spacing: 1px;
}

/* --- IMAGES & HOVER MOTION --- */
.card-img {
  position: absolute;
  right: 30px;
  bottom: 30px;
  /* height: 60%; */
  width: auto;
  max-width: 40%;
  object-fit: contain;
  transition: all 0.5s ease;
  transform: rotate(5deg);
  pointer-events: none;
  z-index: 1;
  border-radius: 12px;
}

.card-img.small {
  /* height: 50%; */
  right: 30px;
  bottom: 30px;
  max-width: 40%;
  border-radius: 12px;
}

.bento-card:hover .card-img {
  transform: translate(-10px, -10px) rotate(0deg) scale(1.05);
}

/* Responsive Stacking */
@media (max-width: 968px) {
  .bento-grid-container {
    grid-template-columns: 1fr 1fr;
    grid-template-rows: auto;
  }

  .smartphones,
  .gaming,
  .accessories,
  .smarthome,
  .laptops {
    grid-column: auto;
    grid-row: auto;
    height: 250px;
  }
}

@media (max-width: 600px) {
  .bento-grid-container {
    grid-template-columns: 1fr;
  }
}
</style>
