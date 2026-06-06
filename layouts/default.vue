<template>
    <div class="flex min-h-screen flex-col mx-auto w-full text-center">
        <Header class="border-b px-4 py-3"
            :is-mobile="isMobile" />
        <main class="flex-1 bg-gray-100 py-5">
            <slot />
        </main>
        <Footer class="border-t px-4 py-3 text-sm text-gray-500"/>
    </div>
</template>
<script setup lang="ts">
const isMobile = ref(false)
let mql: any

const updateIsMobile = () => {
    isMobile.value = mql.matches
}

onMounted(() => {
    mql = window.matchMedia('(max-width: 768px)')
    updateIsMobile()
    mql.addEventListener('change', updateIsMobile)
})

onBeforeUnmount(() => {
    if (mql) mql.removeEventListener('change', updateIsMobile)
})

</script>