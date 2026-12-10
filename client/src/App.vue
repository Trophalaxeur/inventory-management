<template>
  <div class="app" :class="{ 'is-rail': isRail, 'is-overlay': isOverlayOpen }">
    <aside id="app-sidebar" class="sidebar">
      <div class="sidebar-brand">
        <span v-if="isRail" class="brand-mark" aria-hidden="true">{{ companyInitials }}</span>
        <span class="brand-name" :class="{ 'sr-only': isRail }">{{ t('nav.companyName') }}</span>
        <span class="brand-subtitle" :class="{ 'sr-only': isRail }">{{ t('nav.subtitle') }}</span>
      </div>

      <nav class="sidebar-nav">
        <router-link
          v-for="item in navItems"
          :key="item.path"
          :to="item.path"
          class="nav-item"
          :class="{ active: $route.path === item.path }"
          :title="isRail ? t(item.labelKey) : null"
        >
          <svg
            class="nav-icon"
            viewBox="0 0 24 24"
            width="18"
            height="18"
            fill="none"
            stroke="currentColor"
            stroke-width="1.75"
            stroke-linecap="round"
            stroke-linejoin="round"
            aria-hidden="true"
          >
            <path v-for="d in item.icon" :key="d" :d="d" />
          </svg>
          <span :class="{ 'sr-only': isRail }">{{ t(item.labelKey) }}</span>
        </router-link>
      </nav>

      <div class="sidebar-toggle-wrap">
        <button
          class="sidebar-toggle"
          type="button"
          aria-controls="app-sidebar"
          :aria-expanded="!isRail"
          :aria-label="toggleLabel"
          :title="toggleLabel"
          @click="toggleSidebar"
        >
          <svg viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <!-- Points right to expand the rail, left to collapse the full sidebar -->
            <path :d="isRail ? 'M9 6l6 6-6 6' : 'M15 6l-6 6 6 6'" />
          </svg>
        </button>
      </div>

      <div class="sidebar-footer">
        <LanguageSwitcher :compact="isRail" />
        <ProfileMenu
          :compact="isRail"
          @show-profile-details="showProfileDetails = true"
          @show-tasks="showTasks = true"
        />
      </div>
    </aside>

    <div
      v-if="isOverlayOpen"
      class="sidebar-backdrop"
      aria-hidden="true"
      @click="isOverlayOpen = false"
    ></div>

    <div class="app-content">
      <FilterBar />
      <main class="main-content">
        <router-view />
      </main>
    </div>

    <ProfileDetailsModal
      :is-open="showProfileDetails"
      @close="showProfileDetails = false"
    />

    <TasksModal
      :is-open="showTasks"
      :tasks="tasks"
      @close="showTasks = false"
      @add-task="addTask"
      @delete-task="deleteTask"
      @toggle-task="toggleTask"
    />
  </div>
</template>

<script>
import { ref, onMounted, onBeforeUnmount, computed, watch } from 'vue'
import { useRoute } from 'vue-router'
import { api } from './api'
import { useAuth } from './composables/useAuth'
import { useI18n } from './composables/useI18n'
import FilterBar from './components/FilterBar.vue'
import ProfileMenu from './components/ProfileMenu.vue'
import ProfileDetailsModal from './components/ProfileDetailsModal.vue'
import TasksModal from './components/TasksModal.vue'
import LanguageSwitcher from './components/LanguageSwitcher.vue'

