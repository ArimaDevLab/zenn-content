---
title: "kintoneで「N営業日後」を自動入力するJS（祝日データ切れで黙って間違えない作り）"
emoji: "📅"
type: "tech"
topics: ["kintone", "javascript", "祝日", "営業日"]
published: true
published_at: 2026-12-07 08:00
---

kintoneで「受注日から3営業日後を納期に入れたい」「申請日の5営業日前を締切にしたい」という場面はよくあります。土日だけなら簡単ですが、**祝日・振替休日・年末年始**が入ってくると、とたんに面倒になります。

そこで、日付フィールドを変えると、**土日祝を飛ばしたN営業日後（前）の日付**を別のフィールドに自動で入れるカスタマイズJSを書きました。無料で、ファイル1つ（約240行）です。外部への通信もありません。

コード全体は記事の最後に載せています。この記事では、**営業日計算でハマりやすいところをどう避けたか**を説明します。

## 使い方

ファイル冒頭の `RULES` を、自分のアプリのフィールドコードに書き換えるだけです。

```js
var RULES = [
  {
    baseField: '受注日',      // 起点の日付フィールドのコード
    targetField: '納期',      // 結果を入れる日付フィールドのコード
    days: 3,                  // N営業日（0以上の整数）
    direction: 'after',       // 'after'＝N営業日後 / 'before'＝N営業日前
    calendar: 'standard',     // 'standard'＝土日祝のみ / 'bank'＝土日祝＋12/31〜1/3
    overwrite: 'whenEmpty',   // 'always'＝起点が変わるたび上書き / 'whenEmpty'＝結果が空のときだけ
    blockSaveOnWarning: true  // true＝祝日データ範囲外のとき保存を止める
  }
];

// 自社の休業日（夏季休暇など）
var EXTRA_HOLIDAYS = [
  // '2026-08-13', '2026-08-14'
];
```

あとは「アプリの設定 → JavaScript / CSSでカスタマイズ」にアップロードすれば動きます。`RULES` に複数書けば、「受注日→納期」「納期→請求日」のように何組でも設定できます。

:::message alert
`baseField` / `targetField` には、フィールド名ではなく**フィールドコード**を書いてください。いちばん多いつまずきです。
:::

## 実際の計算結果

Node.jsで実際に動かした結果です。

| 起点 | 計算 | 結果 | ポイント |
|---|---|---|---|
| 2026-04-30（木） | 3営業日後 | 2026-05-08（金） | GW（5/3〜5/6）を飛ばす |
| 2026-05-02（土） | 1営業日後 | 2026-05-07（木） | 憲法記念日が日曜なので5/6が振替休日 |
| 2026-09-18（金） | 1営業日後 | 2026-09-24（木） | 敬老の日・国民の休日・秋分の日の連休 |
| 2026-12-28（月） | 3営業日後（standard） | 2026-12-31（木） | 大みそかは祝日ではない |
| 2026-12-28（月） | 3営業日後（bank） | 2027-01-04（月） | 銀行休業日（12/31〜1/3）も飛ばす |
| 2026-05-07（木） | 3営業日**前** | 2026-04-28（火） | 前にもさかのぼれる |

2026年9月は、敬老の日（21日）と秋分の日（23日）にはさまれた22日が「国民の休日」になる、数年に一度の並びです。こういうところで自前の計算は間違えやすいので、祝日は計算で出さずに**一覧で持つ**ことにしました。

## ハマりどころ1：祝日データが切れても、黙って間違えない

営業日計算でいちばん怖いのは、**祝日データの更新を忘れて、来年の日付を黙って間違えること**です。

春分の日と秋分の日は法律に具体的な日付がなく、前年2月の官報で発表されます。なので祝日データは毎年足す必要があります。このJSは2026〜2027年分だけを持っています。

そこで、計算の途中で**通った日付が1日でも祝日データの範囲外にかかったら**、結果フィールドにエラーを表示するようにしました。

