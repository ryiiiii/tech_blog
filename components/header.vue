<template>
    <header class="relative flex justify-between text-gray-200 font-bold">
        <h1 class="text-lg md:text-2xl tracking-tight">Ryiiiii Tech Blog</h1>
        <div v-if="isMobile" class="text-lg">
            <div v-if="showBar">
                <font-awesome-icon icon="fa-solid fa-bars" class="w-6 h-6 cursor-pointer" @click="updateShowBar" />
            </div>
            <div v-else class="flex flex-col absolute right-0 top-0 bg-gray-500/70 w-4/5 min-h-screen">
                <div class="fixed top-2 right-2" @click="updateShowBar">×</div>
                <NuxtLink to="/" active-class="text-black underline" class="mx-1 md:mx-4 hover:text-gray-50">記事一覧</NuxtLink>
                <NuxtLink to="/profile" active-class="text-black underline" class="mx-1 md:mx-4 hover:text-gray-50">プロフィール</NuxtLink>
            </div>
        </div>
        <div v-else class="text-lg">
            <NuxtLink to="/" active-class="text-black underline" class="mx-1 md:mx-4 hover:text-gray-50">記事一覧</NuxtLink>
            <NuxtLink to="/profile" active-class="text-black underline" class="mx-1 md:mx-4 hover:text-gray-50">プロフィール</NuxtLink>
        </div>
    </header>
</template>
<script setup lang="ts">
const props = defineProps({
  isMobile: Boolean
})

const showBar = ref(true)

const updateShowBar = () => {
  showBar.value = !showBar.value
}
</script>
<style scoped>
header {
  background-color: var(--color-primary);
}
</style>