export default {
  name: 'App',
  components: {
    FilterBar,
    ProfileMenu,
    ProfileDetailsModal,
    TasksModal,
    LanguageSwitcher
  },
  setup() {
    const { currentUser } = useAuth()
    const { t } = useI18n()
    const showProfileDetails = ref(false)
    const showTasks = ref(false)
    const apiTasks = ref([])
    const route = useRoute()

    // Sidebar state. From 1280px up the user collapses/expands the full sidebar and the choice
    // persists. Below that the rail is the resting state and the toggle opens a transient overlay,
    // which is never persisted: the next page load should start from the rail again.
    const desktopQuery = window.matchMedia('(min-width: 1280px)') // keep in sync with the CSS breakpoint
    const isDesktop = ref(desktopQuery.matches)
    const isCollapsed = ref(localStorage.getItem('sidebar-collapsed') === 'true')
    const isOverlayOpen = ref(false)

    const isRail = computed(() => (isDesktop.value ? isCollapsed.value : !isOverlayOpen.value))

    const toggleLabel = computed(() => t(isRail.value ? 'nav.expandSidebar' : 'nav.collapseSidebar'))

    // Brand mark for the rail: first letter of the first two words, or the first two characters
    // when the name is a single word (Japanese names carry no spaces). Array.from keeps
    // surrogate pairs whole.
    const companyInitials = computed(() => {
      const words = t('nav.companyName').trim().split(/\s+/).filter(Boolean)
      const chars = words.length > 1
        ? words.slice(0, 2).map(word => Array.from(word)[0])
        : Array.from(words[0] || '').slice(0, 2)
      return chars.join('').toUpperCase()
    })

    const toggleSidebar = () => {
      if (isDesktop.value) {
        isCollapsed.value = !isCollapsed.value
      } else {
        isOverlayOpen.value = !isOverlayOpen.value
      }
    }

    watch(isCollapsed, (value) => {
      localStorage.setItem('sidebar-collapsed', String(value))
    })

    // Crossing the breakpoint (resize, rotation) must not leave a stale overlay behind
    const handleBreakpointChange = (event) => {
      isDesktop.value = event.matches
      isOverlayOpen.value = false
    }

    // One entry per route in main.js; icons are inline SVG paths because the client ships no icon library
    const navItems = [
      { path: '/', labelKey: 'nav.overview', icon: ['M4 4h6v6H4z', 'M14 4h6v6h-6z', 'M4 14h6v6H4z', 'M14 14h6v6h-6z'] },
      { path: '/inventory', labelKey: 'nav.inventory', icon: ['M21 8l-9-5-9 5 9 5 9-5z', 'M3 8v8l9 5 9-5V8', 'M12 13v8'] },
      { path: '/orders', labelKey: 'nav.orders', icon: ['M6 3h12v18l-3-2-3 2-3-2-3 2V3z', 'M9 8h6', 'M9 12h6', 'M9 16h4'] },
      { path: '/spending', labelKey: 'nav.finance', icon: ['M3 7a2 2 0 0 1 2-2h12v4', 'M3 7v10a2 2 0 0 0 2 2h15V9H5a2 2 0 0 1-2-2z', 'M16 14h.01'] },
      { path: '/demand', labelKey: 'nav.demandForecast', icon: ['M3 17l6-6 4 4 8-8', 'M15 7h6v6'] },
      { path: '/reports', labelKey: 'nav.reports', icon: ['M14 3H7a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h10a2 2 0 0 0 2-2V8z', 'M14 3v5h5', 'M9 13h6', 'M9 17h6'] }
    ]

    // The overlay closes on navigation and on Escape (backdrop click is handled in the template)
    watch(() => route.fullPath, () => {
      isOverlayOpen.value = false
    })

    const handleKeydown = (event) => {
      if (event.key === 'Escape' && isOverlayOpen.value) {
        isOverlayOpen.value = false
      }
    }

    // Merge mock tasks from currentUser with API tasks
    const tasks = computed(() => {
      return [...currentUser.value.tasks, ...apiTasks.value]
    })

    const loadTasks = async () => {
      try {
        apiTasks.value = await api.getTasks()
      } catch (err) {
        console.error('Failed to load tasks:', err)
      }
    }

    const addTask = async (taskData) => {
      try {
        const newTask = await api.createTask(taskData)
        // Add new task to the beginning of the array
        apiTasks.value.unshift(newTask)
      } catch (err) {
        console.error('Failed to add task:', err)
      }
    }

    const deleteTask = async (taskId) => {
      try {
        // Check if it's a mock task (from currentUser)
        const isMockTask = currentUser.value.tasks.some(t => t.id === taskId)

        if (isMockTask) {
          // Remove from mock tasks
          const index = currentUser.value.tasks.findIndex(t => t.id === taskId)
          if (index !== -1) {
            currentUser.value.tasks.splice(index, 1)
          }
        } else {
          // Remove from API tasks
          await api.deleteTask(taskId)
          apiTasks.value = apiTasks.value.filter(t => t.id !== taskId)
        }
      } catch (err) {
        console.error('Failed to delete task:', err)
      }
    }

    const toggleTask = async (taskId) => {
      try {
        // Check if it's a mock task (from currentUser)
        const mockTask = currentUser.value.tasks.find(t => t.id === taskId)

        if (mockTask) {
          // Toggle mock task status
          mockTask.status = mockTask.status === 'pending' ? 'completed' : 'pending'
        } else {
          // Toggle API task
          const updatedTask = await api.toggleTask(taskId)
          const index = apiTasks.value.findIndex(t => t.id === taskId)
          if (index !== -1) {
            apiTasks.value[index] = updatedTask
          }
        }
      } catch (err) {
        console.error('Failed to toggle task:', err)
      }
    }

    onMounted(() => {
      loadTasks()
      window.addEventListener('keydown', handleKeydown)
      desktopQuery.addEventListener('change', handleBreakpointChange)
    })

    onBeforeUnmount(() => {
      window.removeEventListener('keydown', handleKeydown)
      desktopQuery.removeEventListener('change', handleBreakpointChange)
    })

    return {
      t,
      navItems,
      isRail,
      isOverlayOpen,
      toggleLabel,
      companyInitials,
      toggleSidebar,
      showProfileDetails,
      showTasks,
      tasks,
      addTask,
      deleteTask,
      toggleTask
    }
  }
}
</script>