```js
function checkRange(d) {
  if (!rangeWarned && outOfDataRange(d)) {
    rangeWarned = true;
    result.warnings.push('祝日データの範囲（' + DATA_FIRST_YEAR + '〜' + DATA_LAST_YEAR + '年）の外にかかるため、結果が正しくない可能性があります');
  }
}

checkRange(cur);                 // 起点
while (remaining > 0) {
  cur = new Date(cur.getTime() + step * DAY_MS);
  checkRange(cur);               // 飛ばした休みの日も含めて、通った日を全部確かめる
  if (holidayReason(cur, calendar) === null) remaining--;
}
```

ポイントは「結果の日付」だけでなく、**途中で通った日も全部**確かめていることです。例えば2027-12-28から4営業日後は2028-01-03になります。結果の日付だけ見ると問題なさそうですが、途中で2028年に入っているので、ちゃんと警告が出ます。

```
2027-12-28 から4営業日後 → 2028-01-03
警告：祝日データの範囲（2026〜2027年）の外にかかるため、結果が正しくない可能性があります
```

さらに `blockSaveOnWarning: true` なら、**保存そのものを止めます**。

```js
kintone.events.on(['app.record.create.submit', 'app.record.edit.submit'], function (event) {
  // ...
  if (res.warnings.length) {
    f.target.error = '[営業日計算] ' + res.warnings.join(' / ');
    event.error = '営業日計算の祝日データが範囲外です。サンプルJSの祝日データを更新してください。';
  }
  return event;
});
```

「間違った日付が静かに入っている」より、「保存できなくて誰かが気づく」ほうがずっとましだからです。

## ハマりどころ2：タイムゾーンで日付がずれる

JavaScriptの `Date` は、何も考えずに使うと端末のタイムゾーンの影響を受けます。`new Date(2026, 4, 1)` のようにローカル時刻で作って、86400000ミリ秒ずつ足していくと、サマータイムのある地域では1日が23時間や25時間になり、日付がずれることがあります。

日本にサマータイムはありませんが、海外拠点の人が同じアプリを使うこともあります。そこで、**作るときも、読むときも、足すときも、全部UTCで**扱っています。

```js
function parseDate(s) {
  var m = /^(\d{4})-(\d{2})-(\d{2})$/.exec(String(s || ''));
  if (!m) return null;
  var d = new Date(Date.UTC(+m[1], +m[2] - 1, +m[3]));
  // 2月30日のような存在しない日付を弾く
  if (d.getUTCFullYear() !== +m[1] || d.getUTCMonth() !== +m[2] - 1 || d.getUTCDate() !== +m[3]) return null;
  return d;
}

function formatDate(d) {
  return d.getUTCFullYear() + '-' + pad(d.getUTCMonth() + 1) + '-' + pad(d.getUTCDate());
}
```

曜日も `getUTCDay()` で見ています。kintoneの日付フィールドの値は `YYYY-MM-DD` の文字列なので、UTCの0時として扱えば、どこの国の端末でも同じ結果になります。

ついでに、`Date.UTC(2026, 1, 30)` は勝手に3月2日に繰り上がってしまうので、作った後に年月日を読み直して、**存在しない日付を弾いて**います。

## ハマりどころ3：手で直した日付を上書きしない

「基本は3営業日後だけど、この案件だけは納期を延ばしたい」ということはよくあります。手で直した納期が、受注日を少し直しただけで上書きされると困ります。

そこで `overwrite: 'whenEmpty'` にすると、**結果フィールドが空のときだけ**計算します。

```js
if (rule.overwrite === 'whenEmpty' && f.target.value) return event; // 手入力を尊重
```

ただしこれだけだと、「やっぱり計算し直してほしい」ときに困ります。なので、**結果フィールドを空にしたら、その場で計算し直す**ようにしています。

```js
if (rule.overwrite === 'whenEmpty') {
  kintone.events.on([
    'app.record.create.change.' + rule.targetField,
    'app.record.edit.change.' + rule.targetField
  ], function (event) {
    var f = pick(event.record);
    if (f && !f.target.value) return calc(event);
    return event;
  });
}
```

「空にすれば計算し直す」は、説明しなくても使う人が自然にやる操作なので、ボタンを増やすより分かりやすいと考えました。

