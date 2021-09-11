全ページで共通で使うところ
Takenari-Yamamoto edited this page 26 seconds ago · 1 revision
デフォルトレイアウト
layouts/default.vue ファイルを追加することでメインレイアウトを設定できます。
これはレイアウトが指定されていない全てのページで使用されます。
ページコンポーネントを含むレイアウトを作成するときには コンポーネントを記述することを忘れないようにしてください。

レイアウトに必要なのは、ページコンポーネントをレンダリングするための 3 行のコードだけです。

layouts/default.vue
<template>
  <Nuxt />
</template>
ナビゲーションやヘッダー、フッターのようなコンポーネントもここに追加できます。

layouts/default.vue
<template>
  <div>
    <TheHeader />
    <Nuxt />
    <TheFooter />
  </div>
</template>