---
title: "kintoneの「似ている過去のレコード」を、データを外に出さずブラウザ内のTF-IDFで探す"
emoji: "🔎"
type: "tech"
topics: ["kintone", "javascript", "tfidf", "indexeddb", "transformersjs"]
published: true
published_at: 2026-12-06 08:00
---

kintoneのレコードを開くと、**文章が似ている過去のレコード**を横に並べて表示するプラグインを作りました（試作版）。

日報、議事録、問い合わせ、障害記録のように「前にも同じようなことがあった気がする…」というアプリで、過去の対応をすぐ見つけられるようにするためのものです。

この手の機能は、外部の検索サービスやAI APIにレコードを送れば作れます。ただ、kintoneに入っているのは社内の情報なので、**「外部に送ります」と言った時点で導入のハードルが一気に上がります**。

そこでこのプラグインでは、

- 索引は**各利用者のブラウザの中（IndexedDB）** に作る
- 検索も**ブラウザの中**で計算する
- レコードの内容はkintoneとブラウザの間から出ない

という作りにしました。サーバーはありません。この記事では、その中身を紹介します。

## 構成

```
js/
├── similar-core.js   画面に依存しないロジック（分かち書き・TF-IDF・差分同期）
├── desktop.js        レコード画面への表示、IndexedDB、AIモデルの読み込み
└── config.js         プラグイン設定画面
```

`similar-core.js` はブラウザでもNode.jsでも動くように、UMDっぽく書いています。

```js
(function (root, factory) {
  if (typeof module === 'object' && module.exports) module.exports = factory();
  else root.SimilarCore = factory();
})(typeof self !== 'undefined' ? self : this, function () { /* ... */ });
```

kintoneのAPIやIndexedDBは外から渡すようにしているので（後述）、**kintoneにアップロードしなくても、Node.jsで分かち書きや検索結果を確かめられます**。プラグインは確認のたびにzipを作ってアップロードし直す必要があるので、これがかなり効きます。この記事の出力例も、全部Node.jsで実行したものです。

## 検索方式は2つ

| | 文字の一致（標準） | AI意味検索（試験的） |
|---|---|---|
| 仕組み | 文字2-gramのTF-IDF＋コサイン類似度 | 埋め込みベクトル（multilingual-e5-small） |
| 準備 | なし。すぐ使える | 初回に約100MBのモデルをダウンロード |
| 得意 | 言い回しが近い文章 | 言い回しが違っても意味が近い文章 |

まずは標準の「文字の一致」から説明します。

## 日本語を「形態素解析なし」で分ける

日本語の検索といえば形態素解析ですが、辞書をブラウザに読み込むと重くなります。そこで、**文字の種類で区切ってから2文字ずつに分ける**という割り切った方法にしました。

```js
// 英数字の単語 / 漢字の連なり / カタカナの連なり に分ける。
// ひらがな（助詞・語尾）は似ているかどうかの判断を薄めるので使わない。
var SEG_RE = /[a-z0-9]+(?:[._-][a-z0-9]+)*|[㐀-鿿豈-﫿々〆ヶ]+|[ァ-ヺー]+/g;

function tokenize(text) {
  var s = normalize(text);   // NFKC → 小文字 → 空白をまとめる
  var out = [], m;
  SEG_RE.lastIndex = 0;
  while ((m = SEG_RE.exec(s)) !== null) {
    var t = m[0];
    if (/^[a-z0-9]/.test(t)) { if (t.length > 1 || /\d/.test(t)) out.push('w:' + t); continue; }
    var chars = Array.from(t);
    if (chars.length === 1) { if (t !== 'ー') out.push(t); continue; }
    for (var i = 0; i < chars.length - 1; i++) out.push(chars[i] + chars[i + 1]);
  }
  return out;
}
```

ポイントは3つです。

1. **最初にNFKCで正規化**：全角の「３Ｆ」も半角の「3f」も同じになります。
2. **ひらがなは捨てる**：「が」「を」「した」「ところ」はどの文章にも出てくるので、残すと「なんとなく全部似ている」状態になってしまいます。
3. **英数字は単語のまま**：`ver2.1` や `ERR-404` のような型番やエラーコードはバラさずに1語として扱います。先頭に `w:` をつけて、漢字の2-gramと混ざらないようにしています。

実際に分けてみるとこうなります。

```js
tokenize('プリンター（3F）で紙詰まりが発生。トレイ２を確認したところ解消')
// → ["プリ","リン","ンタ","ター","w:3f","紙詰","発生","トレ","レイ","w:2","確認","解消"]
```

