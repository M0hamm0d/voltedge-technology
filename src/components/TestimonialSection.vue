<script setup>
import { PhUser } from "@phosphor-icons/vue";
</script>
<template>
  <section class="trust-bento-section">
    <div class="container">
      <div class="header">
        <div class="mini-badge">
          <span class="bracket">[</span> Testimonials
          <span class="bracket">]</span>
        </div>
        <h2 class="title">Results that speak volume</h2>
        <p class="subtitle">
          Join thousands of tech enthusiasts who trust the VoltEdge ecosystem.
        </p>
      </div>

      <div class="bento-grid">
        <div class="card card-large">
          <h3 class="stat">98%</h3>
          <p class="stat-desc">Customer Satisfaction Rate</p>
          <div class="quote-icon">“</div>
          <p class="testimonial-text">
            "VoltEdge isn't just a store; it's a tech partner. Their delivery
            speed and after-sales warranty support are unmatched in the Nigerian
            market."
          </p>
          <div class="user-info">
            <div class="avatar">
              <PhUser :size="28" />
            </div>
            <div class="user-details">
              <strong>Abdullah Yusuf</strong>
              <span>Full Stack Developer</span>
            </div>
          </div>
        </div>

        <div class="card card-medium">
          <h3 class="stat">24h</h3>
          <p class="stat-desc">Average delivery time in Lagos</p>
          <div class="quote-icon">“</div>
          <p class="testimonial-text">
            "Got my NovaBook Air in less than a day. Superb service!"
          </p>
          <div class="user-info">
            <div class="avatar">
              <PhUser :size="28" />
            </div>
            <div class="user-details">
              <strong>Chioma A.</strong>
              <span>Digital Marketer</span>
            </div>
          </div>
        </div>

        <div class="card card-small white">
          <div class="quote-icon small">“</div>
          <p class="testimonial-text small">
            "The secure payment options gave me peace of mind for my high-end
            purchases."
          </p>
          <div class="user-info">
            <div class="avatar mini">
              <PhUser :size="28" />
            </div>
            <div class="user-details">
              <strong>Tunde J.</strong>
            </div>
          </div>
        </div>

        <div class="card card-small dark">
          <div class="quote-icon small orange">“</div>
          <p class="testimonial-text small">
            "Authentic gadgets only. Finally, a store I can trust."
          </p>
          <div class="user-info">
            <div class="avatar mini">
              <PhUser :size="28" />
            </div>
            <div class="user-details">
              <strong class="white-text">Fatima B.</strong>
            </div>
          </div>
        </div>
      </div>

      <div class="bento-footer">
        <div class="client-count">50,000+ Satisfied customers</div>
        <div class="star-rating">⭐⭐⭐⭐⭐ 4.9/5 Based on reviews</div>
        <button class="view-all-btn">View all reviews ↗</button>
      </div>
    </div>
  </section>
</template>

<style scoped>
@import url("https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;600;700;800&display=swap");

.trust-bento-section {
  padding: 120px 5%;
  background: #fcfcfc;
  font-family: "Plus Jakarta Sans", sans-serif;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
}

/* --- HEADER STYLES --- */
.header {
  text-align: center;
  margin-bottom: 80px;
}
.mini-badge {
  color: #007aff;
  font-weight: 700;
  font-size: 0.8rem;
  text-transform: uppercase;
  margin-bottom: 20px;
}
.title {
  font-size: clamp(2.5rem, 5vw, 3.5rem);
  font-weight: 800;
  color: #1a1c1e;
  letter-spacing: -0.05em;
}
.subtitle {
  color: #64748b;
  font-size: 1.1rem;
  margin-top: 15px;
}

/* --- BENTO GRID LAYOUT --- */
.bento-grid {
  display: grid;
  grid-template-columns: 1.2fr 1fr 1fr;
  grid-template-rows: auto auto;
  gap: 24px;
}

.card {
  background: #ffffff;
  border-radius: 32px;
  padding: 40px;
  border: 1px solid #f1f1f1;
  display: flex;
  flex-direction: column;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.02);
  transition: transform 0.3s ease;
}

.card:hover {
  transform: translateY(-5px);
}

/* --- GRID ASSIGNMENTS --- */
.card-large {
  grid-row: 1 / 3;
} /* Spans two rows */
.card-medium {
  grid-column: 2 / 4;
} /* Spans two columns */

.card.dark {
  background: #1a1c1e;
  color: #ffffff;
}

/* --- CARD CONTENT --- */
.stat {
  font-size: 4rem;
  font-weight: 800;
  color: #1a1c1e;
  letter-spacing: -0.05em;
  line-height: 1;
}
.card.dark .stat {
  color: #ffffff;
}
.stat-desc {
  color: #007aff;
  font-weight: 700;
  font-size: 1rem;
  margin-bottom: 30px;
}

.quote-icon {
  font-size: 4rem;
  color: #007aff;
  font-family: serif;
  height: 40px;
  line-height: 1;
  margin-bottom: 10px;
}
.quote-icon.orange {
  color: #ff5c00;
}

.testimonial-text {
  font-size: 1.1rem;
  line-height: 1.6;
  color: #475569;
  margin-bottom: 40px;
  font-weight: 500;
}
.card.dark .testimonial-text {
  color: #94a3b8;
}

.user-info {
  display: flex;
  align-items: center;
  gap: 15px;
  margin-top: auto;
}
.avatar {
  width: 45px;
  height: 45px;
  border-radius: 50%;
  background: #e2e8f0;
  display: flex;
  justify-content: center;
  align-items: center;
}
.user-details strong {
  display: block;
  font-size: 1rem;
  color: #1a1c1e;
}
.card.dark .user-details strong {
  color: #ffffff;
}
.user-details span {
  font-size: 0.85rem;
  color: #64748b;
}

/* --- FOOTER AREA --- */
.bento-footer {
  margin-top: 60px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-top: 1px solid #f1f1f1;
  padding-top: 30px;
}

.view-all-btn {
  padding: 12px 24px;
  background: #ffffff;
  border: 1px solid #e2e8f0;
  border-radius: 12px;
  font-weight: 700;
  cursor: pointer;
}

/* Mobile Responsive */
@media (max-width: 968px) {
  .bento-grid {
    grid-template-columns: 1fr;
  }
  .card-large,
  .card-medium {
    grid-column: auto;
    grid-row: auto;
  }
}
</style>
