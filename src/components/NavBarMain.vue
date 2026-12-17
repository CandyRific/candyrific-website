<script setup>
import { ref, watch } from 'vue'
import { RouterLink, useRoute } from 'vue-router'

import image from '../assets/candyrific_logo.png'

const route = useRoute()
const isMenuOpen = ref(false)
const menuToggle = ref(null)

const toggleMenu = () => {
  isMenuOpen.value = !isMenuOpen.value
}

const closeMenu = () => {
  isMenuOpen.value = false
}

const handleEscape = () => {
  if (!isMenuOpen.value) return

  closeMenu()
  menuToggle.value?.focus()
}

watch(() => route.fullPath, closeMenu)
</script>

<template>
  <div class="nav-container" @keydown.esc="handleEscape">
    <div class="logo-container">
      <RouterLink to="/" aria-label="CandyRific home" @click="closeMenu">
        <img :src="image" alt="CandyRific" />
      </RouterLink>
    </div>

    <button
      ref="menuToggle"
      type="button"
      class="menu-toggle"
      :class="{ 'is-open': isMenuOpen }"
      :aria-expanded="isMenuOpen"
      :aria-label="isMenuOpen ? 'Close menu' : 'Open menu'"
      aria-controls="main-navigation"
      @click="toggleMenu"
    >
      <span class="hamburger-icon" aria-hidden="true">
        <span></span>
        <span></span>
        <span></span>
      </span>
    </button>

    <nav
      id="main-navigation"
      aria-label="Main navigation"
      class="main-navigation"
      :class="{ 'is-open': isMenuOpen }"
    >
      <ul class="nav-items">
        <li>
          <RouterLink to="/about" class="main-nav-link" @click="closeMenu">
            ABOUT US
          </RouterLink>
        </li>

        <li>
          <RouterLink to="/products" class="main-nav-link" @click="closeMenu">
            PRODUCTS
          </RouterLink>
        </li>

        <li>
          <RouterLink to="/contact" class="main-nav-link" @click="closeMenu">
            CONTACT US
          </RouterLink>
        </li>
      </ul>
    </nav>
  </div>
</template>

<style scoped>
.nav-container {
  position: relative;
  z-index: 10;
  box-sizing: border-box;
  width: 100%;
  padding: 1rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
  background-color: white;
  border-top: 4px solid transparent;
  border-image: linear-gradient(
    90deg,
    #703795 0%,
    #F04D86 50%,
    #01AEF0 100%
  ) 1;
  box-shadow: 0 2px 8px rgb(0 0 0 / 20%);
}

.logo-container {
  display: flex;
  align-items: center;
}

.logo-container a {
  display: flex;
  align-items: center;
}

.logo-container img {
  width: 140px;
  height: auto;
  margin-top: 5px;
  display: block;
}

.menu-toggle {
  display: flex;
  justify-content: center;
  align-items: center;
  width: 48px;
  height: 48px;
  padding: 0;
  border: none;
  border-radius: 5px;
  background-color: #703795;
  color: white;
  cursor: pointer;
  transition: background-color 0.2s ease;
}

.menu-toggle.is-open {
  background-color: #F04D86;
}

.hamburger-icon {
  position: relative;
  display: block;
  width: 24px;
  height: 20px;
}

.hamburger-icon span {
  position: absolute;
  left: 0;
  display: block;
  width: 100%;
  height: 3px;
  border-radius: 4px;
  background-color: currentColor;
  transition: transform 0.2s ease, opacity 0.2s ease;
}

.hamburger-icon span:nth-child(1) {
  top: 0;
}

.hamburger-icon span:nth-child(2) {
  top: 8.5px;
}

.hamburger-icon span:nth-child(3) {
  top: 17px;
}

.menu-toggle.is-open .hamburger-icon span:nth-child(1) {
  transform: translateY(8.5px) rotate(45deg);
}

.menu-toggle.is-open .hamburger-icon span:nth-child(2) {
  opacity: 0;
}

.menu-toggle.is-open .hamburger-icon span:nth-child(3) {
  transform: translateY(-8.5px) rotate(-45deg);
}

.main-navigation {
  display: none;
  position: absolute;
  top: 100%;
  left: 0;
  right: 0;
  padding: 0.75rem 1rem 1rem;
  background-color: white;
  border-top: 3px solid #F04D86;
  border-radius: 0 0 1rem 1rem;
  box-shadow: 0 8px 16px rgb(0 0 0 / 12%);
}

.main-navigation.is-open {
  display: block;
}

.nav-items {
  display: flex;
  flex-direction: column;
  gap: 0.35rem;
  list-style: none;
  padding: 0;
  margin: 0;
}

.main-nav-link {
  display: block;
  padding: 0.85rem 1rem;
  color: #703795;
  font-family: 'Fredoka', sans-serif;
  font-size: 1.2rem;
  font-weight: 600;
  text-decoration: none;
  border-radius: 8px;
  transition: background-color 0.2s ease, color 0.2s ease;
}

@media (hover: hover) {
  .menu-toggle:hover,
  .main-nav-link:hover {
    color: white;
    background-color: #F04D86;
  }
}

.menu-toggle:focus-visible,
.main-nav-link:focus-visible,
.logo-container a:focus-visible {
  outline: 3px solid #01AEF0;
  outline-offset: 4px;
}

@media (min-width: 768px) {
  .nav-container {
    padding: 1.5rem;
    justify-content: flex-start;
  }

  .logo-container img {
    width: 200px;
    margin-top: 0;
  }

  .menu-toggle {
    display: none;
  }

  .main-navigation {
    display: block;
    position: static;
    padding: 0;
    background-color: transparent;
    border: none;
    border-radius: 0;
    box-shadow: none;
    margin-left: 40px;
  }

  .nav-items {
    flex-direction: row;
    gap: clamp(1.25rem, 3vw, 3rem);
    align-items: center;
  }

  .main-nav-link {
    padding: 0.3rem;
    font-size: x-large;
    white-space: nowrap;
    border-radius: 5px;
  }
}

@media (prefers-reduced-motion: reduce) {
  .menu-toggle,
  .hamburger-icon span,
  .main-nav-link {
    transition: none;
  }
}
</style>