「紙詰まり」の「まり」がひらがななので、「紙詰」だけが残っています。それでも、意味の芯になる漢字とカタカナはちゃんと拾えています。

## TF-IDFとコサイン類似度

分けた語を、TF-IDFでベクトルにします。

```js
// IDF：多くのレコードに出てくる語ほど軽くする
idf.set(term, Math.log((N + 1) / (n + 1)) + 1);

// TF：同じ語がたくさん出ても重くなりすぎないよう対数をとる
var w = (1 + Math.log(count)) * idf;
```

ベクトルの長さを1にそろえておけば、**内積がそのままコサイン類似度**になります。レコードごとの語はせいぜい数百種類なので、ベクトルは `Map` で疎に持ち、小さいほうの `Map` を回して内積を取っています。

```js
function sparseDot(a, b) {
  if (a.size > b.size) { var t = a; a = b; b = t; }
  var s = 0;
  a.forEach(function (w, term) { var v = b.get(term); if (v) s += w * v; });
  return s;
}
```

4件だけの小さな例で試すと、こうなりました。

```
検索文：プリンター（3F）で紙詰まりが発生。トレイ２を確認したところ解消

#1 3階のプリンターで紙詰まり。トレイを開けて紙を取り除いたら直った   0.389
#4 複合機で用紙が詰まる。給紙トレイ２のローラー清掃で解消           0.267
#3 プリンターのトナー切れ。総務に交換を依頼                         0.227
#2 会議室のプロジェクターが映らない。HDMIケーブルを差し直して解決   0.030
```

関係ないプロジェクターの話はほぼ0で、紙詰まりの話が一番上に来ています。

一方で、#4の「複合機で用紙が詰まる」は、意味としては一番近いのに2位です。「プリンター」と「複合機」、「紙詰まり」と「用紙が詰まる」は、文字としては一致しないからです。**これが文字の一致の限界**で、AI意味検索を用意した理由でもあります。

## kintoneからの読み込み：差分同期

毎回全レコードを取ってくると重いので、2回目以降は**前回の同期以降に更新されたレコードだけ**を取ってきて、IndexedDBに上書きしています。

```js
/** 新しい順（$id 降順）のシーク型ページング */
function syncPageQuery(config, sinceIso, beforeId) {
  var cond = [];
  if (sinceIso) cond.push(config.updatedField + ' >= ' + q(sinceIso));
  if (beforeId) cond.push('$id < ' + beforeId);
  return (cond.length ? cond.join(' and ') + ' ' : '') + 'order by $id desc limit ' + PAGE;
}
```

```
初回：    order by $id desc limit 500
2回目以降：更新日時 >= "2026-11-30T09:00:00Z" and $id < 1200 order by $id desc limit 500
```

いくつか工夫しています。

- **`offset` を使わない**：kintoneの `offset` は上限があり、大きくなるほど遅くなります。前のページの最後の `$id` より小さいものを取る「シーク型」にしています。
- **新しい順に取る**：対象件数の上限（初期値3,000件）で打ち切ったときに、新しいレコードが残るようにしています。
- **同期を始めた時刻から1分戻して記録する**：同期している最中に更新されたレコードを、次回取りこぼさないようにするためです。少し重複して取ってきても、IDで上書きするだけなので問題ありません。

```js
var last = new Date(startedAt.getTime() - 60000).toISOString().replace(/\.\d{3}Z$/, 'Z');
```

### 設定が変わったら作り直す

検索に使うフィールドや検索方式を変えたのに古い索引を使い続けると、結果がおかしくなります。そこで、設定から「署名」を作って索引と一緒に保存し、違っていたら全部作り直しています。

```js
function configSignature(c) {
  return JSON.stringify(['v2', c.textFields, c.titleField, c.dateField, c.mode, c.mode === 'ai' ? c.modelId : '']);
}
```

先頭の `'v2'` は、索引の形式を変えたときに手で上げる番号です。

### 依存を外から渡す

同期と検索のエンジンは、kintoneのAPIとIndexedDBを直接は触りません。

```js
/**
 * deps:
 *   fetchRecords(query, fields) -> Promise<records[]>
 *   store: { getMeta, setMeta, getAll, putMany, clear }
 *   embed(texts[]) -> Promise<number[][]>
 */
function createEngine(config, deps) { /* ... */ }
```

本番では `kintone.api` とIndexedDBを渡し、Node.jsでは配列を返す関数とメモリ上のストアを渡します。冒頭の「Node.jsで確かめられる」は、この作りのおかげです。