<style>
:root {
  --space-1: 4px;  --space-2: 8px;   --space-3: 12px; --space-4: 16px;
  --space-5: 20px; --space-6: 24px;  --space-8: 32px; --space-10: 40px; --space-12: 48px;

  --radius-sm: 6px; --radius-md: 10px; --radius-card: 12px;

  --canvas: #f8fafc;  --surface: #ffffff; --border: #e2e8f0;
  --text: #0f172a;    --text-muted: #64748b;
  --accent: #2563eb;  --accent-soft: #eff6ff;

  --sidebar-bg: #0f172a;        --sidebar-hover: #1e293b;   --sidebar-border: #1e293b;
  --sidebar-text: #94a3b8;      --sidebar-text-strong: #f8fafc;
  --sidebar-active-bg: rgba(59, 130, 246, 0.16); --sidebar-active-bar: #3b82f6;

  --shadow-card: 0 1px 2px rgba(15, 23, 42, 0.06);
  --shadow-card-hover: 0 4px 12px rgba(15, 23, 42, 0.08);

  --sidebar-width: 248px;
  --sidebar-rail-width: 64px;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
  background: var(--canvas);
  color: var(--text);
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

/* Visually hidden, still read by screen readers. Also used by the footer components in rail mode. */
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border: 0;
}

/* Shell: sidebar column + content column. minmax(0, 1fr) lets wide tables scroll inside
   .table-container instead of stretching the page sideways.
   Mobile-first: the sidebar column is the rail width. At 1280px and up the column follows the
   sidebar (full or collapsed, see the media query below). */
.app {
  display: grid;
  grid-template-columns: var(--sidebar-rail-width) minmax(0, 1fr);
  min-height: 100vh;
}

/* Below 1280px the track stays at rail width and only the sidebar's own width animates: the
   expanded sidebar spills over the content as an overlay. Pushing the content instead would
   squeeze charts and tables by another 184px on a screen that is already narrow, and reflow
   them every time someone only wants to read a label. */
.sidebar {
  position: sticky;
  top: 0;
  height: 100vh;
  width: var(--sidebar-rail-width);
  z-index: 100;
  display: flex;
  flex-direction: column;
  background: var(--sidebar-bg);
  color: var(--sidebar-text);
  transition: width 200ms ease;
}

.is-overlay .sidebar {
  width: var(--sidebar-width);
  z-index: 160;
}

/* Sits between the content and the expanded sidebar (z-index ladder: 150 / 160) */
.sidebar-backdrop {
  position: fixed;
  inset: 0;
  z-index: 150;
  background: rgba(15, 23, 42, 0.5);
}

/* From 1280px the sidebar takes real space: the grid track animates (not the sidebar width) so
   the content column widens or narrows with it. */
