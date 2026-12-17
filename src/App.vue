
<script setup>
import { ref, computed, onMounted } from 'vue'

const API_URL = 'https://m01042837-after-school.onrender.com'

const lessons = ref([])
const cart = ref([])
const showCart = ref(false)
const customerName = ref('')
const customerPhone = ref('')
const orderMessage = ref('')
const formError = ref('')
const loading = ref(true)
const submitting = ref(false)
const sortBy = ref('subject')
const sortOrder = ref('asc')

async function loadLessons() {
  try {
    const response = await fetch(`${API_URL}/lessons`)

    if (!response.ok) {
      throw new Error('Could not retrieve lessons')
    }

    lessons.value = await response.json()
    formError.value = ''
  } catch (error) {
    formError.value = 'Could not connect to the server. Please try again.'
    console.error(error)
  } finally {
    loading.value = false
  }
}

onMounted(loadLessons)

const sortedLessons = computed(() => {
  return [...lessons.value].sort((a, b) => {
    let result = 0

    if (sortBy.value === 'price' || sortBy.value === 'spaces') {
      result = a[sortBy.value] - b[sortBy.value]
    } else {
      result = a[sortBy.value].localeCompare(b[sortBy.value])
    }

    return sortOrder.value === 'asc' ? result : -result
  })
})

function addToCart(lesson) {
  if (lesson.spaces > 0) {
    lesson.spaces--
    cart.value.push(lesson)
    formError.value = ''
    orderMessage.value = ''
  }
}

function removeFromCart(index) {
  const lesson = cart.value[index]
  lesson.spaces++
  cart.value.splice(index, 1)
  formError.value = ''
}

function validateCheckout() {
  formError.value = ''
  orderMessage.value = ''

  if (cart.value.length === 0) {
    formError.value = 'Your shopping cart is empty.'
    return false
  }

  if (!/^[A-Za-z ]+$/.test(customerName.value.trim())) {
    formError.value = 'Name must contain letters only.'
    return false
  }

  if (!/^[0-9]+$/.test(customerPhone.value.trim())) {
    formError.value = 'Phone number must contain digits only.'
    return false
  }

  return true
}

async function placeOrder() {
  if (!validateCheckout() || submitting.value) return

  submitting.value = true

  try {
    const groupedLessons = Object.values(
      cart.value.reduce((groups, lesson) => {
        if (!groups[lesson.id]) {
          groups[lesson.id] = {
            id: lesson.id,
            quantity: 0
          }
        }

        groups[lesson.id].quantity++
        return groups
      }, {})
    )

    const response = await fetch(`${API_URL}/orders`, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({
        customerName: customerName.value.trim(),
        customerPhone: customerPhone.value.trim(),
        lessons: groupedLessons
      })
    })

    const result = await response.json()

    if (!response.ok) {
      throw new Error(result.error || 'Could not place order')
    }

    cart.value = []
    customerName.value = ''
    customerPhone.value = ''
    orderMessage.value = 'Thank you! Your order has been placed successfully.'
    formError.value = ''

    await loadLessons()
  } catch (error) {
    formError.value = error.message
    await loadLessons()
    console.error(error)
  } finally {
    submitting.value = false
  }
}

const cartTotal = computed(() => {
  return cart.value.reduce((total, lesson) => total + lesson.price, 0)
})
</script>

