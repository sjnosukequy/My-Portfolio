<script setup lang="ts">
import type { NavigationMenuItem } from '@nuxt/ui'
import { computed, onMounted, ref } from 'vue'
type availableRoute = 'about' | 'projects' | 'contacts'

const route = useRoute()
const mounted = ref(false)
onMounted(() => {
  mounted.value = true
})
// URL hashes are not sent to the server; read them after hydration.
const activeRoute = computed(() => (mounted.value && route.hash.slice(1)) || 'about')
const scrollTo = (id: availableRoute) => {
  return navigateTo(`/#${id}`)
}

const items = computed<NavigationMenuItem[]>(() => [
  {
    label: 'About',
    active: activeRoute.value == 'about' && route.path == '/',
    onSelect: () => {
      scrollTo('about')
    },
  },
  {
    label: 'Projects',
    active: activeRoute.value == 'projects' && route.path == '/',
    onSelect: () => {
      scrollTo('projects')
    },
  },
  {
    label: 'Contact',
    active: activeRoute.value == 'contacts' && route.path == '/',
    onSelect: () => {
      scrollTo('contacts')
    },
  },
  {
    label: 'CV',
    href: useAsset('/CV_Vuong_Dinh_Quy.pdf'),
    target: '_blank',
    rel: 'noopener',
    external: true,
  },
])
</script>

<template>
  <UHeader title="" class="border-0" mode="slideover">
    <UNavigationMenu :items="items">
      <!-- <template #list-trailing>
        <UColorModeButton />
      </template> -->
    </UNavigationMenu>

    <template #right>
      <UColorModeButton />
    </template>

    <template #body>
      <UNavigationMenu :items="items" orientation="vertical" class="-mx-2.5" />
    </template>
  </UHeader>
</template>
