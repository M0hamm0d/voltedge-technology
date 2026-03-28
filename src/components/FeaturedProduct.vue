<script setup>
// Use Phosphor Icons: ph-duotone or ph-bold look very premium in tech
import { ref } from "vue";
import { PhHeart, PhShoppingCartSimple } from "@phosphor-icons/vue";

const products = ref([
  {
    name: "VoltEdge X Pro Smartphone",
    price: "₦485,000",
    rating: 4.8,
    badge: "Best Seller 🔥",
    image: "/gaminggears.webp",
  },
  {
    name: "NovaBook Air 14",
    price: "₦720,000",
    rating: 4.6,
    badge: "New Arrival ✨",
    image: "/smartphones.webp",
  },
  {
    name: "Pulse Wireless Earbuds",
    price: "₦45,000",
    rating: 4.7,
    image: "laptops.webp",
  },
  //   {
  //     name: "VoltEdge Smartwatch S2",
  //     price: "₦95,000",
  //     rating: 4.5,
  //     image: "/smartwatch.webp",
  //   },
]);
</script>

<template>
  <section class="featured-products-section">
    <div class="container">
      <div class="header-box">
        <h2 class="title">Latest <span class="highlight">Innovations</span></h2>
        <a href="/shop" class="view-all-link">
          View All Innovations
          <i class="ph-bold ph-arrow-right arrow-icon"></i>
        </a>
      </div>

      <div class="product-grid">
        <div
          class="product-card"
          v-for="(product, index) in products"
          :key="index"
        >
          <div class="image-area">
            <img :src="product.image" :alt="product.name" class="product-img" />
            <div class="visual-glow"></div>

            <div v-if="product.badge" class="product-badge">
              <span class="badge-text">{{ product.badge }}</span>
              <div class="badge-glow"></div>
            </div>

            <button class="wishlist-btn">
              <PhHeart :size="32" />
            </button>
          </div>

          <div class="product-details">
            <h3 class="product-name">{{ product.name }}</h3>

            <div class="meta-row">
              <p class="price">{{ product.price }}</p>
              <div class="rating">
                <i class="ph-fill ph-star star-icon"></i>
                <span class="rating-num">{{ product.rating }}</span>
              </div>
            </div>

            <div class="quick-add-group">
              <button class="add-to-cart-btn">
                <span>Add to Cart</span>
                <span><PhShoppingCartSimple :size="24" color="#ffffff" /></span>
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
@import url("https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;600;700;800&display=swap");

.featured-products-section {
  padding: 100px 5%;
  background: #ffffff; /* Clean white canvas */
  font-family: "Plus Jakarta Sans", sans-serif;
}

.container {
  max-width: 1300px;
  margin: 0 auto;
}

.header-box {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 70px;
}

.title {
  font-size: clamp(2rem, 5vw, 3rem);
  font-weight: 800;
  color: #1a1c1e; /* Secondary: Dark Slate */
  letter-spacing: -0.04em;
  line-height: 1.1;
}

.title span {
  color: #007aff; /* Primary: Electric Blue */
}

.view-all-link {
  display: flex;
  align-items: center;
  gap: 12px;
  font-weight: 700;
  color: #007aff; /* Active color */
  text-decoration: none;
  font-size: 1rem;
  letter-spacing: -0.01em;
  transition: all 0.3s ease;
}

.arrow-icon {
  font-size: 1.2rem;
  transition: transform 0.3s ease;
}

.view-all-link:hover .arrow-icon {
  transform: translateX(8px);
}

/* --- THE GRID --- */
.product-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 30px;
}

.product-card {
  background: #ffffff;
  border: 1px solid rgba(226, 232, 240, 0.7);
  border-radius: 28px;
  padding: 15px;
  display: flex;
  flex-direction: column;
  transition: all 0.5s cubic-bezier(0.175, 0.885, 0.32, 1.275);
  position: relative;
  overflow: hidden;
}

.product-card:hover {
  transform: translateY(-10px) scale(1.01);
  box-shadow: 0 30px 60px rgba(0, 122, 255, 0.08);
  border-color: rgba(0, 122, 255, 0.2);
}