IndexedDBのデータベース名は `kintone-similar-{ホスト名}-{アプリID}` にしています。同じブラウザで複数のkintone環境やアプリを使っても混ざりません。

## AI意味検索（試験的）：Transformers.jsでブラウザ内埋め込み

「複合機」と「プリンター」を近いと判断するには、意味のベクトル（埋め込み）が必要です。これも外部APIを使わず、[Transformers.js](https://huggingface.co/docs/transformers.js) でブラウザの中で計算しています。

```js
var TRANSFORMERS_URL = 'https://cdn.jsdelivr.net/npm/@huggingface/transformers@4.3.2/dist/transformers.min.js';

extractorP = import(TRANSFORMERS_URL).then(function (T) {
  if (C.modelHost) { T.env.remoteHost = C.modelHost.replace(/\/?$/, '/'); }
  return T.pipeline('feature-extraction', C.modelId, { dtype: 'q8' });
});
```

- モデルは日本語に対応した `Xenova/multilingual-e5-small` を、8bit量子化（`q8`）で使っています。
- kintoneのプラグインには大きなファイルを入れられないので、ライブラリはCDNから、モデルはHugging Faceから読み込みます。**読み込むのはプログラムとモデルだけで、レコードの内容は送りません。**
- それでも外部に接続したくない会社向けに、**モデルの配信元を社内サーバーに変えられる**設定を用意しています。

### e5は `query:` と `passage:` をつける

e5系のモデルは、検索する側の文に `query: `、検索される側の文に `passage: ` をつける前提で学習されています。これを忘れると精度が落ちます。

```js
deps.embed(batch.map(function (d) { return 'passage: ' + snippet(d.text, 400); }))  // 索引を作るとき
deps.embed(['query: ' + snippet(text, 400)])                                       // 検索するとき
```

`pooling: 'mean', normalize: true` で長さ1のベクトルにしているので、ここでも内積がそのままコサイン類似度になります。

### 画面を固めないように16件ずつ

数千件の埋め込みを一気に計算すると、kintoneの画面が固まります。16件ずつ計算して、間に `setTimeout(0)` をはさんでブラウザに処理を返しています。進み具合は「ブラウザ内で索引を作成中… 320 / 3000」のように表示しています。

```js
return new Promise(function (r) { setTimeout(r, 0); }).then(step); // 画面を固めない
```

### 最低類似度の初期値が全然違う

設定で「最低類似度」を空にしたときの初期値は、方式ごとに大きく変えています。

```js
var DEFAULT_MIN = { ngram: 15, ai: 80 };
```

TF-IDFのスコアは関係ない文章なら0近くまで下がりますが、e5の類似度は**関係ない文章同士でもかなり高めに出ます**。同じ「%」で表示しているので、使う人が混乱しないように、方式ごとに足切りを変えています。

## 画面まわりの小さな工夫

- **詳細画面**：開いたら自動で検索して表示します。
- **作成・編集画面**：入力途中で「入力内容に似た過去レコードを探す」ボタンを押すと探します。画面を開いた時点で裏で同期だけ始めておき、ボタンを押したときに待たなくていいようにしています。
- **「約1年前」バッジ**：日付フィールドを見て、ちょうど1〜5年前（±30日）のレコードに印をつけます。「去年の今ごろも同じことが起きていた」に気づけるようにするためです。
- **表示場所**：フォームにスペースを置けばそこに、なければレコード上部に表示します。

## 気づいている課題

- **削除されたレコードが索引に残る**：差分同期は「更新されたもの」しか取ってこないので、削除は検知できません。今は「索引を作り直す」ボタンで対応しています。
- **閲覧権限**：索引は利用者ごとのブラウザに、その人がAPIで読めるレコードだけで作られます。なので権限を越えて見えることはありませんが、**同じPCを複数人で使う場合は、前の人の索引がブラウザに残ります**。
- **ひらがなだけの言葉**：「おさまり」「ずれ」のようなひらがなだけの言葉は、文字の一致では拾えません。

## まとめ

- 「外部に送らない」を守るなら、**ブラウザの中で索引を作る**という選択肢がある
- 日本語でも、**文字種で区切って2-gram＋ひらがなを捨てる**だけで、それなりに使える類似検索になる
- kintoneからの読み込みは、**シーク型ページング＋更新日時の差分同期**で軽くできる
- 意味で探したいなら、**Transformers.js＋multilingual-e5**でブラウザ内でも埋め込みが作れる
- ロジックをkintoneから切り離しておくと、**Node.jsで手早く確かめられる**
