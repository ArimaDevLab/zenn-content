---
title: "kintoneの一覧を条件で色付けする：DOMを触らず、公式のスタイルAPIでPCとスマホに対応"
emoji: "🎨"
type: "tech"
topics: ["kintone", "javascript", "typescript", "プラグイン"]
published: false
---

「点検日が過ぎた行を赤くしたい」「金額が大きいセルを目立たせたい」。kintone の一覧でよくある要望です。

一覧のセルの要素を取ってきて `style.backgroundColor` を書き換える方法もありますが、いまは、一覧の色や太字を変える公式の API があります。

この API を使って、条件を選ぶだけで色が付くプラグインを作りました。この記事では、使い方と、ドキュメントだけでは分からず動かして確かめたことを書きます。

- `setRecordListStyle` で行とセルに色を付ける
- 一覧に表示していないフィールドも、REST API なしで条件に使える
- 色は「置き換え」ではなく「上書き」。前の太字が残る
- 「今日」をどのタイムゾーンで決めるか
- 日付の判定が遅かった原因

## 作ったもの

![点検日が過ぎた行が赤、3日以内の行が黄、50万円以上の金額のセルが青になった一覧](/images/kintone-list-highlight/list.png)

この画面のルールは3つです。点検日が過ぎた行を赤、今日から3日以内の行を黄、50万円以上の金額のセルを青にしています。

同じ設定で、スマホの一覧にも色が付きます。

![モバイルの一覧にも同じ色が付いている](/images/kintone-list-highlight/mobile.png)

条件と色は設定画面で選びます。

![条件、色を付ける場所、色を選ぶ設定画面](/images/kintone-list-highlight/config.png)

## 公式の API で色を付ける