/* --- IMAGE AREA & GLOW --- */
.image-area {
  width: 100%;
  aspect-ratio: 1 / 1; /* Key for consistent cards */
  background: #f8fafc; /* Subtle light gray */
  border-radius: 20px;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
  overflow: hidden;
}

.product-img {
  width: 80%;
  height: auto;
  object-fit: contain;
  transition: transform 0.5s ease;
  z-index: 2;
}

/* Subtle cyan glow behind the image (Deep Tech vibe) */
.visual-glow {
  position: absolute;
  width: 100%;
  height: 100%;
  background: radial-gradient(
    circle at center,
    rgba(0, 237, 255, 0.15),
    rgba(255, 255, 255, 0) 70%
  );
  filter: blur(30px);
  z-index: 1;
}

.product-card:hover .product-img {
  transform: scale(1.05) rotate(3deg);
}

/* --- FLOATING ELEMENTS --- */
.wishlist-btn {
  position: absolute;
  top: 15px;
  right: 15px;
  width: 40px;
  height: 40px;
  background: rgba(255, 255, 255, 0.7);
  backdrop-filter: blur(10px);
  border-radius: 50%;
  border: 1px solid rgba(255, 255, 255, 0.3);
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  z-index: 10;
  transition: background 0.3s ease;
}

.wishlist-icon {
  font-size: 1.2rem;
  color: #1a1c1e;
  transition: all 0.3s ease;
}

.wishlist-btn:hover .wishlist-icon {
  color: #ff4136; /* Red for love */
  font-variation-settings: "FILL" 1; /* Turn to ph-fill */
}

/* Sales Badge - Orange urgency */
.product-badge {
  position: absolute;
  top: 15px;
  left: 15px;
  padding: 6px 14px;
  border-radius: 100px;
  font-size: 0.7rem;
  font-weight: 700;
  text-transform: uppercase;
  color: #ff5c00; /* Accent: Orange urgency */
  background: rgba(255, 92, 0, 0.08);
  border: 1px solid rgba(255, 92, 0, 0.2);
  display: flex;
  align-items: center;
  gap: 6px;
  z-index: 10;
}

/* --- PRODUCT DETAILS & INTERACTION --- */
.product-details {
  padding: 20px 5px 5px;
  display: flex;
  flex-direction: column;
  flex: 1;
}

.product-name {
  font-size: 1.1rem;
  font-weight: 700;
  color: #1a1c1e;
  margin-bottom: 12px;
  letter-spacing: -0.01em;
  line-height: 1.4;
  height: 3.1rem; /* Limit to two lines of text */
  overflow: hidden;
}

.meta-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: auto; /* Push to bottom */
}

.price {
  font-size: 1.4rem;
  font-weight: 800;
  color: #1a1c1e; /* Primary price */
  letter-spacing: -1px;
}

.rating {
  display: flex;
  align-items: center;
  gap: 6px;
}

.star-icon {
  font-size: 1rem;
  color: #facc15; /* Yellow */
}

.rating-num {
  font-size: 0.9rem;
  color: #64748b;
  font-weight: 600;
}

/* --- QUICK ADD SLIDE-UP GROUP --- */
.quick-add-group {
  position: absolute;
  bottom: 0;
  left: 0;
  width: 100%;
  padding: 20px 0px 10px;
  background: linear-gradient(to top, #ffffff, rgba(255, 255, 255, 0));
  transform: translateY(100%); /* Hidden by default */
  transition: transform 0.5s ease;
  z-index: 15;
}

.product-card:hover .quick-add-group {
  transform: translateY(0%);
}

.add-to-cart-btn {
  width: 100%;
  padding: 18px;
  background: #007aff; /* Primary: Electric Blue */
  color: #fff;
  border: none;
  border-radius: 14px;
  font-weight: 700;
  font-size: 1rem;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 10px 25px rgba(0, 122, 255, 0.25);
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 6px;
}

.add-to-cart-btn:hover {
  transform: translateY(-3px);
  box-shadow: 0 15px 35px rgba(0, 122, 255, 0.4);
}
</style>
