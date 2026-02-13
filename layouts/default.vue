<template>
    <div class="flex min-h-screen flex-col mx-auto w-full text-center">
        <Header class="border-b px-4 py-3"/>
        <main class="flex-1 bg-gray-100 py-5">
            <slot />
        </main>
        <Footer class="border-t px-4 py-3 text-sm text-gray-500"/>
    </div>
</template>
<style>
html {
  font-family: "SN Pro", sans-serif;
  font-optical-sizing: auto;
  font-weight: 400;
  font-style: normal;
}
</style>