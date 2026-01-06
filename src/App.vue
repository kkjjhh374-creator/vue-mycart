<script setup>
import { ref, computed } from 'vue'

const products = ref([
  { id: 1, name: '노트북', price: 1500000, quantity: 1 },
  { id: 2, name: '마우스', price: 30000, quantity: 0 },
  { id: 3, name: '키보드', price: 80000, quantity: 0 },
])
// Computed 1: 총 상품 수
const totalItems = computed(() => {
  return products.value.reduce((sum, product) => {
    return sum + product.quantity
  }, 0)
})
// Computed 2: 상품 금액 합계
const subtotal = computed(() => {
  return products.value.reduce((sum, product) => {
    return sum + product.price * product.quantity
  }, 0)
})
// Computed 3: 무료 배송 여부 (5만원 이상)
const isFreeShipping = computed(() => {
  return subtotal.value >= 50000
})
// Computed 4: 배송비
const shippingCost = computed(() => {
  return isFreeShipping.value ? 0 : 3000
})
// Computed 5: 무료 배송까지 남은 금액
const freeShippingRemaining = computed(() => {
  return Math.max(0, 50000 - subtotal.value)
})
// Computed 6: 할인 금액 (10만원 이상 구매 시 5% 할인)
const discount = computed(() => {
  return subtotal.value >= 100000 ? Math.floor(subtotal.value * 0.05) : 0
})
// Computed 7: 최종 금액
const finalTotal = computed(() => {
  return subtotal.value + shippingCost.value - discount.value
})
// 수량 증가
const increaseQuantity = (id) => {
  const product = products.value.find((p) => p.id === id)
  if (product) {
    product.quantity++
  }
}
// 수량 감소
const decreaseQuantity = (id) => {
  const product = products.value.find((p) => p.id === id)
  if (product && product.quantity > 0) {
    product.quantity--
  }
}
</script>

<template>
  <div class="shopping-cart">
    <h2>쇼핑카트</h2>
    <!-- 상품 목록-->
    <div class="products">
      <h3>상품 목록</h3>
      <div v-for="product in products" :key="product.id" class="product-item">
        <div class="product-info">
          <strong>{{ product.name }}</strong>
          <span class="price">{{ product.price.toLocaleString() }}원</span>
        </div>
        <div class="quantity-control">
          <button @click="decreaseQuantity(product.id)">-</button>
          <span class="quantity">{{ product.quantity }}</span>
          <button @click="increaseQuantity(product.id)">+</button>
        </div>
      </div>
    </div>
    <!-- 계산 결과 (Computed) -->
    <div class="summary">
      <h3>주문 요약</h3>
      <div class="summary-item">
        <span>총 상품 수:</span>
        <strong>{{ totalItems }}개</strong>
      </div>
      <div class="summary-item">
        <span>상품 금액:</span>
        <strong>{{ subtotal.toLocaleString() }}원</strong>
      </div>
      <div class="summary-item">
        <span>배송비:</span>
        <strong :class="{ free: isFreeShipping }">
          {{ shippingCost.toLocaleString() }}원
          <span v-if="isFreeShipping" class="badge">무료</span>
        </strong>
      </div>
      <div class="summary-item">
        <span>할인:</span>
        <strong class="discount">-{{ discount.toLocaleString() }}원</strong>
      </div>
      <div class="summary-item total">
        <span>최종 금액:</span>
        <strong class="total-price">{{ finalTotal.toLocaleString() }}원</strong>
      </div>
      <p v-if="!isFreeShipping" class="free-shipping-message">
        {{ freeShippingRemaining.toLocaleString() }}원 더 구매하시면 무료 배송!
      </p>
      <button class="checkout-btn">결제하기</button>
    </div>
  </div>
</template>

<style scoped>
header {
  line-height: 1.5;
  max-height: 100vh;
}

.logo {
  display: block;
  margin: 0 auto 2rem;
}

nav {
  width: 100%;
  font-size: 12px;
  text-align: center;
  margin-top: 2rem;
}

nav a.router-link-exact-active {
  color: var(--color-text);
}

nav a.router-link-exact-active:hover {
  background-color: transparent;
}

nav a {
  display: inline-block;
  padding: 0 1rem;
  border-left: 1px solid var(--color-border);
}

nav a:first-of-type {
  border: 0;
}

@media (min-width: 1024px) {
  header {
    display: flex;
    place-items: center;
    padding-right: calc(var(--section-gap) / 2);
  }

  .logo {
    margin: 0 2rem 0 0;
  }

  header .wrapper {
    display: flex;
    place-items: flex-start;
    flex-wrap: wrap;
  }

  nav {
    text-align: left;
    margin-left: -1rem;
    font-size: 1rem;

    padding: 1rem 0;
    margin-top: 1rem;
  }
}
</style>
