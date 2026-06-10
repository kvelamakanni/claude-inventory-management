<template>
  <aside class="sidebar" :class="{ collapsed }">
    <!-- Brand region -->
    <div class="sidebar-brand">
      <div class="brand-content">
        <div class="brand-mark">{{ brandInitial }}</div>
        <div v-if="!collapsed" class="brand-text">
          <span class="brand-name">{{ t('nav.companyName') }}</span>
          <span class="brand-subtitle">{{ t('nav.subtitle') }}</span>
        </div>
      </div>
      <button class="collapse-btn" @click="toggleCollapsed" :title="collapsed ? 'Expand sidebar' : 'Collapse sidebar'">
        <svg width="18" height="18" viewBox="0 0 18 18" fill="none">
          <path
            :d="collapsed ? 'M7 4L12 9L7 14' : 'M11 4L6 9L11 14'"
            stroke="currentColor"
            stroke-width="1.5"
            stroke-linecap="round"
            stroke-linejoin="round"
          />
        </svg>
      </button>
    </div>

    <!-- Nav list -->
    <nav class="sidebar-nav">
      <router-link
        v-for="item in navItems"
        :key="item.to"
        :to="item.to"
        class="nav-item"
        :class="{ active: $route.path === item.to }"
        :title="collapsed ? t(item.labelKey) : undefined"
      >
        <span class="nav-icon" v-html="item.icon"></span>
        <span v-if="!collapsed" class="nav-label">{{ t(item.labelKey) }}</span>
      </router-link>
    </nav>

    <!-- Footer region -->
    <div class="sidebar-footer">
      <ProfileMenu
        :collapsed="collapsed"
        @show-profile-details="$emit('show-profile-details')"
        @show-tasks="$emit('show-tasks')"
      />
      <LanguageSwitcher :collapsed="collapsed" />
    </div>
  </aside>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import { useI18n } from '../composables/useI18n'
import ProfileMenu from './ProfileMenu.vue'
import LanguageSwitcher from './LanguageSwitcher.vue'

const { t } = useI18n()

defineEmits(['show-profile-details', 'show-tasks'])

const STORAGE_KEY = 'sidebar-collapsed'

const collapsed = ref(false)

onMounted(() => {
  const stored = localStorage.getItem(STORAGE_KEY)
  if (stored !== null) {
    collapsed.value = stored === 'true'
  }
})

const toggleCollapsed = () => {
  collapsed.value = !collapsed.value
  localStorage.setItem(STORAGE_KEY, String(collapsed.value))
}

const brandInitial = computed(() => {
  const name = t('nav.companyName')
  return name ? name.charAt(0).toUpperCase() : 'F'
})

const navItems = [
  {
    to: '/',
    labelKey: 'nav.overview',
    icon: `<svg width="18" height="18" viewBox="0 0 18 18" fill="none">
      <rect x="2" y="2" width="6" height="6" rx="1.5" stroke="currentColor" stroke-width="1.5"/>
      <rect x="10" y="2" width="6" height="6" rx="1.5" stroke="currentColor" stroke-width="1.5"/>
      <rect x="2" y="10" width="6" height="6" rx="1.5" stroke="currentColor" stroke-width="1.5"/>
      <rect x="10" y="10" width="6" height="6" rx="1.5" stroke="currentColor" stroke-width="1.5"/>
    </svg>`
  },
  {
    to: '/inventory',
    labelKey: 'nav.inventory',
    icon: `<svg width="18" height="18" viewBox="0 0 18 18" fill="none">
      <path d="M15 6L9 2L3 6V15C3 15.5523 3.44772 16 4 16H14C14.5523 16 15 15.5523 15 15V6Z" stroke="currentColor" stroke-width="1.5" stroke-linejoin="round"/>
      <path d="M7 16V10H11V16" stroke="currentColor" stroke-width="1.5" stroke-linejoin="round"/>
    </svg>`
  },
  {
    to: '/orders',
    labelKey: 'nav.orders',
    icon: `<svg width="18" height="18" viewBox="0 0 18 18" fill="none">
      <rect x="3" y="2" width="12" height="14" rx="1.5" stroke="currentColor" stroke-width="1.5"/>
      <path d="M6 6H12" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/>
      <path d="M6 9H12" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/>
      <path d="M6 12H9" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/>
    </svg>`
  },
  {
    to: '/restocking',
    labelKey: 'nav.restocking',
    icon: `<svg width="18" height="18" viewBox="0 0 18 18" fill="none">
      <path d="M3 9C3 5.68629 5.68629 3 9 3C11.2 3 13.1 4.1 14.2 5.8" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/>
      <path d="M15 9C15 12.3137 12.3137 15 9 15C6.8 15 4.9 13.9 3.8 12.2" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/>
      <path d="M14 3L14.2 5.8L11.5 6" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
      <path d="M4 15L3.8 12.2L6.5 12" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
    </svg>`
  },
  {
    to: '/demand',
    labelKey: 'nav.demandForecast',
    icon: `<svg width="18" height="18" viewBox="0 0 18 18" fill="none">
      <path d="M2 13L6 9L9 11L13 6L16 8" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
      <path d="M13 6H16V9" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
    </svg>`
  },
  {
    to: '/spending',
    labelKey: 'nav.finance',
    icon: `<svg width="18" height="18" viewBox="0 0 18 18" fill="none">
      <rect x="2" y="5" width="14" height="10" rx="1.5" stroke="currentColor" stroke-width="1.5"/>
      <path d="M2 8H16" stroke="currentColor" stroke-width="1.5"/>
      <path d="M6 3L12 3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/>
      <circle cx="9" cy="12" r="1.5" stroke="currentColor" stroke-width="1.5"/>
    </svg>`
  },
  {
    to: '/reports',
    labelKey: 'nav.reports',
    icon: `<svg width="18" height="18" viewBox="0 0 18 18" fill="none">
      <path d="M3 14V10" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/>
      <path d="M7 14V6" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/>
      <path d="M11 14V8" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/>
      <path d="M15 14V4" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/>
    </svg>`
  }
]
</script>

