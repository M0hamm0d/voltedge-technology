<!-- <script setup>
// You can use Phosphor or Lucide icons here
const trustItems = [
  {
    title: "Fast Delivery",
    description:
      "Get your gadgets delivered within 24–72 hours across Nigeria.",
    icon: "TruckIcon", // Placeholder name
  },
  {
    title: "Warranty Guaranteed",
    description:
      "Every product comes with a verified local or international warranty.",
    icon: "ShieldCheckIcon",
  },
  {
    title: "Secure Payments",
    description: "Multiple safe payment options powered by industry leaders.",
    icon: "LockIcon",
  },
  {
    title: "Top Quality",
    description:
      "We only stock 100% authentic gadgets from world-class brands.",
    icon: "StarIcon",
  },
];
</script>

<template>
  <section class="trust-section">
    <div class="container">
      <div class="header">
        <span class="badge">The VoltEdge Advantage</span>
        <h2 class="title">Why Tech Lovers <span>Choose Us</span></h2>
      </div>

      <div class="trust-grid">
        <div
          class="trust-card"
          v-for="(item, index) in trustItems"
          :key="index"
        >
          <div class="icon-box">
            <component :is="item.icon" class="icon" />
            <div class="glow"></div>
          </div>
          <h3 class="card-title">{{ item.title }}</h3>
          <p class="card-desc">{{ item.description }}</p>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
@import url("https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;600;700;800&display=swap");

.trust-section {
  padding: 120px 5%;
  background: #ffffff; /* Clean white base */
  font-family: "Plus Jakarta Sans", sans-serif;
}

.container {
  max-width: 1300px;
  margin: 0 auto;
}

.header {
  text-align: center;
  margin-bottom: 80px;
}

.badge {
  display: inline-block;
  padding: 8px 16px;
  background: rgba(0, 122, 255, 0.08);
  color: #007aff; /* Primary: Electric Blue */
  border-radius: 100px;
  font-size: 0.8rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 1.5px;
  margin-bottom: 20px;
}

.title {
  font-size: clamp(2rem, 5vw, 3rem);
  font-weight: 800;
  color: #1a1c1e; /* Secondary: Dark Slate */
  letter-spacing: -0.04em;
}

.title span {
  color: #007aff; /* Primary: Electric Blue */
}

/* --- THE GRID --- */
.trust-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 30px;
}

.trust-card {
  padding: 40px;
  background: #ffffff;
  border: 1px solid #e2e8f0;
  border-radius: 32px;
  transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
  position: relative;
  overflow: hidden;
}

.trust-card:hover {
  transform: translateY(-12px);
  border-color: #007aff;
  box-shadow: 0 20px 40px rgba(0, 122, 255, 0.06);
}

/* --- ICON & GLOW --- */
.icon-box {
  width: 64px;
  height: 64px;
  background: #1a1c1e; /* Secondary: Dark Slate */
  border-radius: 18px;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 30px;
  position: relative;
  z-index: 2;
}

.icon {
  width: 32px;
  height: 32px;
  color: #007aff; /* Primary: Electric Blue */
}

.glow {
  position: absolute;
  width: 100%;
  height: 100%;
  background: #007aff;
  filter: blur(25px);
  opacity: 0;
  transition: opacity 0.4s ease;
  z-index: -1;
}

.trust-card:hover .glow {
  opacity: 0.3;
}

/* --- TEXT CONTENT --- */
.card-title {
  font-size: 1.4rem;
  font-weight: 700;
  color: #1a1c1e;
  margin-bottom: 15px;
  letter-spacing: -0.02em;
}

.card-desc {
  font-size: 1rem;
  color: #64748b;
  line-height: 1.6;
}