@media (min-width: 1280px) {
  .app {
    grid-template-columns: var(--sidebar-width) minmax(0, 1fr);
    transition: grid-template-columns 200ms ease;
  }

  .app.is-rail {
    grid-template-columns: var(--sidebar-rail-width) minmax(0, 1fr);
  }

  .sidebar {
    width: auto;
    transition: none;
  }
}

.sidebar-brand {
  height: 64px;
  flex-shrink: 0;
  display: flex;
  flex-direction: column;
  justify-content: center;
  gap: 2px;
  padding: 0 var(--space-6);
  border-bottom: 1px solid var(--sidebar-border);
  overflow: hidden;
}

.is-rail .sidebar-brand {
  align-items: center;
  padding: 0;
}

.brand-mark {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 32px;
  height: 32px;
  flex-shrink: 0;
  border-radius: var(--radius-md);
  background: var(--accent);
  color: #ffffff;
  font-size: 13px;
  font-weight: 700;
  letter-spacing: 0.02em;
}

.brand-name {
  font-size: 16px;
  font-weight: 700;
  color: var(--sidebar-text-strong);
  letter-spacing: -0.01em;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.brand-subtitle {
  font-size: 12px;
  color: var(--sidebar-text);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

/* Only the nav zone scrolls: a scrolling <aside> would clip the footer dropdowns at its edge.
   overflow-x is hidden so labels do not trigger a horizontal scrollbar while the width animates. */
.sidebar-nav {
  flex: 1;
  overflow-y: auto;
  overflow-x: hidden;
  display: flex;
  flex-direction: column;
  gap: var(--space-1);
  padding: var(--space-4) var(--space-3);
}

.nav-item {
  position: relative;
  display: flex;
  align-items: center;
  gap: var(--space-3);
  height: 40px;
  flex-shrink: 0;
  padding: 0 var(--space-3);
  border-radius: var(--radius-sm);
  color: var(--sidebar-text);
  font-size: 14px;
  font-weight: 500;
  text-decoration: none;
  transition: background-color 0.15s ease, color 0.15s ease;
}

.nav-item:hover {
  background: var(--sidebar-hover);
  color: var(--sidebar-text-strong);
}

.nav-item.active {
  background: var(--sidebar-active-bg);
  color: var(--sidebar-text-strong);
}

.nav-item.active::before {
  content: '';
  position: absolute;
  left: 0;
  top: var(--space-2);
  bottom: var(--space-2);
  width: 3px;
  border-radius: 0 3px 3px 0;
  background: var(--sidebar-active-bar);
}

.nav-item:focus-visible,
.sidebar-toggle:focus-visible {
  outline: 2px solid var(--sidebar-active-bar);
  outline-offset: 2px;
}

.nav-icon {
  flex-shrink: 0;
}

/* Rail: icons centered, labels are .sr-only (set in the template) */
.is-rail .nav-item {
  justify-content: center;
  gap: 0;
  padding: 0;
}

/* Collapse/expand toggle, pinned under the scrolling nav so it never scrolls away */
.sidebar-toggle-wrap {
  flex-shrink: 0;
  display: flex;
  justify-content: flex-end;
  padding: 0 var(--space-3) var(--space-3);
  overflow: hidden;
}

.is-rail .sidebar-toggle-wrap {
  justify-content: center;
}

.sidebar-toggle {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 40px;
  height: 40px;
  background: transparent;
  border: none;
  border-radius: var(--radius-sm);
  color: var(--sidebar-text);
  cursor: pointer;
  transition: background-color 0.15s ease, color 0.15s ease;
}

.sidebar-toggle:hover {
  background: var(--sidebar-hover);
  color: var(--sidebar-text-strong);
}

.sidebar-footer {
  flex-shrink: 0;
  display: flex;
  flex-direction: column;
  gap: var(--space-2);
  padding: var(--space-3);
  border-top: 1px solid var(--sidebar-border);
}

/* In the rail the footer has no side padding: each component then spans the full 64px, which
   lets its dropdown anchor to the rail's right edge (left: calc(100% + var(--space-2))) while
   the 40px trigger centers itself. */
.is-rail .sidebar-footer {
  padding: var(--space-3) 0;
}

.app-content {
  min-width: 0;
  display: flex;
  flex-direction: column;
}

.main-content {
  flex: 1;
  width: 100%;
  max-width: 1440px;
  margin: 0 auto;
  padding: var(--space-8);
}

@media (max-width: 1023px) {
  .main-content {
    padding: var(--space-6);
  }
}

@media (max-width: 767px) {
  .main-content {
    padding: var(--space-4);
  }
}

/* Last on purpose: must win over the transitions declared above at equal specificity */
@media (prefers-reduced-motion: reduce) {
  .app,
  .sidebar {
    transition: none;
  }
}

.page-header {
  margin-bottom: var(--space-6);
}

.page-header h2 {
  font-size: 1.875rem;
  font-weight: 700;
  color: var(--text);
  margin-bottom: var(--space-1);
  letter-spacing: -0.025em;
}

.page-header p {
  color: var(--text-muted);
  font-size: 0.938rem;
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: var(--space-6);
  margin-bottom: var(--space-6);
}

/* One box for both card kinds */
.card,
.stat-card {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--radius-card);
  box-shadow: var(--shadow-card);
  padding: var(--space-6);
}

.stat-card {
  transition: box-shadow 0.2s ease;
}

.stat-card:hover {
  box-shadow: var(--shadow-card-hover);
}

.stat-label {
  color: var(--text-muted);
  font-size: 12px;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  margin-bottom: var(--space-2);
}

.stat-value {
  font-size: 28px;
  font-weight: 700;
  color: var(--text);
  letter-spacing: -0.025em;
}

.stat-card.warning .stat-value {
  color: #ea580c;
}

.stat-card.success .stat-value {
  color: #059669;
}

.stat-card.danger .stat-value {
  color: #dc2626;
}

.stat-card.info .stat-value {
  color: #2563eb;
}

.card {
  margin-bottom: var(--space-6);
}

.card-header {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  align-items: center;
  gap: var(--space-4);
  margin-bottom: var(--space-4);
  padding-bottom: var(--space-4);
  border-bottom: 1px solid var(--border);
}

.card-title {
  font-size: 16px;
  font-weight: 600;
  color: var(--text);
  letter-spacing: -0.01em;
}

.table-container {
  overflow-x: auto;
}

table {
  width: 100%;
  border-collapse: collapse;
}

thead {
  background: #f8fafc;
  border-top: 1px solid #e2e8f0;
  border-bottom: 1px solid #e2e8f0;
}

th {
  text-align: left;
  padding: var(--space-3);
  font-weight: 600;
  color: #475569;
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

td {
  padding: var(--space-3);
  border-top: 1px solid #f1f5f9;
  color: #334155;
  font-size: 0.875rem;
}

tbody tr {
  transition: background-color 0.15s ease;
}

tbody tr:hover {
  background: #f8fafc;
}

.badge {
  display: inline-block;
  white-space: nowrap;
  padding: 0.313rem 0.75rem;
  border-radius: 6px;
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.025em;
}

.badge.success {
  background: #d1fae5;
  color: #065f46;
}

.badge.warning {
  background: #fed7aa;
  color: #92400e;
}

.badge.danger {
  background: #fecaca;
  color: #991b1b;
}

.badge.info {
  background: #dbeafe;
  color: #1e40af;
}

.badge.increasing {
  background: #d1fae5;
  color: #065f46;
}

.badge.decreasing {
  background: #fecaca;
  color: #991b1b;
}

.badge.stable {
  background: #e0e7ff;
  color: #3730a3;
}

.badge.high {
  background: #fecaca;
  color: #991b1b;
}

.badge.medium {
  background: #fed7aa;
  color: #92400e;
}

.badge.low {
  background: #dbeafe;
  color: #1e40af;
}

.loading {
  text-align: center;
  padding: var(--space-12);
  color: #64748b;
  font-size: 0.938rem;
}

.error {
  background: #fef2f2;
  border: 1px solid #fecaca;
  color: #991b1b;
  padding: var(--space-4);
  border-radius: var(--radius-sm);
  margin: var(--space-4) 0;
  font-size: 0.938rem;
}
</style>
