# CSS Flexbox 完全ガイド

## 作成日
2026-06-06

## 要約
CSS Flexbox 完全ガイド。

## タグ
CSS,flexbox

## 主なプロパティ一覧

| 種別 | プロパティ | 説明 |
|---|---|---|
| コンテナ | `display: flex` | Flexコンテナを有効化 |
| コンテナ | `flex-direction` | 主軸の向き |
| コンテナ | `flex-wrap` | 折り返しの制御 |
| コンテナ | `justify-content` | 主軸方向の配置 |
| コンテナ | `align-items` | 交差軸方向の配置 |
| コンテナ | `align-content` | 複数行の交差軸配置 |
| コンテナ | `gap` | 子要素間の間隔 |
| 子要素 | `flex-grow` | 余白を伸びて取る比率 |
| 子要素 | `flex-shrink` | コンテナが狭いとき縮む比率 |
| 子要素 | `flex-basis` | 伸縮前の基本サイズ |
| 子要素 | `flex` | grow / shrink / basis の一括指定 |
| 子要素 | `align-self` | 個別の交差軸配置 |
| 子要素 | `order` | 並び順の変更 |

---

## 1. flex-direction — 主軸の向き

子要素をどの方向に並べるかを決めます。

```css
.container {
  display: flex;
  flex-direction: row;           /* 横並び（デフォルト） */
  /* flex-direction: row-reverse;    横並び・逆順 */
  /* flex-direction: column;         縦並び */
  /* flex-direction: column-reverse; 縦並び・逆順 */
}
```

---

## 2. justify-content — 主軸方向の配置

主軸（flex-direction の向き）に沿って、子要素をどう配置するか。

```css
.container {
  display: flex;
  justify-content: flex-start;    /* 先頭揃え（デフォルト） */
  /* justify-content: flex-end;      末尾揃え */
  /* justify-content: center;        中央揃え */
  /* justify-content: space-between; 両端揃え・均等間隔 */
  /* justify-content: space-around;  各要素の両側に均等な余白 */
  /* justify-content: space-evenly;  全隙間を均等に */
}
```

---

## 3. align-items — 交差軸方向の配置

主軸に垂直な方向（交差軸）での子要素の揃え方。

```css
.container {
  display: flex;
  align-items: stretch;     /* コンテナの高さに引き伸ばす（デフォルト） */
  /* align-items: flex-start;  先頭揃え */
  /* align-items: flex-end;    末尾揃え */
  /* align-items: center;      中央揃え */
  /* align-items: baseline;    テキストのベースライン揃え */
}
```

---

## 4. flex-wrap — 折り返し

子要素がコンテナからはみ出したとき、折り返すかどうか。

```css
.container {
  display: flex;
  flex-wrap: nowrap;         /* 折り返さない（デフォルト） */
  /* flex-wrap: wrap;           折り返す */
  /* flex-wrap: wrap-reverse;   逆方向に折り返す */
}
```

---

## 5. flex-grow / flex-shrink / flex-basis — 子要素の伸縮

### flex-grow

余白をどれだけ伸びて取るか。数値が大きいほど多く取る。

```css
.item-a { flex-grow: 2; } /* 余白を2/3取る */
.item-b { flex-grow: 1; } /* 余白を1/3取る */
```

### flex-shrink

コンテナが狭いとき、どれだけ縮むか。`0` にすると縮まない。

```css
.sidebar { flex-shrink: 0; width: 240px; } /* 幅を固定・縮まない */
.main    { flex-shrink: 1; }               /* コンテナに合わせて縮む（デフォルト） */
```

### flex-basis

伸縮前の基本サイズ。`width` より優先される。

```css
.item { flex-basis: 200px; } /* 基本サイズを200pxに */
```

### flex（一括指定）

`flex: grow shrink basis` の順で記述。

```css
.item { flex: 1; }            /* flex: 1 1 0% と同等 */
.item { flex: 1 0 200px; }    /* grow:1, shrink:0, basis:200px */
```

---

## 6. align-self / order — 個別制御

### align-self

コンテナの `align-items` を子要素単体で上書き。

```css
.container { align-items: center; }

.item-b { align-self: flex-end; }  /* Bだけ末尾揃えに */
```

### order

HTML の順番を変えずに、視覚的な並びを変える。数値が小さいほど前に来る（デフォルトは `0`）。

```css
.item-a { order: 3; }
.item-b { order: 1; } /* 最初に表示 */
.item-c { order: 2; }
```

---

## よくある実装パターン

### 水平・垂直中央揃え

```css
.container {
  display: flex;
  align-items: center;
  justify-content: center;
}
```

### サイドバー固定レイアウト

```css
.layout {
  display: flex;
}

.sidebar {
  flex-shrink: 0;
  width: 240px;
}

.main {
  flex: 1; /* 残りのスペースを全て使う */
}
```

### カードグリッド（折り返しあり）

```css
.card-list {
  display: flex;
  flex-wrap: wrap;
  gap: 16px;
}

.card {
  flex: 1 1 280px; /* 最低280px、余白は均等に伸びる */
}
```

### ナビゲーションバー

```css
.nav {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.nav-logo {
  flex-shrink: 0; /* ロゴは縮まない */
}

.nav-links {
  display: flex;
  gap: 24px;
}
```