/* Mobile Responsive */
@media (max-width: 768px) {
  .trust-section {
    padding: 80px 20px;
  }
  .trust-grid {
    grid-template-columns: 1fr;
  }
  .trust-card {
    padding: 30px;
  }
}
</style> -->
<script setup>
import {
  PhTruck,
  PhShieldCheck,
  PhLockKey,
  PhMedal,
} from "@phosphor-icons/vue";
</script>
<template>
  <section class="trust-section">
    <div class="container">
      <div class="header">
        <span class="badge">The VoltEdge Advantage</span>
        <h2 class="title">Built for the <span>Digital Pro</span></h2>
      </div>

      <div class="bento-trust-grid">
        <div class="trust-card delivery">
          <div class="icon-box">
            <PhTruck :size="32" color="#fff" />
            <div class="glow"></div>
          </div>
          <div class="card-content">
            <h3 class="card-title">Fast Delivery</h3>
            <p class="card-desc">
              Get your gadgets delivered within 24–72 hours across major cities
              in Nigeria.
            </p>
          </div>
        </div>

        <div class="trust-card warranty">
          <div class="icon-box">
            <PhShieldCheck :size="32" color="#fff" />
            <div class="glow"></div>
          </div>
          <div class="card-content">
            <h3 class="card-title">Warranty Guaranteed</h3>
            <p class="card-desc">
              Verified local and global warranties for peace of mind.
            </p>
          </div>
        </div>

        <div class="trust-card payments">
          <div class="icon-box">
            <PhLockKey :size="32" color="#fff" />
            <div class="glow"></div>
          </div>
          <div class="card-content">
            <h3 class="card-title">Secure Payments</h3>
            <p class="card-desc">Multiple safe payment options.</p>
          </div>
        </div>

        <div class="trust-card quality">
          <div class="icon-box">
            <PhMedal :size="32" color="#fff" />
            <div class="glow"></div>
          </div>
          <div class="card-content">
            <h3 class="card-title">Top Quality</h3>
            <p class="card-desc">100% authentic tech curated by experts.</p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
/* NOTE: Ensure you have the Phosphor Icon script in your index.html:
   <script src="https://unpkg.com/@phosphor-icons/web"></script> */

.trust-section {
  padding: 120px 5%;
  background: #ffffff;
  font-family: "Plus Jakarta Sans", sans-serif;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
}

.header {
  text-align: center;
  margin-bottom: 60px;
}

.badge {
  display: inline-block;
  padding: 8px 16px;
  background: rgba(0, 122, 255, 0.08);
  color: #007aff; /* Primary: Electric Blue */
  border-radius: 100px;
  font-size: 0.75rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 1.5px;
  margin-bottom: 15px;
}

.title {
  font-size: clamp(2rem, 5vw, 2.8rem);
  font-weight: 800;
  color: #1a1c1e; /* Secondary: Dark Slate */
  letter-spacing: -0.04em;
}

.title span {
  color: #007aff;
}

/* --- THE BENTO GRID LOGIC --- */
.bento-trust-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  grid-template-rows: repeat(2, 220px);
  gap: 24px;
}

.trust-card {
  background: #ffffff;
  border: 1px solid #e2e8f0;
  border-radius: 32px;
  padding: 32px;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
  position: relative;
  overflow: hidden;
}

.trust-card:hover {
  transform: translateY(-8px);
  border-color: #007aff;
  box-shadow: 0 20px 40px rgba(0, 122, 255, 0.08);
}

/* --- GRID ASSIGNMENTS --- */
.delivery {
  grid-column: 1 / 3; /* Spans two columns */
  grid-row: 1 / 2;
  background: radial-gradient(circle at top right, #ffffff, #f8fafc);
}

.warranty {
  grid-column: 3 / 4;
  grid-row: 1 / 3; /* Spans two rows */
  justify-content: center;
  text-align: center;
  align-items: center;
}

.payments {
  grid-column: 1 / 2;
  grid-row: 2 / 3;
}

.quality {
  grid-column: 2 / 3;
  grid-row: 2 / 3;
}

/* --- ICON & GLOW --- */
.icon-box {
  width: fit-content;
  /* height: 56px; */
  padding: 16px;
  background: #1a1c1e; /* Dark Slate Icon Box */
  border-radius: 16px;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
  z-index: 2;
  margin-bottom: 20px;
}

.icon {
  font-size: 28px;
  color: #007aff; /* Electric Blue Icons */
}

.glow {
  position: absolute;
  width: 100%;
  height: 100%;
  background: #007aff;
  filter: blur(20px);
  opacity: 0;
  transition: opacity 0.4s ease;
  z-index: -1;
}

.trust-card:hover .glow {
  opacity: 0.3;
}

/* --- TEXT CONTENT --- */
.card-title {
  font-size: 1.25rem;
  font-weight: 700;
  color: #1a1c1e;
  margin-bottom: 8px;
  letter-spacing: -0.02em;
}

.card-desc {
  font-size: 0.95rem;
  color: #64748b;
  line-height: 1.5;
}

/* Mobile Responsive */
@media (max-width: 968px) {
  .bento-trust-grid {
    grid-template-columns: 1fr 1fr;
    grid-template-rows: auto;
  }
  .delivery,
  .warranty,
  .payments,
  .quality {
    grid-column: auto;
    grid-row: auto;
  }
}

@media (max-width: 600px) {
  .bento-trust-grid {
    grid-template-columns: 1fr;
  }
  .trust-card {
    height: auto;
    min-height: 200px;
  }
  .warranty {
    text-align: left;
    align-items: flex-start;
  }
}
</style>
