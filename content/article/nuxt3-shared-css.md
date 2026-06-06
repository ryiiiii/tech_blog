# Nuxt3 / Vue3 共通CSS設定ガイド
## 作成日
2026-06-06

## 要約
Nuxt3 / Vue3 共通CSS設定ガイド。

## タグ
Vue.js3,Nuxt.js3,CSS

## アプローチ一覧

| 用途 | 方法 |
|---|---|
| リセット・body・フォント | `css: [...]` でグローバル読み込み |
| 色・サイズなどの変数 | SCSSの `additionalData` で自動注入 |
| コンポーネント固有スタイル | `<style scoped>` |
| ちょっとしたグローバル追加 | `app.vue` の非scoped style |

---

## 1. グローバルCSSファイル（最も基本）

`assets/css/main.css` を作成し、`nuxt.config.ts` で読み込みます。

```ts
// nuxt.config.ts
export default defineNuxtConfig({
  css: ['~/assets/css/main.css'],
})
```

リセットCSS、フォント定義、CSS変数など「全ページ共通のベース」を書く場所です。

```css
/* assets/css/main.css */
:root {
  --color-primary: #3b82f6;
  --font-base: 'Inter', sans-serif;
}

*, *::before, *::after {
  box-sizing: border-box;
}

body {
  font-family: var(--font-base);
  margin: 0;
}
```

---

## 2. SCSS変数・ミックスイン（コンポーネント間で共有）

変数やmixinは `vite.css.preprocessorOptions` を使うと、**自動でどのコンポーネントにも注入**できます（`@import` 不要）。

### インストール

```bash
npm install -D sass
```

### nuxt.config.ts の設定

```ts
export default defineNuxtConfig({
  css: ['~/assets/css/main.css'],
  vite: {
    css: {
      preprocessorOptions: {
        scss: {
          additionalData: '@use "~/assets/css/_variables.scss" as *;',
        },
      },
    },
  },
})
```

### 変数・ミックスインの定義

```scss
/* assets/css/_variables.scss */
$color-primary: #3b82f6;
$spacing-md: 1rem;

@mixin flex-center {
  display: flex;
  align-items: center;
  justify-content: center;
}
```

### コンポーネントでの使用

`@import` なしでそのまま使えます。

```vue
<style scoped lang="scss">
.card {
  color: $color-primary;
  padding: $spacing-md;

  &__icon {
    @include flex-center;
  }
}
</style>
```

---

## 3. `app.vue` の非scoped style（軽いグローバル追加）

小規模なプロジェクトなら `app.vue` に直接書くのも手です。

```vue
<!-- app.vue -->
<template>
  <NuxtPage />
</template>

<style>
/* scoped なし = グローバルに適用 */
h1, h2, h3 {
  line-height: 1.3;
}
</style>
```

---

## 推奨ファイル構成

```
assets/
└── css/
    ├── main.css          # nuxt.config で読み込む（リセット・変数）
    ├── _variables.scss   # SCSS変数（vite で自動注入）
    ├── _mixins.scss      # SCSSミックスイン
    └── _typography.scss  # 見出し・本文スタイル
```

`main.css` でまとめて `@use` / `@forward` して管理するのがきれいです。

```css
/* main.css */
@use './_typography.scss';
```