## その他の小さな工夫

- **休みの理由を返す**：`holidayReason()` は、営業日なら `null`、休みなら「土日」「祝日（秋分の日）」「銀行休業日」のような理由を返します。今は判定にしか使っていませんが、デバッグのときに「なぜこの日が飛ばされたのか」がすぐ分かります。
- **無限ループ防止**：設定ミスなどで計算が終わらなくならないよう、3,700日（約10年）で打ち切っています。
- **フィールドコードの間違いを知らせる**：見つからないときは、黙って何もしないのではなく `console.warn` を出します。
- **Node.jsでテストできる**：kintoneの外で読み込んだときだけ `module.exports` で関数を公開しています。この記事の計算結果の表も、これで出しました。

```js
if (typeof module !== 'undefined' && module.exports) {
  module.exports = { addBusinessDays: addBusinessDays, holidayReason: holidayReason, /* ... */ };
}
```

## 制限

- 日付フィールドのみ対応です（日時フィールドは未対応）。
- テーブルの中のフィールドには未対応です。
- 0営業日後は、起点の日付をそのまま返します（起点が休みの日でも、次の営業日には動かしません）。
- 祝日データは2026〜2027年分です。**毎年2月ごろに翌年分が発表されるので、そのときに足してください。**

## コード全体

:::details business-days-sample.js（クリックで開く）

