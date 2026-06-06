<template>
    <h2 class="mb-10 text-lg font-semibold tracking-tight md:text-2xl">プロフィール</h2>
    <div class="md:w-3/5 m-auto">
        <img src="/assets/img/profile.png" alt="プロフィール画像" class="rounded-full w-32 h-32 md:w-48 md:h-48 object-cover mx-auto">
        <table class="table mt-6 px-3 md:px-10 text-sm md:text-base text-left border-collapse border border-black">
            <tr>
                <th class="table-column-label">名前</th>
                <td class="table-data">Ryiiiii</td>
            </tr>
            <tr>
                <th class="table-column-label ">職業</th>
                <td class="table-data">ソフトウェアエンジニア</td>
            </tr>
            <tr>
                <th class="table-column-label">経歴</th>
                <td class="table-data">2018/9にエンジニアとしてのキャリアを開始。SES事業会社2社で勤務し、主に通信キャリア系の案件で開発業務に従事。その後リサーチ会社の社内システムのプロジェクトマネジャーとして従事。2026/2から個人事業主として開発案件に参画。</td>
            </tr>
            <tr>
                <th class="table-column-label">技術</th>
                <td class="table-data">Java/Spring Boot,TypeScript/Vue.js/Nuxt.js,Dart/Flutterなど</td>
            </tr>
            <tr>
                <th class="table-column-label">資格</th>
                <td class="table-data">基本情報技術者試験,Java SE8 Gold,AWS SAA</td>
            </tr>
        </table>
    </div>
</template>
<style scoped>
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer components {
  .table-column-label {
    @apply w-1/5 md:w-2/5 table-cell text-center font-bold align-top border border-black;
    background-color: var(--color-thirdary);
  }
  .table-data {
    @apply w-4/5 md:w-3/5 table-cell px-3 border border-black;
  }
}
</style>