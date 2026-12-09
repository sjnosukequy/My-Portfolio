<script setup lang="ts">
import type { SlotClass } from '@nuxt/ui';

definePageMeta({
    middleware: ['post-check'],
    layout: false
})

const route = useRoute()
const { data: page } = await useAsyncData(route.path, () => {
    return queryCollection('content').path(route.path).first()
})


const backButtonUI = ref<{ base: SlotClass, leadingIcon: SlotClass }>({
    base: 'text-2xl font-normal font-serif',
    leadingIcon: ''
});
const data = page.value?.body.toc?.links;

// await new Promise(resolve => setTimeout(resolve, 5000))
// console.log(page)

</script>

<template>
    <NuxtLayout name="post">
        <!-- Wait for async headings before Nuxt fires page:loading:end for the TOC. -->
        <Suspense suspensible timeout="0">
            <template #default>
                <UContainer>
                    <div class="lg:hidden">
                        <UButton icon="i-lucide-arrow-left" size="md" variant="link" to="/" color="neutral"
                            :ui="backButtonUI" id="post-back-button">Home</UButton>
                    </div>
                    <div class="p-5">
                        <PostRender :page="page" />
                    </div>
                </UContainer>
            </template>
            <template #fallback>
                <Loader class="mt-[150px]" />
            </template>
        </Suspense>
        <template #left-top>
            <div class="hidden lg:block pl-3">
                <UButton icon="i-lucide-arrow-left" size="md" variant="link" to="/" color="neutral" :ui="backButtonUI"
                    id="post-back-button">Home</UButton>
            </div>
        </template>
        <template #left-bottom v-if="data?.length">
            <PostAnchors :links="data" class="mt-auto" />
        </template>
    </NuxtLayout>
</template>
