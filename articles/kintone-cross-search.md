---
title: "kintoneの画面をAlt+ドラッグで囲むだけで、複数アプリを横断検索するJS"
emoji: "🔍"
type: "tech"
topics: ["kintone", "javascript", "shadowdom", "検索"]
published: true
published_at: 2026-12-08 08:00
---

kintoneで「この人、他のアプリにも出てきたっけ？」と思ったとき、アプリを1つずつ開いて検索するのは面倒です。kintoneの標準の全体検索もありますが、アプリを絞り込んだり、画面に出ている文字からそのまま探したりはできません。

そこで、**kintoneの画面の上をAlt+ドラッグで囲むと、囲んだ文字で、設定した複数のアプリをまとめて検索する**カスタマイズJSを作りました（試作版）。ファイル1つ（約300行）で、APIトークンも不要です。

![](/images/kintone-cross-search/screenshot.png)
*模擬のkintone画面での動作。「河野 祐作 みどり商事」で、顧客管理・問い合わせ・ゲストスペースのアプリをまとめて検索しています*

もとは、Alt+ドラッグで囲んだ文字を検索するブラウザ拡張「Seamless Region Search」を、kintone向けに作り変えたものです。

## 使い方

- **Altを押しながらドラッグ**：囲んだ範囲の文字で検索
- **文字を選んで Alt+K**：選んだ文字で検索（何も選ばずに押すと検索欄が開く）
- **右下の「横断検索」ボタン**：検索欄を開く

コード全体は記事の最後に載せています。ファイル先頭の `CONFIG.apps` に検索したいアプリを書いて、kintoneシステム管理の「JavaScript / CSSでカスタマイズ」に入れるだけです。

```js
const CONFIG = {
  apps: [
    { id: 12 },                                 // 文字列・リッチエディター・リンクのフィールドを全部検索
    { id: 34, fields: ["顧客名", "担当者名"] },  // 検索するフィールドを、フィールドコードで指定
    { id: 56, guestSpaceId: 3 },                // ゲストスペースのアプリ
  ],
  perApp: 5,
  button: true,
  shortcut: "k"
};
```

検索は**ログイン中のユーザーの権限**で `kintone.api` を使って行います。なので、見る権限のないアプリやレコードは結果に出ません。権限の仕組みを自分で作り直す必要がないのが、カスタマイズJSで作るいちばんの利点です。

## 1. 囲んだ範囲の文字を拾う

ドラッグで囲んだ四角の中の文字をどう取るかが、最初の課題でした。

`Range` や `Selection` を使う方法もありますが、kintoneの画面は表やdivが入り組んでいて、四角い範囲の文字だけをきれいに取るのは大変です。そこで、**四角の中に9×7の格子状の点を打ち、それぞれの点にある要素を `document.elementFromPoint()` で拾う**という方法にしました。

```js
function regionText(x1, y1, x2, y2) {
  const l = Math.min(x1, x2), t = Math.min(y1, y2), r = Math.max(x1, x2), b = Math.max(y1, y2);
  const area = Math.max(1, (r - l) * (b - t)), seen = new Set(), texts = [];
  for (let i = 0; i <= 8; i++) for (let j = 0; j <= 6; j++) {
    const n = document.elementFromPoint(l + (r - l) * i / 8, t + (b - t) * j / 6);
    if (!n || n === host || seen.has(n)) continue;
    seen.add(n);
    const rc = n.getBoundingClientRect();
    if (rc.width * rc.height > area * 6) continue;   // 大枠の要素は文字を拾いすぎる
    const s = (n.innerText || n.textContent || "").trim();
    if (s && s.length <= 200) texts.push(s);
  }
  return Array.from(new Set(texts)).join(" ").replace(/\s+/g, " ").trim().slice(0, 200);
}
```

ポイントは、**囲んだ範囲の6倍より大きい要素は無視する**ところです。点が要素のすき間に落ちると、外側の大きなdivが拾われて、画面じゅうの文字が入ってしまいます。それを防いでいます。

### 項目名を検索語から外す