<template>
  <div class="app">
    <header class="site-header">
      <div class="container">
        <a href="/" class="brand">
          <span class="brand-icon">C</span>
          <span>ClassHub</span>
        </a>

        <nav class="navigation">
          <a href="#lessons">Explore Classes</a>
          <a href="#about">About</a>
        </nav>

        <button
          class="cart-button"
          type="button"
          :disabled="cart.length === 0"
          @click="showCart = !showCart"
        >
          🛒 Shopping Cart ({{ cart.length }})
        </button>
      </div>
    </header>

    <main>
      <section class="hero">
        <div class="container">
          <span class="eyebrow">LEARN · EXPLORE · GROW</span>
          <h1>
            Discover something
            <span>new after school.</span>
          </h1>
          <p>
            Explore exciting classes and activities designed
            to help students develop new skills and interests.
          </p>
          <a href="#lessons" class="primary-button">
            Explore classes
          </a>
        </div>
      </section>

      <!-- Shopping cart -->
      <section v-if="showCart" class="cart-section">
        <div class="container">
          <h2>🛒 Your Shopping Cart</h2>

          <p v-if="cart.length === 0">
            Your cart is empty.
          </p>

          <div
            v-for="(lesson, index) in cart"
            :key="index"
            class="cart-item"
          >
            <h3>{{ lesson.subject }}</h3>
            <p>{{ lesson.location }}</p>
            <strong>£{{ lesson.price }}</strong>

            <button type="button" @click="removeFromCart(index)">
              Remove
            </button>
          </div>

          <h3>Total: £{{ cartTotal }}</h3>

          <div v-if="cart.length > 0" class="checkout-form">
            <h3>Checkout</h3>

            <label for="customerName">Full Name</label>
            <input
              id="customerName"
              v-model="customerName"
              type="text"
              placeholder="Enter your full name"
            >

            <label for="customerPhone">Phone Number</label>
            <input
              id="customerPhone"
              v-model="customerPhone"
              type="tel"
              placeholder="Enter your phone number"
            >

            <button type="button" @click="placeOrder" :disabled="submitting">
              {{ submitting ? 'Placing order...' : 'Place Order' }}
            </button>
          </div>

          <p v-if="formError" class="error-message">{{ formError }}</p>
          <p v-if="orderMessage" class="success-message">{{ orderMessage }}</p>
        </div>
      </section>

      <section v-if="orderMessage && !showCart" class="status-section">
        <div class="container">
          <p class="success-message">{{ orderMessage }}</p>
        </div>
      </section>

      <!-- Lessons -->
      <section id="lessons" class="lessons-section">
        <div class="container">
          <h2>Explore our classes</h2>
          <p>Find the right activity for your interests.</p>

          <p v-if="loading">Loading classes...</p>
          <p v-else-if="lessons.length === 0">
            No classes are currently available.
          </p>

          <div v-if="lessons.length > 0" class="sorting-controls">
            <label for="sortBy">Sort lessons by:</label>

            <select id="sortBy" v-model="sortBy">
              <option value="subject">Subject</option>
              <option value="location">Location</option>
              <option value="price">Price</option>
              <option value="spaces">Available spaces</option>
            </select>

            <select v-model="sortOrder" aria-label="Sort order">
              <option value="asc">Ascending</option>
              <option value="desc">Descending</option>
            </select>
          </div>

          <div class="lesson-grid">
            <article
              v-for="lesson in sortedLessons"
              :key="lesson.id"
              class="lesson-card"
            >
              <div class="lesson-icon">{{ lesson.image }}</div>
              <h3>{{ lesson.subject }}</h3>
              <p>Location: {{ lesson.location }}</p>

              <div class="lesson-details">
                <strong>£{{ lesson.price }}</strong>
                <span>{{ lesson.spaces }} spaces available</span>
              </div>

              <button
                type="button"
                :disabled="lesson.spaces === 0"
                @click="addToCart(lesson)"
              >
                {{ lesson.spaces === 0 ? 'Fully Booked' : 'Add to Cart' }}
              </button>
            </article>
          </div>
        </div>
      </section>
    </main>
  </div>
</template>

<style scoped>
.app {
  min-height: 100vh;
  background: #f8fafc;
  color: #172033;
}

.container {
  width: min(1120px, calc(100% - 40px));
  margin: 0 auto;
}

.site-header {
  background: white;
  border-bottom: 1px solid #e2e8f0;
}

.site-header .container {
  min-height: 76px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 24px;
}

