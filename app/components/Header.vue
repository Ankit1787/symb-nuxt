<template>
  <header class="site-header">
    <NuxtLink to="/" class="brand" aria-label="uteach home">
      <img src="/assets/logo.png" alt="logo" width="103" height="35" />
     
    </NuxtLink>
    <nav class="main-nav" aria-label="Main navigation">
      <NuxtLink to="/products">Products</NuxtLink>
      <a href="#solutions">Solutions</a>
      <a href="#pricing">Pricing</a>
      <a href="#resources">Resources </a>
    </nav>
    <div class="header-actions">
      <a href="#login" class="login-link">Log In</a>
      <a href="#signup" class="outline-button">Sign Up Now</a>
    </div>
    <button class="menu-button" aria-label="Open navigation">
      <span></span><span></span><span></span>
    </button>
  </header>
</template>

<style scoped>
.site-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 32px;
  padding: 24px 80px;
  color: #0f172a;
  background: #fff;
}

.brand {
  display: inline-flex;
  align-items: center;
  gap: 2px;
  color: inherit;
  font-size: 32px;
  font-weight: 800;
  line-height: 1.1;
  text-decoration: none;
}

.brand-mark {
  width: 21px;
  height: 21px;
  border: 5px solid #ea580c;
  border-top-color: transparent;
  border-right-color: transparent;
  border-radius: 50%;
  transform: rotate(-45deg);
}

.main-nav,
.header-actions {
  display: flex;
  align-items: center;
  gap: 40px;
}

.main-nav {
  flex: 1;
  margin-left: 8px;
}

.main-nav a,
.login-link {
  color: #0f172a;
  font-size: 16px;
  font-weight: 600;
  line-height: 24px;
  text-decoration: none;
}

.outline-button {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-height: 48px;
  padding: 10px 28px;
  border: 2px solid #0f172a;
  border-radius: 8px;
  color: #0f172a;
  font-size: 16px;
  font-weight: 600;
  text-decoration: none;
}

.menu-button {
  display: none;
  width: 44px;
  height: 44px;
  border: 0;
  background: transparent;
  padding: 10px;
}

.menu-button span {
  display: block;
  height: 2px;
  margin: 5px 0;
  background: #0f172a;
}

@media (max-width: 900px) {
  .site-header { padding: 16px; }
  .main-nav,
  .header-actions { display: none; }
  .menu-button { display: block; }
}
</style>