kintoneの画面を囲むと、値と一緒に「名前」「電話番号」のような**項目名**も拾ってしまいます。これらは検索語にしても意味がないので、よくある項目名のリストで外しています。

```js
const STOP = new Set(["名前", "氏名", "お名前", "フリガナ", "電話", "電話番号", "メール", "メールアドレス",
  "住所", "郵便番号", "会社名", "担当", "担当者", "件名", "内容", "備考", "ステータス", /* ... */]);
```

実際に、レコード画面の「名前 / 会社名 / 電話番号」の部分を囲んだときの文字を通すと、こうなります。

```js
termsOf("名前 河野 祐作 会社名 みどり商事 電話番号 03-1234-5678", true)
// → ["河野", "祐作", "みどり商事", "03-1234-5678"]
```

1文字だけの言葉（数字は除く）も外し、検索語は最大5つまでにしています。

### ドラッグの直後のクリックを止める

Alt+ドラッグを終えた瞬間にマウスを離すと、ブラウザは `click` も発火させます。リンクの上で離すと、そのリンクが開いてしまいます。そこで、ドラッグの直後の `click` を1回だけ止めています。

```js
document.addEventListener("click", e => {
  if (suppressClick) { suppressClick = false; e.preventDefault(); e.stopPropagation(); }
}, true);
```

マウスのイベントは全部**キャプチャフェーズ**（第3引数 `true`）で受けています。kintoneの画面側のハンドラーより先に受け取るためです。

## 2. 「どれかを含む」で探して、「たくさん含む」順に並べる

囲んだ範囲から拾う言葉には、どうしても余計なものが混ざります。「河野 祐作 みどり商事」で**全部を含む（AND）**レコードを探すと、余計な言葉が1つ入っただけで何も見つからなくなります。

そこで、**どれかを含む（OR）**レコードを取ってきて、**いくつ含んでいたか**でブラウザ側で並べ替えています。

```js
// 言葉ごとに、全フィールドへの like を or でつなぎ、さらに言葉どうしを or でつなぐ
const cond = terms.map(t => "(" + m.codes.map(c => c + ' like "' + esc(t) + '"').join(" or ") + ")").join(" or ");
const r = await get("records", a.guestSpaceId, {
  app: a.id, query: cond + " order by $id desc limit " + FETCH, /* ... */
});
```

組み立てられるクエリは、例えばこうなります。

```
(顧客名 like "河野" or 備考 like "河野") or (顧客名 like "祐作" or 備考 like "祐作") order by $id desc limit 50
```

取ってきたら、各レコードの文字をつなげて、検索語をいくつ含むかを数えます。

```js
const score = nt.filter(t => all.includes(t)).length;
// ...
.sort((x, y) => y.score - x.score || Number(y.id) - Number(x.id));
```

結果には「3/3語」「2/3語」のようなバッジをつけています。冒頭のスクリーンショットでは、「河野 祐作」さん本人（3/3語）が一番上に、同じ名字の「河野 太郎」さん（1/3語）が下に来ています。

### kintoneの `like` の制約

中で使っているのはkintoneのクエリの `like`（含む）なので、kintoneのキーワード検索と同じ制約があります。

- 日本語は、言葉の途中の文字でも見つかる
- **英数字は単語単位**（「kin」では「kintone」が見つからない）

クエリを組み立てるときは、`\` と `"` をエスケープしています。それでも使えない記号が入っていてエラー（`GAIA_IQ11` など）になったときは、「使えない記号が入っている可能性があります」と表示しています。

1アプリから最大50件を取り、上位5件を表示します。それより多いときは「一覧で見る」から、**同じ条件のクエリをつけたURL**でそのアプリの一覧を開けるようにしています。

## 3. アプリの情報を集める（権限が足りないときの代わりの手）

検索の前に、アプリごとに次の情報を集めて、ページを開いている間は覚えておきます。

- アプリ名（`app.json`）
- 検索するフィールド（`app/form/fields.json` から、文字列・複数行・リッチエディター・リンクのもの）
- 結果のタイトルにするフィールド（`app/settings.json` のレコードタイトル）

