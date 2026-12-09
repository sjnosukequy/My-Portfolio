<script setup lang="ts">
import type { TocLink } from '@nuxt/content';
import type { SlotClass } from '@nuxt/ui';

const props = defineProps<{
    links: TocLink[] | undefined
}>();


const ui = ref<{ title: SlotClass, linkText: SlotClass }>({
    title: "text-xl font-bold mb-4 font-serif",
    linkText: "text-base font-serif"
});

</script>

<template>
     <UContentToc :links="props.links" :ui="ui" :defaultOpen="true"/>
</template>