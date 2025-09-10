<template>
  <div class="parent" :class="{ 'sidebar-hidden': !isSidebarVisible }">
    <div class="app-top-bar">
      <AppTopbar @toggle-sidebar="toggleSidebar" />
    </div>
    <div v-if="isSidebarVisible" class="app-side-bar">
      <AppMenu @toggle-sidebar="toggleSidebar" />
    </div>
    <div class="app-view-content">
      <router-view></router-view>
    </div>
    <div class="overlay" @click="handleClickOutside"></div>
  </div>
  <Toast />
</template>

<script setup>
import { ref, onMounted, onUnmounted } from "vue";
import AppTopbar from "./AppTopBar.vue";
import AppMenu from "./AppMenu.vue";
import Toast from "primevue/toast";

const isSidebarVisible = ref(true);
const sidebar = ref(null);

const toggleSidebar = () => {
  isSidebarVisible.value = !isSidebarVisible.value;
};

const handleClickOutside = (event) => {
  isSidebarVisible.value = false;
};

onMounted(() => {
  window.addEventListener("resize", checkScreenSize);
  checkScreenSize();
});

onUnmounted(() => {
  window.removeEventListener("resize", checkScreenSize);
});

const checkScreenSize = () => {
  // On mobile, start with sidebar closed
  if (window.innerWidth < 992) {
    isSidebarVisible.value = false;
  } else {
    isSidebarVisible.value = true;
  }
};
</script>

<style scoped>
.parent {
  display: grid;
  grid-template-columns: 21rem 1fr;
  grid-template-rows: auto 1fr;
  height: 100dvh;
  overflow: hidden;

  grid-template-areas:
    "app-top-bar app-top-bar"
    "app-side-bar app-view-content";
  grid-template-rows: auto 1fr;
  transition: all 0.3s ease;
}

.app-top-bar {
  grid-area: app-top-bar;
  display: flex;
  align-items: center;
  padding: 1rem;
}

.app-side-bar {
  grid-area: app-side-bar;
  transition: all 0.3s ease;
  overflow-y: auto;
  width: 21rem;
  transform: translateX(0);
  z-index: 1000;
  height: 100%;
  box-shadow: 2px 0 5px rgba(0, 0, 0, 0.1);
  padding: 1rem;
  background-color: var(--surface-overlay);
}

/* When sidebar is hidden */
.parent.sidebar-hidden .app-side-bar {
  transform: translateX(-100%);
  width: 0;
  padding: 0;
  border: none;
  background-color: var(--surface-overlay);
}

.parent.sidebar-hidden {
  grid-template-columns: 0 1fr;
}

/* Responsive styles */
@media (max-width: 992px) {
  .parent {
    grid-template-columns: 0 1fr;
  }

  .app-side-bar {
    position: fixed;
    top: 0;
    left: 0;
    bottom: 0;
    width: 21rem;
    transform: translateX(-100%);
    transition: all 0.3s ease;
    z-index: 1000;
  }

  .parent:not(.sidebar-hidden) .app-side-bar {
    transform: translateX(0);
  }

  .overlay {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    background: rgba(0, 0, 0, 0.5);
    z-index: 999;
    opacity: 0;
    visibility: hidden;
    transition: opacity 0.3s ease, visibility 0.3s ease;
    cursor: pointer;
  }

  .parent:not(.sidebar-hidden) .overlay {
    opacity: 1;
    visibility: visible;
  }

  .app-view-content {
    grid-column: 1 / -1;
  }
}

/* Small devices (phones) */
@media (max-width: 768px) {
  .app-side-bar {
    width: 85%;
    max-width: 300px;
  }

  .parent:not(.sidebar-hidden) .app-side-bar {
    width: 85%;
    max-width: 300px;
    background-color: var(--surface-overlay);
  }
}

.app-view-content {
  grid-area: app-view-content;
  padding: 1rem;
  overflow-y: auto;
  height: 100%;
  transition: all 0.3s ease;
}
</style>