ここで困ったのが、**一般ユーザーはフォームの設定を読めないことがある**ことです。その場合は、**レコードを1件だけ取ってきて、その中身からフィールドの種類を判断**しています。レコードのJSONには、各フィールドの `type` が入っているからです。

```js
try { props = (await get("app/form/fields", a.guestSpaceId, { app: a.id })).properties; }
catch (e) {
  const r = await get("records", a.guestSpaceId, { app: a.id, query: "limit 1" });
  props = {};
  if (r.records[0]) for (const [code, f] of Object.entries(r.records[0])) props[code] = { code, label: code, type: f.type };
}
```

レコードのタイトル設定が読めないときは、最初の文字列（1行）フィールドをタイトルにしています。

アプリごとの検索は `Promise.all` で並べて投げ、**1つのアプリが権限エラーになっても、他のアプリの結果はちゃんと出す**ようにしています（スクリーンショットの「アプリ 3」）。

## 4. kintoneの画面と混ざらないようにする

### Shadow DOMでCSSを分ける

検索パネルは、**Shadow DOMの中**に作っています。kintoneのCSSがパネルに効いてしまったり、逆にパネルのCSSがkintoneの画面を壊したりしないようにするためです。

```js
const host = document.createElement("div");
const root = host.attachShadow({ mode: "open" });
root.innerHTML = `<style>
  :host { all: initial; }
  /* ... */
</style>
<button class="fab" type="button" hidden>横断検索</button>
<div class="panel" role="dialog" aria-label="kintone横断検索" hidden>...</div>`;
```

`:host { all: initial; }` で、kintone側から継承されるスタイルも切っています。ドラッグ中に表示する黄緑の四角も、Shadow DOMの中に置いています。

### 検索結果は innerHTML を使わずに組み立てる

検索結果にはレコードの中身（ユーザーが入力した文字）が入るので、`innerHTML` は使わず、`textContent` と `<mark>` 要素を組み合わせてハイライトしています。

```js
// 文字列の中の検索語に印を付ける（innerHTMLは使わない）
function marked(text, terms) {
  const frag = document.createDocumentFragment(), n = norm(text);
  if (n.length !== text.length) { frag.appendChild(document.createTextNode(text)); return frag; }   // NFKCで長さが変わる文字があるときは印なし
  // ...
}
```

検索語の照合はNFKCで正規化してから行っています（全角の「ＡＢＣ」と半角の「abc」を同じに扱うため）。ただ、NFKCは「㈱」→「(株)」のように**文字数が変わる**ことがあります。そうなると、正規化後の位置と元の文字列の位置がずれて、ハイライトが変な場所につきます。なので、長さが変わる文字を含むときはハイライトをあきらめています。

### 古い検索結果で上書きしない

検索を続けて実行すると、前の検索の結果が後から返ってきて、新しい結果を上書きしてしまうことがあります。検索ごとに番号を振り、**最新の番号でなければ結果を捨てて**います。

```js
async function run(terms) {
  const my = ++runId;
  // ...
  const results = await Promise.all(CONFIG.apps.map(a => searchApp(a, terms).catch(e => ({ a, error: errorText(e) }))));
  if (my !== runId) return;   // もっと新しい検索が始まっていたら捨てる
  // ...
}
```

パネルを閉じたときも番号を進めているので、閉じた後に結果が返ってきても表示されません。

## 制限

- 試作版で、**本物のkintoneではまだ試していません**（模擬の画面で、実際のChromeを使って確認しています）。特に「一覧で見る」のリンクで一覧が絞り込まれるかと、アプリやフィールドが多いときの速さは、実環境での確認が必要です。
- テーブルの中のフィールド、数値・ドロップダウン・ユーザー選択などのフィールドは検索できません。
- スマホ版kintoneには未対応です。
- 設定はファイルを直接書き換える方式です。kintone全体に反映されるので、最初はテスト環境で試してください。

## コード全体

:::details cross-search.js（クリックで開く）

