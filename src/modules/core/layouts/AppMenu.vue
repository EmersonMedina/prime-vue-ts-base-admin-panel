<template>
  <div class="card flex flex-col justify-center">
    <span
      class="text-lg flex items-center justify-center gap-2 font-bold"
      :style="{ color: 'var(--p-primary-400)' }"
    >
      <i class="pi pi-home" /> MY APP
    </span>
    <Divider />
    <Menu
      :model="items"
      class="w-full md:w-60"
      :pt="{
        menuitem: ({ context }) => ({
          class: ['hover:surface-100', { 'bg-primary-50': context.active }],
        }),
        itemContent: ({ context }) => ({
          style:
            context.item.path === route.path
              ? 'color: var(--p-primary-400)'
              : '',
        }),
        itemIcon: ({ context }) => ({
          style:
            context.item.path === route.path
              ? 'color: var(--p-primary-400)'
              : '',
        }),
      }"
    ></Menu>
    <!-- <PanelMenu :model="items" class="w-full md:w-80" /> -->
  </div>
</template>

<script setup>
import { ref, defineProps } from "vue";
// import PanelMenu from "primevue/panelmenu";
import Divider from "primevue/divider";
import { useRouter } from "vue-router";
import { useRoute } from "vue-router";
import Menu from "primevue/menu";

const router = useRouter();
const emit = defineEmits(["toggle-sidebar"]);
const route = useRoute();

const items = ref([
  {
    label: "Inicio",
    icon: "pi pi-home",
    items: [
      {
        label: "Dashboard",
        icon: "pi pi-home",
        path: "/",
        command: () => {
          router.push("/");
          if (window.innerWidth < 992) {
            // Same breakpoint as in your CSS
            emit("toggle-sidebar");
          }
        },
      },
    ],
  },
]);
</script>
