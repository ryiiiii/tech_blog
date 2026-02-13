<template>
    <h2 class="mb-10 text-lg font-semibold tracking-tight md:text-2xl">記事一覧</h2>
    <div class="grid md:grid-cols-3 grid-cols-1 gap-5 mx-8">
    <div v-for="article in allArticle">
        <a :href="`${article.path}`">
        <div class="rounded overflow-hidden shadow-lg">
            <div class="pb-4">
                <div class="py-2 font-bold text-xl bg-indigo-200">{{ article.title }}</div>
                <!-- <p class="text-gray-700 text-base pt-4">{{ article.body.value[4]?.[2] }}</p> -->
                 <p class="text-gray-700 text-base pt-4">{{ article.body.value[4]?.[2] }}</p>
            </div>
            <div v-for="tag in tagsConvertToArray(article.body.value[6]?.[2] ? article.body.value[6]?.[2].toString() : '')" class="inline-block text-gray-200">
                <span  class="inline-block bg-indigo-500 rounded-full px-3 py-1 text-sm font-semibold mr-2 mb-2">#{{ tag }}</span>
            </div>
      <p class="text-right px-4 underline">{{ article.body.value[2]?.[2] }}</p>
        </div>
        </a>
    </div>
    </div>
</template>
<script setup lang="ts">
const { data: allArticle } = await useAsyncData(() => {
  return queryCollection('content').all()
})
const tagsConvertToArray = (tagObject: string) => {
  return tagObject.split(',');
}
</script>