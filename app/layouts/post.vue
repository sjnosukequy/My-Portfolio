<script setup lang="ts">
import type {SlotClass} from '@nuxt/ui';
const asideUI = ref<{ root: SlotClass, container: SlotClass }>({
    root: 'h-full py-4',
    container: 'h-[100%] flex flex-col'
});
</script>

<template>
    <UPage>
        <HeaderCustom />
        <template #left>
            <UPageAside :ui="asideUI">
                <template #top>
                    <slot name="left-top" />
                </template>
                <slot name="left" />
                <template #bottom>
                    <slot name="left-bottom" />
                </template>
            </UPageAside>
        </template>
        <template #right>
            <UPageAside :ui="asideUI">
                <template #bottom>
                    <slot name="right-bottom" />
                </template>
                <slot name="right" />
                <template #top>
                    <slot name="right-top" />
                </template>
            </UPageAside>
        </template>
        <UPageBody class="px-4 sm:px-6">
            <slot />
        </UPageBody>
        <FooterCustom />
    </UPage>
</template>