```js
/*
 * kintone 営業日計算 サンプルJS（段階0・無料配布用）
 *
 * 日付フィールドの値が変わったら、N営業日後（前）の日付を別のフィールドに自動入力します。
 * 計算はすべてkintone上で行い、外部への通信はありません。
 *
 * 使い方
 *   1. 下の RULES を、自分のアプリのフィールドコードに合わせて書き換える
 *   2. アプリの設定 > JavaScript / CSSでカスタマイズ に、このファイルをアップロード（PC用）
 *   3. 起点フィールドの日付を変えると、結果フィールドが自動で埋まる
 *
 * 注意
 *   - baseField / targetField には「フィールド名」ではなく「フィールドコード」を書く
 *   - 対応するフィールドは「日付」型のみ（日時型は未対応）
 *   - 同梱の祝日データは 2026〜2027年 のみ。範囲外の日付にかかる計算は、
 *     結果フィールドに警告を出す（誤った日付を黙って入れない）
 *   - 祝日は毎年2月ごろに翌年分が公表される。更新を忘れると上記の警告が出る
 */
(function (root) {
  'use strict';

  // ============================================================
  // 設定（ここだけ書き換えれば動きます）
  // ============================================================
  var RULES = [
    {
      baseField: '受注日',      // 起点の日付フィールドのコード
      targetField: '納期',      // 結果を入れる日付フィールドのコード
      days: 3,                  // N営業日（0以上の整数）
      direction: 'after',       // 'after'＝N営業日後 / 'before'＝N営業日前
      calendar: 'standard',     // 'standard'＝土日祝のみ / 'bank'＝土日祝＋12/31〜1/3
      overwrite: 'whenEmpty',      // 'always'＝起点が変わるたび上書き / 'whenEmpty'＝結果が空のときだけ（結果を空にしたときも再計算）
      blockSaveOnWarning: true // true＝祝日データ範囲外のとき保存を止める / false＝警告表示のみで保存できる
    }
  ];

  // 自社の休業日（夏季休暇など）。'YYYY-MM-DD' で書く
  var EXTRA_HOLIDAYS = [
    // '2026-08-13', '2026-08-14'
  ];

  // ============================================================
  // 祝日データ（内閣府「国民の祝日」に基づく。2026〜2027年）
  // ============================================================
  var HOLIDAYS = {
    '2026-01-01': '元日',
    '2026-01-12': '成人の日',
    '2026-02-11': '建国記念の日',
    '2026-02-23': '天皇誕生日',
    '2026-03-20': '春分の日',
    '2026-04-29': '昭和の日',
    '2026-05-03': '憲法記念日',
    '2026-05-04': 'みどりの日',
    '2026-05-05': 'こどもの日',
    '2026-05-06': '休日（憲法記念日の振替休日）',
    '2026-07-20': '海の日',
    '2026-08-11': '山の日',
    '2026-09-21': '敬老の日',
    '2026-09-22': '国民の休日',
    '2026-09-23': '秋分の日',
    '2026-10-12': 'スポーツの日',
    '2026-11-03': '文化の日',
    '2026-11-23': '勤労感謝の日',

    '2027-01-01': '元日',
    '2027-01-11': '成人の日',
    '2027-02-11': '建国記念の日',
    '2027-02-23': '天皇誕生日',
    '2027-03-21': '春分の日',
    '2027-03-22': '休日（春分の日の振替休日）',
    '2027-04-29': '昭和の日',
    '2027-05-03': '憲法記念日',
    '2027-05-04': 'みどりの日',
    '2027-05-05': 'こどもの日',
    '2027-07-19': '海の日',
    '2027-08-11': '山の日',
    '2027-09-20': '敬老の日',
    '2027-09-23': '秋分の日',
    '2027-10-11': 'スポーツの日',
    '2027-11-03': '文化の日',
    '2027-11-23': '勤労感謝の日'
  };
  var DATA_FIRST_YEAR = 2026;
  var DATA_LAST_YEAR = 2027;

  // ============================================================
  // 計算部分（ここから下は通常、触らなくてよい）
  // 日付はすべてUTCで扱い、端末のタイムゾーンの影響を受けないようにする
  // ============================================================
  var DAY_MS = 86400000;
  var MAX_STEPS = 3700; // 無限ループ防止（約10年分）

  function pad(n) { return (n < 10 ? '0' : '') + n; }

  function parseDate(s) {
    var m = /^(\d{4})-(\d{2})-(\d{2})$/.exec(String(s || ''));
    if (!m) return null;
    var d = new Date(Date.UTC(+m[1], +m[2] - 1, +m[3]));
    // 2月30日のような存在しない日付を弾く
    if (d.getUTCFullYear() !== +m[1] || d.getUTCMonth() !== +m[2] - 1 || d.getUTCDate() !== +m[3]) return null;
    return d;
  }

  function formatDate(d) {
    return d.getUTCFullYear() + '-' + pad(d.getUTCMonth() + 1) + '-' + pad(d.getUTCDate());
  }

  // 営業日ならnull、休みなら理由の文字列を返す
  function holidayReason(d, calendar) {
    var dow = d.getUTCDay();
    if (dow === 0 || dow === 6) return '土日';
    var key = formatDate(d);
    if (HOLIDAYS[key]) return '祝日（' + HOLIDAYS[key] + '）';
    if (calendar === 'bank') {
      var m = d.getUTCMonth() + 1;
      var day = d.getUTCDate();
      if ((m === 12 && day === 31) || (m === 1 && day <= 3)) return '銀行休業日';
    }
    if (EXTRA_HOLIDAYS.indexOf(key) >= 0) return '独自休業日';
    return null;
  }

  function outOfDataRange(d) {
    var y = d.getUTCFullYear();
    return y < DATA_FIRST_YEAR || y > DATA_LAST_YEAR;
  }

  // dateStr（YYYY-MM-DD）から n 営業日後（nが負なら前）の日付を返す
  // 戻り値: { date: 'YYYY-MM-DD' | null, warnings: [文字列...] }
  function addBusinessDays(dateStr, n, calendar) {
    var result = { date: null, warnings: [] };
    var cur = parseDate(dateStr);
    if (!cur) { result.warnings.push('起点の日付を読み取れません: ' + dateStr); return result; }
    if (typeof n !== 'number' || n !== Math.floor(n)) { result.warnings.push('営業日数は整数で指定してください'); return result; }
    if (calendar !== 'standard' && calendar !== 'bank') { result.warnings.push('calendar は standard か bank を指定してください'); return result; }

    var rangeWarned = false;
    function checkRange(d) {
      if (!rangeWarned && outOfDataRange(d)) {
        rangeWarned = true;
        result.warnings.push('祝日データの範囲（' + DATA_FIRST_YEAR + '〜' + DATA_LAST_YEAR + '年）の外にかかるため、結果が正しくない可能性があります');
      }
    }

    checkRange(cur);
    var step = n >= 0 ? 1 : -1;
    var remaining = Math.abs(n);
    var guard = 0;
    while (remaining > 0) {
      if (++guard > MAX_STEPS) { result.warnings.push('計算が終わりませんでした'); return result; }
      cur = new Date(cur.getTime() + step * DAY_MS);
      checkRange(cur);
      if (holidayReason(cur, calendar) === null) remaining--;
    }
    result.date = formatDate(cur);
    return result;
  }

  // ============================================================
  // kintoneイベントへの登録
  // ============================================================
  function register(kintoneObj) {
    RULES.forEach(function (rule) {
      var n = rule.direction === 'before' ? -rule.days : rule.days;

      // 起点・結果フィールドを取り出す。見つからなければ null
      function pick(rec) {
        var base = rec[rule.baseField];
        var target = rec[rule.targetField];
        if (!base || !target) {
          console.warn('[営業日計算] フィールドコードが見つかりません:', rule.baseField, rule.targetField);
          return null;
        }
        return { base: base, target: target };
      }

      function calc(event) {
        var f = pick(event.record);
        if (!f) return event;
        f.target.error = null;
        if (!f.base.value) return event;                                    // 起点が空なら何もしない
        if (rule.overwrite === 'whenEmpty' && f.target.value) return event; // 手入力を尊重
        var res = addBusinessDays(f.base.value, n, rule.calendar);
        if (res.date) f.target.value = res.date;
        if (res.warnings.length) f.target.error = '[営業日計算] ' + res.warnings.join(' / ');
        return event;
      }

      // 起点フィールドが変わったとき
      kintoneObj.events.on([
        'app.record.create.change.' + rule.baseField,
        'app.record.edit.change.' + rule.baseField
      ], calc);

      // 'whenEmpty' のときは、結果フィールドを空にした場合も再計算する
      if (rule.overwrite === 'whenEmpty') {
        kintoneObj.events.on([
          'app.record.create.change.' + rule.targetField,
          'app.record.edit.change.' + rule.targetField
        ], function (event) {
          var f = pick(event.record);
          if (f && !f.target.value) return calc(event);
          return event;
        });
      }

      // 警告があるとき保存を止める（blockSaveOnWarning: true のときだけ）
      if (rule.blockSaveOnWarning) {
        kintoneObj.events.on([
          'app.record.create.submit',
          'app.record.edit.submit'
        ], function (event) {
          var f = pick(event.record);
          if (!f || !f.base.value) return event;
          var res = addBusinessDays(f.base.value, n, rule.calendar);
          if (res.warnings.length) {
            f.target.error = '[営業日計算] ' + res.warnings.join(' / ');
            event.error = '営業日計算の祝日データが範囲外です。サンプルJSの祝日データを更新してください。';
          }
          return event;
        });
      }
    });
  }

  if (typeof kintone !== 'undefined' && kintone.events) {
    register(kintone);
  }

  // テスト用（Nodeから読み込んだときだけ公開される。kintone上では何も起きない）
  if (typeof module !== 'undefined' && module.exports) {
    module.exports = {
      addBusinessDays: addBusinessDays,
      holidayReason: holidayReason,
      parseDate: parseDate,
      formatDate: formatDate,
      HOLIDAYS: HOLIDAYS
    };
  }
})(typeof window !== 'undefined' ? window : this);
```

:::

## まとめ

- 祝日は計算で出さずに**一覧で持つ**。そのかわり、**データ切れは必ず警告し、保存も止められる**ようにする
- 範囲のチェックは結果の日付だけでなく、**途中で通った日すべて**で行う
- 日付は**全部UTC**で扱い、存在しない日付は弾く
- 手入力は尊重し、**空にしたら計算し直す**

営業日計算は「だいたい合っている」が一番危ないので、間違えそうなときはちゃんと止まる作りにしました。