<style scoped>
.sidebar {
  position: sticky;
  top: 0;
  height: 100vh;
  width: var(--sidebar-width);
  background: var(--color-surface);
  border-right: 1px solid var(--color-border);
  display: flex;
  flex-direction: column;
  flex-shrink: 0;
  transition: width var(--transition);
  overflow: hidden;
  z-index: 100;
}

.sidebar.collapsed {
  width: var(--sidebar-width-collapsed);
}

/* Brand */
.sidebar-brand {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: var(--space-5);
  border-bottom: 1px solid var(--color-border);
  min-height: 72px;
  flex-shrink: 0;
}

.brand-content {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  min-width: 0;
}

.brand-mark {
  width: 32px;
  height: 32px;
  border-radius: var(--radius-sm);
  background: var(--color-accent);
  color: #ffffff;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 700;
  font-size: 0.875rem;
  flex-shrink: 0;
}

.brand-text {
  display: flex;
  flex-direction: column;
  min-width: 0;
}

.brand-name {
  font-size: 0.938rem;
  font-weight: 700;
  color: var(--color-text);
  letter-spacing: -0.025em;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.brand-subtitle {
  font-size: 0.75rem;
  color: var(--color-text-muted);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.collapse-btn {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 28px;
  height: 28px;
  border: 1px solid var(--color-border);
  border-radius: var(--radius-sm);
  background: transparent;
  color: var(--color-text-muted);
  cursor: pointer;
  transition: all var(--transition);
  flex-shrink: 0;
}

.collapse-btn:hover {
  background: var(--color-bg);
  color: var(--color-text);
}

.sidebar.collapsed .brand-content {
  justify-content: center;
  width: 100%;
}

.sidebar.collapsed .sidebar-brand {
  padding: var(--space-3);
  justify-content: center;
}

.sidebar.collapsed .collapse-btn {
  display: none;
}

/* Nav */
.sidebar-nav {
  flex: 1;
  overflow-y: auto;
  overflow-x: hidden;
  padding: var(--space-3);
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.sidebar-nav::-webkit-scrollbar {
  width: 4px;
}

.sidebar-nav::-webkit-scrollbar-track {
  background: transparent;
}

.sidebar-nav::-webkit-scrollbar-thumb {
  background: var(--color-border);
  border-radius: 4px;
}

.nav-item {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  padding: var(--space-2) var(--space-3);
  border-radius: var(--radius-sm);
  color: var(--color-text-muted);
  text-decoration: none;
  font-size: 0.875rem;
  font-weight: 500;
  transition: all var(--transition);
  white-space: nowrap;
  border-left: 3px solid transparent;
}

.nav-item:hover {
  background: var(--color-bg);
  color: var(--color-text);
}

.nav-item.active {
  background: var(--color-accent-subtle);
  color: var(--color-accent);
  font-weight: 600;
  border-left-color: var(--color-accent);
}

.nav-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  width: 18px;
  height: 18px;
}

.nav-label {
  flex: 1;
  min-width: 0;
  overflow: hidden;
  text-overflow: ellipsis;
}

.sidebar.collapsed .nav-item {
  justify-content: center;
  padding: var(--space-2);
  border-left-color: transparent;
}

.sidebar.collapsed .nav-item.active {
  background: var(--color-accent-subtle);
  color: var(--color-accent);
}

/* Footer */
.sidebar-footer {
  border-top: 1px solid var(--color-border);
  padding: var(--space-3);
  display: flex;
  flex-direction: column;
  gap: var(--space-2);
  flex-shrink: 0;
}

/* Responsive: collapse below 1024px */
@media (max-width: 1024px) {
  .sidebar {
    width: var(--sidebar-width-collapsed);
  }

  .brand-text,
  .nav-label,
  .collapse-btn {
    display: none;
  }

  .sidebar-brand {
    padding: var(--space-3);
    justify-content: center;
  }

  .brand-content {
    justify-content: center;
    width: 100%;
  }

  .nav-item {
    justify-content: center;
    padding: var(--space-2);
  }
}
</style>
