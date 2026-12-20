---
title: "検索から見つけてもらうSEOとページ設計"
free: false
---

小さなWebアプリは、作って公開しただけでは、なかなか見つけてもらえません。広告を出すわけでもない個人開発では、検索から来てもらうことが大きな入口になります。

とはいえ、SEOのために小手先の工夫を重ねる必要はないと思っています。やっているのは、「何ができるページなのか」を、人にも検索エンジンにも正直に伝えることです。この章では、そのための置き方を順に紹介します。

## 1. 狙うキーワードは「困っている人の言葉」で置く

まず考えるのは、どんな言葉で検索する人に届けたいかです。作り手の言葉ではなく、困っている人の言葉で考えます。

| 作り手の言葉 | 検索する人の言葉の例 |
|---|---|
| サブスクリプション管理ツール | サブスク 見直し、サブスク 月額 合計 |
| シフト給与シミュレーター | バイト 給料 計算、深夜割増 計算 |
| エクササイズデータベース | 筋トレ 種目 検索、部位別 種目 |

私のアプリで言えば、[サブスク棚卸し](https://nebourocket.github.io/subscription-audit/)、[バイト給料計算ツール](https://nebourocket.github.io/shift-salary/)、[筋トレ種目サーチ](https://nebourocket.github.io/exercise-search/)は、いずれも「やりたいこと」が名前から分かるようにしています。名前と説明が検索する人の言葉に近いほど、ページの内容と検索意図がそろいます。

狙う言葉は、一つのページに一つか二つで十分です。あれもこれも詰め込むと、何のページかぼやけてしまいます。

## 2. titleとdescription ― 検索結果の顔

検索結果に表示されるのが、`title` と `meta description` です。ここはページの顔なので、内容をそのまま言葉にします。

```html
<title>バイト給料計算ツール｜シフトから給料・深夜割増を計算</title>
<meta name="description"
  content="シフトの開始・終了時刻と時給から、給料の合計や深夜割増を計算できる無料ツールです。登録不要で、入力データはブラウザ内だけに保存されます。">
```

意識しているのは次の点です。

- titleの前半に、狙う言葉と「何ができるか」を置く
- descriptionは、できること＋安心材料（無料・登録不要・データは端末内のみ）を短く書く
- 実際にはできないことを書かない

とくに最後が大事だと思います。検索結果で期待させて、開いたら違う、という体験は、次に来てもらう機会を失います。正直な説明は、長い目で見て一番効きます。

## 3. canonical・OGP・Twitter Card ― 共有されたときの姿

ページのURLが共有されたときの見た目も整えます。関係する要素を表にまとめます。

| 要素 | 役割 |
|---|---|
| `canonical` | このページの正式なURLを示す |
| `og:title` / `og:description` | SNS共有時のタイトルと説明 |
| `og:image` | SNS共有時の画像（`og.svg` など） |
| `og:url` | 共有時の正式URL |
| `twitter:card` | Xで共有されたときのカード形式 |

```html
<link rel="canonical" href="https://example.github.io/my-app/">
<meta property="og:title" content="バイト給料計算ツール">
<meta property="og:description" content="シフトから給料と深夜割増を計算できる無料ツールです。">
<meta property="og:type" content="website">
<meta property="og:url" content="https://example.github.io/my-app/">
<meta property="og:image" content="https://example.github.io/my-app/og.svg">
<meta name="twitter:card" content="summary_large_image">
```

`canonical` で正式なURLを伝え、OGPとTwitter Cardで、リンクが貼られたときに内容が一目で分かる形にします。地味ですが外せません。

## 4. JSON-LD ― ページの種類を機械に伝える

構造化データとして、JSON-LDを入れています。Webアプリであることと、よくある質問を、機械が読み取れる形で伝えるためです。

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "WebApplication",
  "name": "バイト給料計算ツール",
  "applicationCategory": "FinanceApplication",
  "operatingSystem": "Web",
  "offers": { "@type": "Offer", "price": "0", "priceCurrency": "JPY" }
}
</script>
```

FAQも同じように書けます。

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [{
    "@type": "Question",
    "name": "入力したデータはどこに保存されますか？",
    "acceptedAnswer": {
      "@type": "Answer",
      "text": "お使いのブラウザの中だけに保存され、外部へ送信されません。"
    }
  }]
}
</script>
```

ここで大切なのは、JSON-LDに書く内容と、ページ本文に書く内容を一致させることです。本文にない質問を構造化データだけに書くようなことはしません。機械向けと人間向けで言っていることが同じ、という状態が健全だと思います。

## 5. sitemap.xmlとrobots.txt

検索エンジン向けの案内として、`sitemap.xml` と `robots.txt` を置いています。

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://example.github.io/my-app/</loc>
  </url>
</urlset>
```

```text
User-agent: *
Allow: /
Sitemap: https://example.github.io/my-app/sitemap.xml
```

1ページだけのアプリでも、置いておくことに意味はあります。「ここが公開ページです」と明示する形になるからです。手間も数分で済みます。

## 6. 使い方とFAQをページ内に置く理由

私のアプリでは、ツールの下に使い方とFAQの文章を置いています。これには三つの理由があります。

1. 初めて来た人が、迷わず使える
2. 「データはどこに保存されるのか」といった不安に、その場で答えられる
3. ページの内容が文章として伝わり、検索でも見つけてもらいやすくなる

とくに二つ目は、localStorageのみという設計とセットです。保存先やバックアップの方法をページ内に書いておくことで、安心して入力してもらえます。FAQには、実際に聞かれそうなことを先回りして書きます。

- 入力したデータはどこに保存されますか
- 端末を変えたらデータはどうなりますか
- 無料版と有料版の違いは何ですか
- 計算の前提（割増率など）は何ですか

計算の前提を書くことも大事です。給料計算なら、深夜割増や残業の扱いを明記しておくと、結果への納得感が変わります。

## 7. 内部リンクで、自分のアプリ同士をつなぐ

最後に、自分の他のアプリや記事へのリンクを、ページの末尾などに置いています。関連するツールがあれば、そちらも役に立つかもしれませんし、検索エンジンにとってもページ同士の関係が伝わります。

ただし、関係のないリンクを並べることはしません。「このツールを使った人なら、こちらも気になるかもしれない」という範囲に絞ります。リンクの文言も、「こちら」ではなく、行き先の内容が分かる言葉にします。

全体の流れを図にすると、こうなります。

```mermaid
flowchart LR
  A[検索する人] -->|キーワード| B[検索結果<br>title・description]
  B --> C[ページ<br>ツール本体]
  C --> D[使い方・FAQ]
  D --> E[安心して入力]
  C --> F[内部リンク<br>関連アプリ]
  G[sitemap・robots] --> B
  H[JSON-LD] --> B
```

## この章のまとめ

- [ ] 狙うキーワードを、困っている人の言葉で決めた
- [ ] titleとdescriptionに、できることと安心材料を正直に書いた
- [ ] canonical・OGP・Twitter Cardを設定した
- [ ] JSON-LD（WebApplication・FAQPage）を本文と一致させて入れた
- [ ] sitemap.xmlとrobots.txtを置いた
- [ ] 使い方とFAQをページ内に置き、保存先や計算の前提を説明した
- [ ] 関連する自分のアプリへ、内容の分かる文言でリンクした

見つけてもらう土台ができたら、次は収益化の形です。次の章では、買い切りで売るという選択について書きます。