.brand {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 21px;
  font-weight: 750;
  text-decoration: none;
  color: #172033;
}

.brand-icon {
  display: grid;
  place-items: center;
  width: 36px;
  height: 36px;
  color: white;
  background: #3157d5;
  border-radius: 10px;
}

.navigation {
  display: flex;
  gap: 28px;
  color: #64748b;
  font-size: 14px;
}

.navigation a {
  text-decoration: none;
}

.cart-button {
  padding: 11px 16px;
  border: 1px solid #e2e8f0;
  border-radius: 8px;
  background: white;
  color: #64748b;
  cursor: pointer;
}

.cart-button:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.hero {
  padding: 90px 0;
  background: #eef2ff;
}

.eyebrow {
  color: #3157d5;
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 2px;
}

.hero h1 {
  max-width: 680px;
  margin: 22px 0;
  font-size: clamp(38px, 6vw, 64px);
  line-height: 1.1;
  letter-spacing: -2px;
  color: #172033;
}

.hero h1 span {
  display: block;
  color: #3157d5;
}

.hero p {
  max-width: 550px;
  color: #64748b;
  line-height: 1.8;
}

.primary-button {
  display: inline-block;
  margin-top: 18px;
  padding: 14px 22px;
  border-radius: 8px;
  background: #3157d5;
  color: white;
  font-weight: 600;
  text-decoration: none;
}

.lessons-section {
  padding: 65px 0;
  background: #f8fafc;
}

.lessons-section h2 {
  margin-bottom: 8px;
  font-size: 30px;
  color: #172033;
}

.lessons-section > .container > p {
  color: #64748b;
}

.sorting-controls {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-top: 24px;
  flex-wrap: wrap;
}

.sorting-controls select {
  padding: 10px 14px;
  border: 1px solid #e2e8f0;
  border-radius: 8px;
  background: white;
  color: #172033;
}

.lesson-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 22px;
  margin-top: 30px;
}

.lesson-card {
  padding: 24px;
  background: white;
  border: 1px solid #e2e8f0;
  border-radius: 12px;
}

.lesson-icon {
  font-size: 36px;
}

.lesson-card h3 {
  margin: 16px 0 8px;
  color: #172033;
}

.lesson-card p {
  color: #64748b;
  font-size: 14px;
}

.lesson-details {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 10px;
  margin: 20px 0;
}

.lesson-details strong {
  color: #3157d5;
  font-size: 20px;
}

.lesson-details span {
  color: #64748b;
  font-size: 12px;
}

.lesson-card button,
.checkout-form button,
.cart-item button {
  padding: 12px;
  border: none;
  border-radius: 8px;
  background: #3157d5;
  color: white;
  cursor: pointer;
}

.lesson-card button {
  width: 100%;
}

.lesson-card button:disabled,
.checkout-form button:disabled {
  background: #cbd5e1;
  color: #475569;
  cursor: not-allowed;
}

.cart-section {
  padding: 40px 0;
  background: white;
}

.cart-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  padding: 16px 0;
  border-bottom: 1px solid #e2e8f0;
}

.cart-item p {
  color: #64748b;
}

.checkout-form {
  display: grid;
  gap: 12px;
  max-width: 420px;
  margin-top: 24px;
}

.checkout-form input {
  padding: 12px;
  border: 1px solid #e2e8f0;
  border-radius: 8px;
}

.error-message {
  color: #b91c1c;
  margin-top: 12px;
}

.success-message {
  color: #15803d;
  margin-top: 12px;
}

.status-section {
  padding: 12px 0;
  background: white;
}

@media (max-width: 800px) {
  .lesson-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 550px) {
  .lesson-grid {
    grid-template-columns: 1fr;
  }

  .navigation {
    display: none;
  }

  .hero {
    padding: 65px 0;
  }

  .cart-item {
    flex-wrap: wrap;
  }
}
</style>
