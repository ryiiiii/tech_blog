<template>
    <h2 class="mb-10 text-lg font-semibold tracking-tight md:text-2xl">記事詳細</h2>
    <div class="m-auto md:max-w-4xl w-4/5">
      <ContentRenderer v-if="articleDetail" :value="articleDetail" class="text-left rounded-lg border border-black p-8 my-8 prose max-w-none"/>
      <div v-else>コンテンツが見つかりませんでした。</div>
    </div>
</template>
<script setup lang="ts">
const route = useRoute()
const { data: articleDetail } = await useAsyncData(() => {
  return queryCollection('content').path(route.path).first()
})
</script>