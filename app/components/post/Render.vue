<script setup lang="ts">
import type {ContentCollectionItem} from '@nuxt/content';
const props = defineProps<{
    page: ContentCollectionItem | null | undefined
}>();
</script>

<template>
  <ContentRenderer :value="props.page" v-if="props.page" />
</template>
