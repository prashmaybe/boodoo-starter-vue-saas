<script setup lang="ts">
import { ref, computed, watchEffect } from 'vue';
import { BoodooButton, BoodooCard, BoodooBadge } from 'boodoo/vue';

const route = ref<string>(window.location.hash.replace(/^#/, '') || '/');
const theme = ref<'light' | 'dark'>('light');
const showKey = ref(false);
const resetSent = ref(false);
const profileSaved = ref(false);

const navigate = (next: string) => {
  window.location.hash = next;
  route.value = next;
};

watchEffect(() => {
  document.documentElement.setAttribute('data-boodoo-theme', theme.value);
});

const toggleTheme = () => {
  theme.value = theme.value === 'light' ? 'dark' : 'light';
};

const isAppRoute = computed(() => route.value.startsWith('/app'));

const appNav = [
  { path: '/app', label: 'Dashboard' },
  { path: '/app/projects', label: 'Projects' },
  { path: '/app/team', label: 'Team' },
  { path: '/app/billing', label: 'Billing' },
  { path: '/app/audit-log', label: 'Audit Log' },
  { path: '/app/settings/profile', label: 'Profile Settings' },
  { path: '/app/settings/security', label: 'Security & API Keys' },
  { path: '/app/settings/notifications', label: 'Notifications' },
];
</script>

<template>
  <!-- Authenticated App Shell -->
  <div v-if="isAppRoute" class="d-flex min-vh-100 bg-body">
    <aside class="sidebar border-end p-3 d-none d-lg-flex flex-column" style="width: 250px; flex-shrink: 0;">
      <div class="d-flex align-items-center justify-content-between mb-4">
        <button type="button" class="btn btn-link text-decoration-none fw-bold fs-5 p-0" @click="navigate('/')">BooDoo SaaS</button>
        <BoodooBadge variant="primary">Pro</BoodooBadge>
      </div>
      <nav class="nav flex-column gap-1 flex-grow-1" aria-label="App navigation">
        <button
          v-for="item in appNav"
          :key="item.path"
          type="button"
          class="nav-link text-start border-0 bg-transparent rounded px-3 py-2"
          :class="route === item.path ? 'active fw-semibold bg-primary text-white' : 'text-body'"
          @click="navigate(item.path)"
        >
          {{ item.label }}
        </button>
      </nav>
      <div class="pt-3 border-top">
        <BoodooButton variant="outline-secondary" class="w-100" @click="navigate('/login')">Sign Out</BoodooButton>
      </div>
    </aside>

    <div class="flex-grow-1 d-flex flex-column min-w-0">
      <header class="navbar border-bottom px-4 py-2 d-flex align-items-center justify-content-between">
        <span class="text-body-secondary small">Workspace: Acme Corp</span>
        <BoodooButton variant="outline-secondary" size="sm" @click="toggleTheme">
          {{ theme === 'dark' ? 'Light Mode' : 'Dark Mode' }}
        </BoodooButton>
      </header>

      <main class="p-4 flex-grow-1">
        <div v-if="route === '/app'" class="d-flex flex-column gap-4">
          <h1 class="h3 fw-bold mb-0">Dashboard</h1>
          <div class="row g-4">
            <div class="col-lg-6">
              <BoodooCard class="p-4 h-100">
                <h2 class="h5 fw-semibold mb-3">API Quota</h2>
                <div class="usage-meter">
                  <div class="usage-meter__header"><span>Requests</span><span>84%</span></div>
                  <div class="usage-meter__bar"><div class="usage-meter__fill usage-meter__fill--warning" style="width: 84%"></div></div>
                </div>
              </BoodooCard>
            </div>
            <div class="col-lg-6">
              <BoodooCard class="p-4 h-100">
                <h2 class="h5 fw-semibold mb-2">MRR</h2>
                <p class="h3 fw-bold mb-0">$24,850</p>
              </BoodooCard>
            </div>
          </div>
        </div>

        <div v-else-if="route === '/app/projects'">
          <h1 class="h3 fw-bold mb-4">Projects</h1>
          <BoodooCard class="p-4">
            <button type="button" class="btn btn-link p-0 fw-semibold text-decoration-none" @click="navigate('/app/projects/prj-1')">
              Customer Portal v2
            </button>
          </BoodooCard>
        </div>

        <div v-else-if="route.startsWith('/app/projects/')">
          <button type="button" class="btn btn-link p-0 small text-decoration-none mb-2" @click="navigate('/app/projects')">← Back to Projects</button>
          <h1 class="h3 fw-bold mb-4">Customer Portal v2</h1>
          <BoodooCard class="p-4"><p class="mb-0 text-body-secondary">Compute Quota: 68%</p></BoodooCard>
        </div>

        <div v-else-if="route === '/app/team'">
          <h1 class="h3 fw-bold mb-4">Team Members</h1>
          <BoodooCard class="p-4"><p class="mb-0">Aarav Sharma (aarav@acme.io) — Owner</p></BoodooCard>
        </div>

        <div v-else-if="route === '/app/billing'">
          <h1 class="h3 fw-bold mb-4">Billing &amp; Subscription</h1>
          <BoodooCard class="p-4"><h2 class="h5 fw-bold mb-1">Pro Plan</h2><p class="text-body-secondary mb-0">$49/month</p></BoodooCard>
        </div>

        <div v-else-if="route === '/app/settings/profile'" style="max-width: 640px;">
          <h1 class="h3 fw-bold mb-4">Profile Settings</h1>
          <BoodooCard class="p-4">
            <form class="d-flex flex-column gap-3" @submit.prevent="profileSaved = true">
              <div><label for="v-pf-name" class="form-label">Full Name</label><input id="v-pf-name" name="fullName" type="text" class="form-control" value="Aarav Sharma"></div>
              <BoodooButton type="submit" variant="primary">Save Changes</BoodooButton>
              <p v-if="profileSaved" class="text-success small mb-0">Saved!</p>
            </form>
          </BoodooCard>
        </div>

        <div v-else-if="route === '/app/settings/security'" style="max-width: 680px;">
          <h1 class="h3 fw-bold mb-4">Security &amp; API Keys</h1>
          <BoodooCard class="p-4">
            <div class="api-key-field">
              <label for="vue-api-key" class="visually-hidden">API Key</label>
              <input id="vue-api-key" name="apiKey" :type="showKey ? 'text' : 'password'" class="api-key-field__input" readonly value="bd_live_9f8e7d6c5b4a3210">
              <div class="api-key-field__actions">
                <BoodooButton variant="outline-secondary" size="sm" @click="showKey = !showKey">{{ showKey ? 'Hide' : 'Show' }}</BoodooButton>
              </div>
            </div>
          </BoodooCard>
        </div>

        <div v-else-if="route === '/app/settings/notifications'" style="max-width: 640px;">
          <h1 class="h3 fw-bold mb-4">Notification Preferences</h1>
          <BoodooCard class="p-4">
            <div class="form-check form-switch">
              <input id="v-nt-bill" name="billing" type="checkbox" class="form-check-input" checked>
              <label for="v-nt-bill" class="form-check-label">Billing &amp; invoice alerts</label>
            </div>
          </BoodooCard>
        </div>

        <div v-else-if="route === '/app/audit-log'">
          <h1 class="h3 fw-bold mb-4">Audit Log</h1>
          <BoodooCard class="p-4"><p class="mb-0 font-monospace small">aarav@acme.io — api_key.created — Today, 11:42 AM</p></BoodooCard>
        </div>
      </main>
    </div>
  </div>

  <!-- Public & Auth Views -->
  <div v-else class="min-vh-100 d-flex flex-column bg-body">
    <header class="navbar border-bottom px-4 py-3">
      <div class="container d-flex align-items-center justify-content-between">
        <button type="button" class="btn btn-link text-decoration-none fw-bold fs-4 p-0" @click="navigate('/')">BooDoo SaaS (Vue)</button>
        <nav class="d-flex align-items-center gap-2" aria-label="Primary">
          <BoodooButton variant="outline-secondary" size="sm" @click="navigate('/pricing')">Pricing</BoodooButton>
          <BoodooButton variant="outline-secondary" size="sm" @click="navigate('/changelog')">Changelog</BoodooButton>
          <BoodooButton variant="outline-secondary" size="sm" @click="toggleTheme">{{ theme === 'dark' ? 'Light' : 'Dark' }}</BoodooButton>
          <BoodooButton variant="outline-primary" size="sm" @click="navigate('/login')">Sign In</BoodooButton>
          <BoodooButton variant="primary" size="sm" @click="navigate('/app')">Dashboard</BoodooButton>
        </nav>
      </div>
    </header>

    <main v-if="route === '/'" class="container py-5 text-center flex-grow-1">
      <BoodooBadge variant="primary" class="mb-3">v1.4.2 Vue SaaS Starter</BoodooBadge>
      <h1 class="display-4 fw-bold mb-3">Ship your Vue 3 SaaS with BooDoo</h1>
      <p class="lead text-body-secondary mx-auto mb-4" style="max-width: 620px;">Complete 18-view Vue 3 + TypeScript + BooDoo SaaS starter.</p>
      <BoodooButton variant="primary" size="lg" @click="navigate('/app')">Open Dashboard</BoodooButton>
    </main>

    <main v-else-if="route === '/pricing'" class="container py-5 flex-grow-1">
      <h1 class="display-5 fw-bold text-center mb-5">Pricing</h1>
      <div class="row g-4">
        <div class="col-md-4"><div class="pricing-card h-100"><div class="pricing-card__header"><h2 class="h5 fw-bold mb-1">Starter</h2></div><div class="pricing-card__price"><span>$0</span><span class="pricing-card__period">/month</span></div><BoodooButton variant="outline-primary" class="w-100" @click="navigate('/signup')">Get Started</BoodooButton></div></div>
        <div class="col-md-4"><div class="pricing-card pricing-card--popular h-100"><span class="badge bg-primary pricing-card__badge">Popular</span><div class="pricing-card__header"><h2 class="h5 fw-bold mb-1">Pro</h2></div><div class="pricing-card__price"><span>$49</span><span class="pricing-card__period">/month</span></div><BoodooButton variant="primary" class="w-100" @click="navigate('/signup')">Upgrade to Pro</BoodooButton></div></div>
        <div class="col-md-4"><div class="pricing-card h-100"><div class="pricing-card__header"><h2 class="h5 fw-bold mb-1">Enterprise</h2></div><div class="pricing-card__price"><span>$199</span><span class="pricing-card__period">/month</span></div><BoodooButton variant="outline-primary" class="w-100" @click="navigate('/signup')">Contact Sales</BoodooButton></div></div>
      </div>
    </main>

    <main v-else-if="route === '/changelog'" class="container py-5 flex-grow-1" style="max-width: 760px;">
      <h1 class="display-6 fw-bold mb-4">Changelog</h1>
      <BoodooCard class="p-4"><BoodooBadge variant="primary" class="mb-2">v1.4.2</BoodooBadge><h2 class="h5 fw-semibold">SaaS Components &amp; Starter Kits</h2></BoodooCard>
    </main>

    <main v-else-if="route === '/login'" class="container py-5 d-flex justify-content-center flex-grow-1">
      <BoodooCard class="p-4 w-100" style="max-width: 420px;">
        <h1 class="h4 fw-bold mb-3">Sign In</h1>
        <form class="d-flex flex-column gap-3" @submit.prevent="navigate('/app')">
          <div><label for="v-lg-email" class="form-label">Email</label><input id="v-lg-email" name="email" type="email" class="form-control" value="aarav@acme.io" required></div>
          <div><label for="v-lg-pass" class="form-label">Password</label><input id="v-lg-pass" name="password" type="password" class="form-control" value="password123" required></div>
          <BoodooButton type="submit" variant="primary" class="w-100">Sign In</BoodooButton>
        </form>
      </BoodooCard>
    </main>

    <main v-else-if="route === '/signup'" class="container py-5 d-flex justify-content-center flex-grow-1">
      <BoodooCard class="p-4 w-100" style="max-width: 420px;">
        <h1 class="h4 fw-bold mb-3">Create Account</h1>
        <form class="d-flex flex-column gap-3" @submit.prevent="navigate('/onboarding')">
          <div><label for="v-su-email" class="form-label">Work Email</label><input id="v-su-email" name="email" type="email" class="form-control" required></div>
          <BoodooButton type="submit" variant="primary" class="w-100">Continue</BoodooButton>
        </form>
      </BoodooCard>
    </main>

    <main v-else-if="route === '/forgot-password'" class="container py-5 d-flex justify-content-center flex-grow-1">
      <BoodooCard class="p-4 w-100" style="max-width: 420px;">
        <h1 class="h4 fw-bold mb-3">Reset Password</h1>
        <form class="d-flex flex-column gap-3" @submit.prevent="resetSent = true">
          <div><label for="v-fp-email" class="form-label">Work Email</label><input id="v-fp-email" name="email" type="email" class="form-control" required></div>
          <BoodooButton type="submit" variant="primary" class="w-100">Send Reset Link</BoodooButton>
          <p v-if="resetSent" class="text-success small mb-0">Recovery link sent!</p>
        </form>
      </BoodooCard>
    </main>

    <main v-else-if="route === '/verify-otp'" class="container py-5 d-flex justify-content-center flex-grow-1">
      <BoodooCard class="p-4 w-100" style="max-width: 420px;">
        <h1 class="h4 fw-bold mb-3">Two-Factor Verification</h1>
        <form class="d-flex flex-column gap-3" @submit.prevent="navigate('/app')">
          <div><label for="v-otp" class="form-label">6-Digit Code</label><input id="v-otp" name="otp" type="text" maxlength="6" class="form-control text-center fs-4" required></div>
          <BoodooButton type="submit" variant="primary" class="w-100">Verify</BoodooButton>
        </form>
      </BoodooCard>
    </main>

    <main v-else-if="route === '/onboarding'" class="container py-5 d-flex justify-content-center flex-grow-1">
      <BoodooCard class="p-4 w-100" style="max-width: 460px;">
        <h1 class="h4 fw-bold mb-3">Workspace Setup</h1>
        <form class="d-flex flex-column gap-3" @submit.prevent="navigate('/app')">
          <div><label for="v-ob-ws" class="form-label">Workspace Name</label><input id="v-ob-ws" name="workspace" type="text" class="form-control" value="Acme Corp" required></div>
          <BoodooButton type="submit" variant="primary" class="w-100">Finish Setup</BoodooButton>
        </form>
      </BoodooCard>
    </main>

    <main v-else class="container py-5 text-center flex-grow-1">
      <h1 class="display-4 fw-bold mb-2">404</h1>
      <p class="text-body-secondary mb-4">Page not found.</p>
      <BoodooButton variant="primary" @click="navigate('/')">Go Home</BoodooButton>
    </main>
  </div>
</template>