```js
/*
 * kintone横断検索 v0.1.0
 * kintoneシステム管理 →「JavaScript / CSSでカスタマイズ」に入れて使います（PC用のJavaScriptファイル）。
 *
 * 使い方
 *   ・Alt を押しながらドラッグ … 囲んだ範囲の文字で検索（メールや他の画面ではなく、kintoneの画面の上で）
 *   ・文字を選んで Alt+K       … 選んだ文字で検索（何も選ばずに押すと検索欄が開きます）
 *   ・右下の「横断検索」ボタン  … 検索欄を開きます
 *
 * 検索はログイン中のユーザーの権限で行います（APIトークン不要）。見る権限のないアプリやレコードは出ません。
 */
(function () {
  "use strict";

  /* ==================== 設定（ここだけ書き換えてください） ==================== */
  const CONFIG = {
    // 検索するアプリ。id はアプリのURL（/k/12/）の数字です。
    apps: [
      // { id: 12 },                               // 文字列・リッチエディター・リンクのフィールドを全部検索
      // { id: 34, fields: ["顧客名", "担当者名"] },  // 検索するフィールドを、フィールドコードで指定
      // { id: 56, guestSpaceId: 3 },              // ゲストスペースのアプリ（URLが /k/guest/3/56/ のとき）
    ],
    perApp: 5,        // 1つのアプリから表示する件数
    button: true,     // 右下に「横断検索」ボタンを出す
    shortcut: "k"     // Alt + この文字で開く（"" にすると無効）
  };
  /* ========================================================================== */

  if (window.__kxsLoaded || !window.kintone || !kintone.api) return;
  window.__kxsLoaded = true;

  const TEXT_TYPES = new Set(["SINGLE_LINE_TEXT", "MULTI_LINE_TEXT", "RICH_TEXT", "LINK"]);
  const MAX_TERMS = 5, FETCH = 50, MAX_FIELDS = 40, MIN_DRAG = 8;
  // 範囲から拾った文字に混じる項目名は、検索語にしない
  const STOP = new Set(["名前", "氏名", "お名前", "フリガナ", "ふりがな", "電話", "電話番号", "携帯", "メール", "メールアドレス", "住所", "郵便番号",
    "会社名", "担当", "担当者", "件名", "内容", "備考", "ステータス", "日付", "日時", "作成者", "更新者", "作成日時", "更新日時", "レコード番号", "詳細", "編集", "保存", "キャンセル"]);

  /* ---------- kintone API ---------- */
  const path = (p, g) => g ? "/k/guest/" + g + "/v1/" + p + ".json" : "/k/v1/" + p + ".json";
  const get = (p, g, params) => kintone.api(path(p, g), "GET", params);
  const recordUrl = (a, id) => (a.guestSpaceId ? "/k/guest/" + a.guestSpaceId + "/" : "/k/") + a.id + "/show#record=" + id;
  const listUrl = (a, query) => (a.guestSpaceId ? "/k/guest/" + a.guestSpaceId + "/" : "/k/") + a.id + "/?query=" + encodeURIComponent(query);

  // アプリごとの情報（名前・検索するフィールド・タイトルにするフィールド）。ページを開いている間は覚えておく。
  const metaCache = new Map();
  function getMeta(a) {
    if (metaCache.has(a.id)) return metaCache.get(a.id);
    const p = (async () => {
      const name = await get("app", a.guestSpaceId, { id: a.id }).then(r => r.name).catch(() => "アプリ " + a.id);
      let props = null;
      // フォームの設定を読めない権限のこともあるので、そのときはレコード1件の中身からフィールドの種類を知る
      try { props = (await get("app/form/fields", a.guestSpaceId, { app: a.id })).properties; }
      catch (e) {
        const r = await get("records", a.guestSpaceId, { app: a.id, query: "limit 1" });
        props = {};
        if (r.records[0]) for (const [code, f] of Object.entries(r.records[0])) props[code] = { code, label: code, type: f.type };
      }
      let codes = (a.fields && a.fields.length ? a.fields.filter(c => props[c]) : Object.keys(props))
        .filter(c => TEXT_TYPES.has(props[c].type)).slice(0, MAX_FIELDS);
      let title = null;
      try {
        const st = await get("app/settings", a.guestSpaceId, { app: a.id });
        if (st.titleField && st.titleField.code && props[st.titleField.code]) title = st.titleField.code;
      } catch (e) { /* 読めなければ下で決める */ }
      if (!title) title = codes.find(c => props[c].type === "SINGLE_LINE_TEXT") || codes[0] || null;
      return { name, codes, title, props };
    })();
    metaCache.set(a.id, p);
    p.catch(() => metaCache.delete(a.id));
    return p;
  }

  /* ---------- 検索 ---------- */
  const norm = s => String(s || "").normalize("NFKC").toLowerCase();
  const esc = s => s.replace(/\\/g, "\\\\").replace(/"/g, '\\"');
  function termsOf(text, fromRegion) {
    const seen = new Set(), out = [];
    for (const t of String(text || "").normalize("NFKC").split(/[\s、。,，:：;；/／()（）「」『』【】\[\]<>＜＞"'!?！？・…]+/)) {
      const w = t.trim(); if (!w || seen.has(w)) continue;
      if (w.length < 2 && !/^\d+$/.test(w)) continue;
      if (fromRegion && STOP.has(w)) continue;
      seen.add(w); out.push(w);
      if (out.length >= MAX_TERMS) break;
    }
    return out;
  }
  function plain(f) {
    if (!f) return "";
    const v = f.value;
    if (f.type === "RICH_TEXT") return new DOMParser().parseFromString(String(v || ""), "text/html").body.textContent || "";
    return Array.isArray(v) ? v.join(" ") : String(v == null ? "" : v);
  }

  async function searchApp(a, terms) {
    const m = await getMeta(a);
    if (!m.codes.length) return { a, m, error: "検索できる文字のフィールドがありません" };
    // どれかの言葉を含むレコードを取り、たくさん含む順に並べる（範囲で拾った余計な言葉があっても見つかるように）
    const cond = terms.map(t => "(" + m.codes.map(c => c + ' like "' + esc(t) + '"').join(" or ") + ")").join(" or ");
    const r = await get("records", a.guestSpaceId, {
      app: a.id, query: cond + " order by $id desc limit " + FETCH,
      fields: ["$id"].concat(m.codes, m.title && !m.codes.includes(m.title) ? [m.title] : []), totalCount: true
    });
    const nt = terms.map(norm);
    const hits = r.records.map(rec => {
      const texts = m.codes.map(c => ({ code: c, text: plain(rec[c]) }));
      const all = norm(texts.map(t => t.text).join("\n"));
      const score = nt.filter(t => all.includes(t)).length;
      // 一覧に見せる抜き出し：最初に言葉が見つかったフィールド
      let snip = null;
      for (const t of texts) {
        const n = norm(t.text), i = nt.map(w => n.indexOf(w)).filter(i => i >= 0).sort((x, y) => x - y)[0];
        if (i != null) { snip = { code: t.code, text: t.text, at: i }; break; }
      }
      return { id: rec.$id.value, title: m.title ? plain(rec[m.title]) : "", score, snip };
    }).sort((x, y) => y.score - x.score || Number(y.id) - Number(x.id));
    return { a, m, hits, total: Number(r.totalCount || 0), query: cond };
  }

  /* ---------- 画面（Shadow DOMでkintoneのCSSと混ざらないようにする） ---------- */
  const host = document.createElement("div");
  host.id = "kxs-host";
  const root = host.attachShadow({ mode: "open" });
  root.innerHTML = `<style>
    :host { all: initial; }
    * { box-sizing: border-box; font-family: "Hiragino Kaku Gothic ProN", "Yu Gothic UI", "Meiryo", sans-serif; }
    .fab { position: fixed; right: 18px; bottom: 18px; z-index: 2147483000; min-height: 40px; padding: 8px 16px; border-radius: 20px;
      border: 1.5px solid #1b1b1b; background: #D7F52A; color: #1b1b1b; font-size: 13px; font-weight: bold; cursor: pointer; box-shadow: 0 2px 8px rgba(0,0,0,.2); }
    .panel { position: fixed; top: 60px; right: 16px; width: min(440px, calc(100vw - 32px)); max-height: calc(100vh - 80px); z-index: 2147483001;
      background: #fff; color: #222; border: 1px solid #d0d0d0; border-radius: 10px; box-shadow: 0 10px 32px rgba(0,0,0,.25);
      display: flex; flex-direction: column; font-size: 13px; line-height: 1.6; }
    .panel[hidden] { display: none; }
    .top { display: flex; gap: 6px; padding: 10px; border-bottom: 1px solid #eee; align-items: center; }
    .q { flex: 1; min-width: 0; height: 34px; padding: 4px 10px; border: 1px solid #bbb; border-radius: 6px; font-size: 14px; }
    .go { height: 34px; padding: 0 14px; border: 0; border-radius: 6px; background: #1b1b1b; color: #fff; font-weight: bold; cursor: pointer; font-size: 13px; }
    .x { border: 0; background: none; font-size: 22px; line-height: 1; color: #777; cursor: pointer; padding: 2px 6px; }
    .hint { padding: 6px 12px 0; color: #888; font-size: 12px; }
    .body { overflow: auto; padding: 6px 12px 12px; }
    .msg { color: #666; padding: 16px 4px; }
    .err { color: #c0392b; }
    .app { margin-top: 10px; }
    .apphead { display: flex; align-items: baseline; gap: 8px; border-bottom: 1.5px solid #1b1b1b; padding-bottom: 2px; }
    .appname { font-weight: bold; font-size: 14px; flex: 1; min-width: 0; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
    .count { color: #666; font-size: 12px; white-space: nowrap; }
    .more { font-size: 12px; color: #1d4ea8; white-space: nowrap; }
    .hit { display: block; padding: 7px 4px; border-bottom: 1px solid #f0f0f0; text-decoration: none; color: inherit; }
    .hit:hover, .hit:focus { background: #f6f9e6; outline: none; }
    .ttl { font-weight: bold; color: #1d4ea8; }
    .num { color: #999; font-weight: normal; font-size: 11px; margin-left: 6px; }
    .snip { color: #555; font-size: 12px; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
    .lbl { color: #999; margin-right: 4px; }
    .badge { font-size: 11px; color: #3a5a00; background: #eef8c8; border-radius: 4px; padding: 0 5px; margin-left: 6px; font-weight: normal; }
    mark { background: #f2ff8a; color: inherit; padding: 0 1px; }
    .box { position: fixed; z-index: 2147483002; border: 2px solid #8fb300; background: rgba(215,245,42,.18); pointer-events: none; }
  </style>
  <button class="fab" type="button" hidden>横断検索</button>
  <div class="panel" role="dialog" aria-label="kintone横断検索" hidden>
    <form class="top"><input class="q" type="search" placeholder="名前・会社名・番号など" aria-label="検索する言葉"><button class="go" type="submit">検索</button><button class="x" type="button" aria-label="閉じる">×</button></form>
    <div class="hint"></div>
    <div class="body"></div>
  </div>`;
  const $ = s => root.querySelector(s);
  const panel = $(".panel"), input = $(".q"), body = $(".body"), hint = $(".hint"), fab = $(".fab");
  const mount = () => { if (!host.isConnected) (document.body || document.documentElement).appendChild(host); };
  if (document.body) mount(); else document.addEventListener("DOMContentLoaded", mount);
  if (CONFIG.button) fab.hidden = false;

  function el(tag, cls, text) { const n = document.createElement(tag); if (cls) n.className = cls; if (text != null) n.textContent = text; return n; }
  // 文字列の中の検索語に印を付ける（innerHTMLは使わない）
  function marked(text, terms) {
    const frag = document.createDocumentFragment(), n = norm(text);
    if (n.length !== text.length) { frag.appendChild(document.createTextNode(text)); return frag; }   // NFKCで長さが変わる文字があるときは印なし
    const ranges = [];
    for (const t of terms.map(norm)) for (let i = n.indexOf(t); i >= 0 && t; i = n.indexOf(t, i + t.length)) ranges.push([i, i + t.length]);
    ranges.sort((a, b) => a[0] - b[0]);
    let p = 0;
    for (const [s, e] of ranges) { if (s < p) continue; frag.appendChild(document.createTextNode(text.slice(p, s))); frag.appendChild(el("mark", null, text.slice(s, e))); p = e; }
    frag.appendChild(document.createTextNode(text.slice(p)));
    return frag;
  }

  let runId = 0;
  function open(text, fromRegion) {
    mount();
    panel.hidden = false;
    const terms = termsOf(text, fromRegion);
    input.value = terms.join(" ");
    if (terms.length) run(terms); else { body.textContent = ""; hint.textContent = ""; input.focus(); }
  }
  function close() { panel.hidden = true; runId++; }

  async function run(terms) {
    const my = ++runId;
    hint.textContent = "「" + terms.join("」「") + "」のどれかを含むレコードを、たくさん含む順に表示します。";
    body.textContent = "";
    if (!CONFIG.apps.length) { body.appendChild(el("p", "msg err", "検索するアプリが設定されていません。cross-search.js の CONFIG.apps にアプリのIDを書いてください。")); return; }
    body.appendChild(el("p", "msg", "検索中…"));
    const results = await Promise.all(CONFIG.apps.map(a => searchApp(a, terms).catch(e => ({ a, error: errorText(e) }))));
    if (my !== runId) return;
    body.textContent = "";
    let any = 0;
    for (const r of results) {
      const sec = el("section", "app"), head = el("div", "apphead");
      head.appendChild(el("span", "appname", r.m ? r.m.name : "アプリ " + r.a.id));
      sec.appendChild(head);
      if (r.error) { sec.appendChild(el("p", "msg err", r.error)); body.appendChild(sec); continue; }
      head.appendChild(el("span", "count", r.total ? r.total + " 件" + (r.total > FETCH ? "以上" : "") : "0 件"));
      if (r.total > CONFIG.perApp) {
        const more = el("a", "more", "一覧で見る"); more.href = listUrl(r.a, r.query); more.target = "_blank"; more.rel = "noopener";
        head.appendChild(more);
      }
      if (!r.hits.length) { sec.appendChild(el("p", "msg", "見つかりませんでした")); body.appendChild(sec); continue; }
      for (const h of r.hits.slice(0, CONFIG.perApp)) {
        any++;
        const a = el("a", "hit"); a.href = recordUrl(r.a, h.id); a.target = "_blank"; a.rel = "noopener";
        const t = el("div", "ttl"); t.appendChild(marked(h.title || "（タイトルなし）", terms));
        t.appendChild(el("span", "num", "#" + h.id));
        if (terms.length > 1) t.appendChild(el("span", "badge", h.score + "/" + terms.length + "語"));
        a.appendChild(t);
        if (h.snip && h.snip.code !== r.m.title) {
          const s = el("div", "snip"), from = Math.max(0, h.snip.at - 16);
          s.appendChild(el("span", "lbl", (r.m.props[h.snip.code] ? r.m.props[h.snip.code].label : h.snip.code) + "："));
          s.appendChild(marked((from ? "…" : "") + h.snip.text.slice(from, from + 80).replace(/\s+/g, " "), terms));
          a.appendChild(s);
        }
        sec.appendChild(a);
      }
      body.appendChild(sec);
    }
    if (!any && results.every(r => !r.error)) body.insertBefore(el("p", "msg", "どのアプリにも見つかりませんでした。言葉を減らすか、別の書き方で試してください。"), body.firstChild);
  }
  function errorText(e) {
    const code = e && e.code;
    if (code === "CB_NO02" || code === "GAIA_AP01" || code === "GAIA_NO01") return "このアプリを見る権限がないか、アプリが見つかりません。";
    if (code === "GAIA_IQ11" || code === "CB_VA01") return "検索の条件を作れませんでした（使えない記号が入っている可能性があります）。";
    return "検索できませんでした。" + (e && e.message ? "（" + e.message + "）" : "");
  }

  $(".top").addEventListener("submit", e => { e.preventDefault(); const t = termsOf(input.value, false); if (t.length) run(t); });
  $(".x").addEventListener("click", close);
  fab.addEventListener("click", () => { if (panel.hidden) open("", false); else close(); });

  /* ---------- Alt+ドラッグ（Seamless Region Search と同じ拾い方） ---------- */
  let drag = null, suppressClick = false;
  function regionText(x1, y1, x2, y2) {
    const l = Math.min(x1, x2), t = Math.min(y1, y2), r = Math.max(x1, x2), b = Math.max(y1, y2);
    const area = Math.max(1, (r - l) * (b - t)), seen = new Set(), texts = [];
    for (let i = 0; i <= 8; i++) for (let j = 0; j <= 6; j++) {
      const n = document.elementFromPoint(l + (r - l) * i / 8, t + (b - t) * j / 6);
      if (!n || n === host || seen.has(n)) continue;
      seen.add(n);
      const rc = n.getBoundingClientRect();
      if (rc.width * rc.height > area * 6) continue;   // 大枠の要素は文字を拾いすぎる
      const s = (n.innerText || n.textContent || "").trim();
      if (s && s.length <= 200) texts.push(s);
    }
    return Array.from(new Set(texts)).join(" ").replace(/\s+/g, " ").trim().slice(0, 200);
  }
  document.addEventListener("mousedown", e => {
    if (!e.altKey || e.button !== 0 || e.composedPath().includes(host)) return;
    const box = el("div", "box"); root.appendChild(box);
    drag = { x: e.clientX, y: e.clientY, box };
    document.documentElement.style.userSelect = "none";
    e.preventDefault();
  }, true);
  document.addEventListener("mousemove", e => {
    if (!drag) return;
    const s = drag.box.style;
    s.left = Math.min(drag.x, e.clientX) + "px"; s.top = Math.min(drag.y, e.clientY) + "px";
    s.width = Math.abs(e.clientX - drag.x) + "px"; s.height = Math.abs(e.clientY - drag.y) + "px";
  }, true);
  document.addEventListener("mouseup", e => {
    if (!drag) return;
    const d = drag; drag = null; d.box.remove(); document.documentElement.style.userSelect = "";
    if (Math.abs(e.clientX - d.x) < MIN_DRAG || Math.abs(e.clientY - d.y) < MIN_DRAG) return;
    open(regionText(d.x, d.y, e.clientX, e.clientY), true);
    suppressClick = true;   // ドラッグの直後に来るクリックで、リンクなどが反応しないように
  }, true);
  document.addEventListener("click", e => { if (suppressClick) { suppressClick = false; e.preventDefault(); e.stopPropagation(); } }, true);

  /* ---------- キーボード ---------- */
  document.addEventListener("keydown", e => {
    if (e.key === "Escape" && !panel.hidden) { close(); return; }
    if (CONFIG.shortcut && e.altKey && !e.ctrlKey && !e.metaKey && e.key.toLowerCase() === CONFIG.shortcut) {
      e.preventDefault();
      const sel = String(window.getSelection ? window.getSelection() : "").trim();
      open(sel, false);
    }
  }, true);
})();
```

:::

## まとめ

- 囲んだ範囲の文字は、**格子状に `elementFromPoint`** して拾い、大きすぎる要素と項目名は捨てる
- 余計な言葉が混ざる前提で、**ORで探してたくさん含む順に並べる**
- フォームの設定が読めなければ、**レコード1件の中身からフィールドの種類を知る**
- kintoneの画面には **Shadow DOM** で入り込み、結果は **innerHTMLなし** で組み立てる
- カスタマイズJSなら、**ログイン中のユーザーの権限**がそのまま効くので、権限の仕組みを作り直さなくていい
