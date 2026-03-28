<template>
  <div class="flash-sale-banner">
    <div class="banner-content">
      <div class="urgent-badge">
        <span class="pulse-dot"></span>
        <span class="badge-text">Flash Sale 🔥</span>
      </div>

      <div class="text-side">
        <h2 class="promo-title">Up to <span>30% Off</span> Selected Gadgets</h2>
        <p class="promo-subtitle">Limited stock available. Offers end soon!</p>
      </div>

      <div class="countdown-side">
        <div class="time-block">
          <div class="time-num">{{ timeRemaining.hours }}</div>
          <div class="time-label">HOURS</div>
        </div>
        <div class="separator">:</div>
        <div class="time-block">
          <div class="time-num">{{ timeRemaining.minutes }}</div>
          <div class="time-label">MINUTES</div>
        </div>
        <div class="separator">:</div>
        <div class="time-block">
          <div class="time-num">{{ timeRemaining.seconds }}</div>
          <div class="time-label">SECONDS</div>
        </div>
      </div>

      <button class="cta-orange">Grab Deals Now ↗</button>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from "vue";

// Define the sale end time (e.g., 24 hours from now)
const saleDuration = 24 * 60 * 60 * 1000;
const targetDate = ref(Date.now() + saleDuration);

const timeRemaining = ref({
  hours: "00",
  minutes: "00",
  seconds: "00",
});

// Pad numbers to ensure they always show two digits (e.g., '09' instead of '9')
const pad = (num) => String(num).padStart(2, "0");

const updateTimer = () => {
  const now = Date.now();
  const diff = targetDate.value - now;

  if (diff <= 0) {
    timeRemaining.value = { hours: "00", minutes: "00", seconds: "00" };
    return;
  }

  const hours = Math.floor((diff % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
  const minutes = Math.floor((diff % (1000 * 60 * 60)) / (1000 * 60));
  const seconds = Math.floor((diff % (1000 * 60)) / 1000);

  timeRemaining.value = {
    hours: pad(hours),
    minutes: pad(minutes),
    seconds: pad(seconds),
  };
};

let timerInterval;

onMounted(() => {
  updateTimer(); // Initial call
  timerInterval = setInterval(updateTimer, 1000); // Ticking interval
});

onUnmounted(() => {
  clearInterval(timerInterval); // Cleanup on component destroy
});
</script>
<style scoped>
@import url("https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;600;700;800&display=swap");

/* GLOBAL SECTION SETUP */
.flash-sale-banner {
  width: 100%;
  padding: 40px 5%;
  /* Using your Secondary Color: Dark Slate/Charcoal */
  background: #1a1c1e;
  display: flex;
  justify-content: center;
  align-items: center;
  font-family: "Plus Jakarta Sans", sans-serif;
  border-top: 1px solid rgba(255, 255, 255, 0.05);
  border-bottom: 1px solid rgba(255, 255, 255, 0.05);
}

.banner-content {
  width: 100%;
  max-width: 1400px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 30px;
}

/* --- 1. URGENT BADGE --- */
.urgent-badge {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 8px 16px;
  background: rgba(0, 122, 255, 0.1); /* Subtle Electric Blue tint */
  backdrop-filter: blur(5px);
  border: 1px solid rgba(0, 122, 255, 0.3);
  border-radius: 100px;
  /* Primary: Electric Blue */
  color: #007aff;
  font-size: 0.85rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 1px;
}

/* Orange Pulsing Dot for Sale Urgency */
.pulse-dot {
  width: 8px;
  height: 8px;
  background-color: #ff5c00; /* Accent: Sunset Orange */
  border-radius: 50%;
  box-shadow: 0 0 10px rgba(255, 92, 0, 0.5);
  animation: pulse 1.5s infinite;
}

/* --- 2. TYPOGRAPHY --- */
.promo-title {
  font-size: clamp(1.4rem, 3vw, 2.2rem);
  font-weight: 800;
  letter-spacing: -0.04em;
  color: #ffffff;
  line-height: 1.1;
}

.promo-title span {
  /* Primary: Electric Blue */
  color: #007aff;
}

.promo-subtitle {
  margin-top: 10px;
  font-size: 1rem;
  color: #94a3b8; /* Slate gray for readability */
}

/* --- 3. COUNTDOWN TIMER --- */
.countdown-side {
  display: flex;
  align-items: center;
  gap: 12px;
}

.time-block {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
}

/* High-contrast Orange numbers */
.time-num {
  font-size: 2.2rem;
  font-weight: 800;
  color: #ff5c00; /* Accent: Sunset Orange */
  background: rgba(255, 255, 255, 0.03);
  padding: 12px 20px;
  border-radius: 16px;
  border: 1px solid rgba(255, 255, 255, 0.1);
  letter-spacing: -1px;
  min-width: 80px;
  text-align: center;
}

.time-label {
  font-size: 0.65rem;
  color: #64748b;
  font-weight: 800;
  text-transform: uppercase;
  letter-spacing: 1px;
}

.separator {
  font-size: 1.5rem;
  color: rgba(255, 255, 255, 0.2);
  margin-bottom: 25px;
  font-weight: 300;
}

/* --- 4. CTA BUTTON --- */
.cta-orange {
  padding: 18px 36px;
  /* Accent: Sunset Orange */
  background: #ff5c00;
  color: #ffffff;
  border: none;
  border-radius: 14px;
  font-weight: 700;
  font-size: 1rem;
  cursor: pointer;
  box-shadow: 0 10px 25px rgba(255, 92, 0, 0.25);
  transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
  white-space: nowrap;
}

.cta-orange:hover {
  transform: translateY(-3px);
  background: #ff7a30; /* Slightly lighter orange on hover */
  box-shadow: 0 15px 35px rgba(255, 92, 0, 0.4);
}

/* Animations */
@keyframes pulse {
  0% {
    transform: scale(0.9);
    opacity: 1;
  }
  50% {
    transform: scale(1.2);
    opacity: 0.5;
  }
  100% {
    transform: scale(0.9);
    opacity: 1;
  }
}

/* Mobile adjustments */
@media (max-width: 1100px) {
  .banner-content {
    flex-direction: column;
    text-align: center;
    padding: 20px 0;
  }
  .text-side {
    margin-bottom: 10px;
  }
  .cta-orange {
    width: 100%;
    max-width: 400px;
  }
}

@media (max-width: 480px) {
  .time-num {
    font-size: 1.8rem;
    padding: 10px 14px;
    min-width: 65px;
  }
}
</style>