使うのは [`kintone.app.setRecordListStyle`](https://cybozu.dev/ja/kintone/docs/js-api/app/set-record-list-style/) です。モバイルには `kintone.mobile.app.setRecordListStyle` があり、渡すものはほとんど同じです。

レコード ID と列を指定して、文字色・太字・背景色などを渡します。点検日が過ぎた行を赤くする例です。

```js
(() => {
  'use strict';

  const DATE_FIELD = 'check_date'; // 日付フィールドのフィールドコード

  kintone.events.on('app.record.index.show', async (event) => {
    if (event.viewType !== 'list' || event.records.length === 0) return event;

    // 基準にするタイムゾーンでの今日（YYYY-MM-DD）
    const today = new Intl.DateTimeFormat('en-CA', {
      timeZone: 'Asia/Tokyo',
      year: 'numeric',
      month: '2-digit',
      day: '2-digit',
    }).format(new Date());

    // 一覧に表示している列のうち、色を付けられるもの
    const view = await kintone.app.getView();
    const columns = view.fields.filter((code) => {
      const field = event.records[0][code];
      return field && field.type !== 'SUBTABLE' && field.type !== 'RICH_TEXT';
    });

    const body = event.records
      .filter((record) => {
        const date = record[DATE_FIELD].value;
        return date && date < today;
      })
      .map((record) => ({
        recordId: record.$id.value,
        style: columns.map((column) => ({
          column,
          content: { color: '#b71c1c' },
          background: { backgroundColor: '#fde8e8' },
        })),
      }));

    if (body.length > 0) await kintone.app.setRecordListStyle({ body });
    return event;
  });
})();
```

「行全体」をまとめて指定する書き方は無いので、表示している列を1つずつ並べます。列の一覧は [`kintone.app.getView`](https://cybozu.dev/ja/kintone/docs/js-api/app/get-record-list-view/) で取れます。この API は Promise を返し、PC でもモバイルでも `kintone.app.getView()` です。

公式ドキュメントには、次のような制限も書かれています。

- 色は `#ffffff` のような6桁のカラーコードで指定する
- `content.backgroundColor` は**インライン編集中だけ**効く。ふだんの背景色は `background.backgroundColor` に書く
- リッチエディターは `content`（文字色や太字）が対象外。上の例では簡単にするため列ごと外しましたが、背景色だけなら付けられます
- テーブル内のフィールドは対象外
- モバイルでは、編集・削除ボタンの列に付けられない

### DOM を触らない理由

一覧の要素を直接書き換える方法は、kintone の画面の内部の作りに頼ります。class 名や構造は予告なく変わることがあり、変わると色が付かなくなります。

公式の API なら、その心配が減ります。ただし、ドキュメントには「細かな装飾範囲などは変更される場合があります」とあるので、見え方がずっと同じとは限りません。

## 動かして確かめたこと

ここからは、ドキュメントに書かれていなかったので、テスト環境で確かめた動きです（2026年12月）。仕様として約束されたものではありません。

### 一覧に出していないフィールドも、条件に使える

「件名と点検日だけ」の一覧を開いても、`event.records` には、表示していない金額やステータスなどの値も入っていました。`$id` と `$revision` も入っています。

そのため、表示していないフィールドを条件にしても、REST API で取り直す必要がありません。このプラグインは、一覧を開いても **API のリクエスト数が増えません**。

### 2回目の呼び出しは「上書き」になる

`setRecordListStyle` を2回呼んでも、前のスタイルは消えません。同じセルに背景色だけを指定すると、前に付けた文字色と太字は残ります。

困るのは、インライン編集のあとです。「青・太字」のセルが別のルールに変わって「黄」になったとき、背景色だけを渡すと太字が残ります。

そこで、色を付けるレコードでは、**使わない項目にも `'DEFAULT'` を入れて、毎回すべての項目を渡す**ようにしました。

```js
const toColumnStyle = (column, style) => ({
  column,
  content: {
    color: style?.color ?? 'DEFAULT',
    fontWeight: style?.bold ? 'bold' : 'DEFAULT',
  },
  background: { backgroundColor: style?.backgroundColor ?? 'DEFAULT' },
});
```

どのルールにも合わなくなったレコードは、`style: 'DEFAULT'` で行ごと元に戻せます。

### 付け直すタイミングは2つ

| 操作 | 付けた色 | 発生するイベント |
|---|---|---|
| ページ送り | 消える | `app.record.index.show` |
| インライン編集の保存 | 残る | `app.record.index.edit.submit.success` だけ |

インライン編集では `index.show` が発生しないので、`index.show` だけに処理を書くと、値を直しても色が古いままになります。
保存後のイベントの `event.record` にも全フィールドが入っていたので、その1件だけを判定し直して付け直しています。モバイルにはこのイベントがありません。

### モバイルの「詳細を開く」列は白いまま

公式ドキュメントでは、モバイルでも詳細を開くボタンの列（`OPEN_DETAIL`）に指定できるように読めます。ところが、指定してもエラーにはならず、色も付きませんでした。上のスマホの画像でも、左端のアイコンの列だけ白いままです。

原因は分かっていません。行を見分けるには困らないので、そのままにしています。

## 「今日」はどこの今日か

「過ぎた」「3日以内」を判定するには、今日の日付が要ります。`new Date()` から `getDate()` で日付を作ると、**見る人の端末のタイムゾーン**での今日になります。海外にいる人が開くと、同じレコードでも色が変わってしまいます。

このプラグインでは、基準のタイムゾーンを設定に持ち（初期値は `Asia/Tokyo`）、`Intl.DateTimeFormat` でその日付を出しています。ロケールを `en-CA` にすると `2026-12-19` の形になります。この形なら、文字列のまま大小を比べられます。

日時フィールドも、同じタイムゾーンの日付に直してから比べ、時刻は見ません。期限が今日の9:00なら、15:00に見ても「過ぎた」ではなく「今日」です。

## 判定が遅かった原因

500件のレコードと7つのルールで測ると、最初は判定だけで約72ミリ秒かかりました。

原因は、日時を日付に直すたびに `Intl.DateTimeFormat` を作っていたことです。作る処理が重いので、タイムゾーンごとに1つ作って使い回すようにしました。

```js
const formatters = new Map();

const dateIn = (instant, timeZone) => {
  let formatter = formatters.get(timeZone);
  if (!formatter) {
    formatter = new Intl.DateTimeFormat('en-CA', {
      timeZone,
      year: 'numeric',
      month: '2-digit',
      day: '2-digit',
    });
    formatters.set(timeZone, formatter);
  }
  return formatter.format(instant);
};
```

これで約20ミリ秒になりました。直したあとの、色を付けるところまで含めた時間です（PC、9回の中央値）。

| 1回に色を付けるレコード | 判定だけ | 判定 + `setRecordListStyle` |
|---|---|---|
| 20件 | 1.1ms | 9.6ms |
| 100件 | 2.2ms | 19.4ms |
| 500件 | 20.3ms | 38.3ms |

判定するのは表示しているページのレコードだけなので、アプリのレコード数が増えても、1ページ分の時間は変わりません。

## 迷ったら色を付けない

色は、付いていないことより、間違って付いていることの方が困ります。次のように決めました。

- 値が空なら「空」の条件にだけ当たる。空の金額は「10万円以下」に当たらず、空の日付は「過ぎた」に当たらない
- 条件のフィールドがアプリから消えていたら、その条件は「空」も含めて当たらない
- 複数のルールに当たったら、**上のルールの色だけ**を使う。色は混ぜない

色の見本は、明るい背景に濃い文字の組み合わせにして、どれもコントラスト比 4.5 以上にしてあります。

## まとめ

- 一覧の色付けは、DOM を触らなくても **`setRecordListStyle`** でできる
- 一覧に出していないフィールドの値も `event.records` に入っていたので、REST API は使わずに済んだ
- スタイルは上書きされるので、**使わない項目にも `'DEFAULT'` を渡す**
- **インライン編集の保存後**にも付け直す
- 「今日」は、端末ではなく**基準のタイムゾーン**で決める

## 配布

無料版は、個人でも会社でも使えます（再配布と転売は不可）。PC とモバイルの一覧に、ルール3つまで（1つのルールに条件1つ）で色を付けられます。
有料版（9,800円・税込、買い切り）では、ルールの数が無制限になり、1つのルールに複数の条件を付けられます。レコードの詳細画面にも色が付きます。

カレンダー形式とカスタマイズの一覧、追加・編集画面、印刷画面には色が付きません。

ダウンロードと導入手順はこちらです。

https://arima-dev-lab.vercel.app/works/kintone-list-highlight
