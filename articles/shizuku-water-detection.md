---
title: "蛇口の水の音だけに反応するブラウザゲームを、Web Audio APIだけで作った"
emoji: "💧"
type: "tech"
topics: ["javascript", "webaudioapi", "canvas", "pwa", "個人開発"]
published: true
published_at: 2026-12-05 08:00
---

洗い物をしている間だけ進むブラウザゲーム「しずくのおうち時間」を作りました。

https://arimadevlab.github.io/shizuku-arai/

スマホをキッチンに置いて蛇口をひねると、マイクが水の音を聞き分けてゲームが勝手に始まります。水を止めると止まります。しずくというキャラクターが、くもった窓辺、しおれたハーブ、お庭の花だん、バラのアーチを少しずつきれいにしていきます。

この記事では、**機械学習モデルを使わず、Web Audio APIの `AnalyserNode` だけで「水の音」「人の声」「食器のカチャ音」を見分けている部分**を中心に書きます。ライブラリもビルドもなく、`index.html` 1枚（約400行）です。

https://github.com/ArimaDevLab/shizuku-arai

## 全体の構成

| ファイル | 役割 |
|---|---|
| `index.html` | ゲーム本体（Canvas描画・音の判定・保存） |
| `sw.js` | Service Worker（オフラインでも開けるように） |
| `manifest.webmanifest` | ホーム画面に追加するための設定 |

音は端末の中で周波数を見るだけで、録音も送信もしていません。サーバーもないので、GitHub Pagesに置くだけで動きます。

## マイクの準備：ブラウザの「おせっかい」を全部切る

```js
const stream = await navigator.mediaDevices.getUserMedia({
  audio: { echoCancellation: false, noiseSuppression: false, autoGainControl: false }
});
const ac = new (window.AudioContext || window.webkitAudioContext)();
await ac.resume();
an = ac.createAnalyser();
an.fftSize = 2048;
an.smoothingTimeConstant = .6;
ac.createMediaStreamSource(stream).connect(an);
```

ここが一番大事なポイントです。`getUserMedia` は、何も指定しないとエコーキャンセル・ノイズ抑制・自動ゲイン調整がオンになることが多いです。これらは通話のための機能なので、**「シャー」という定常的なノイズ＝水の音をまっさきに消しにきます**。自動ゲイン調整がかかると音量の基準も勝手に動いてしまいます。なので3つとも明示的に `false` にしています。

`fftSize = 2048` だと、1ビンあたりの幅はサンプリングレート÷2048です。48kHzなら約23Hz、44.1kHzなら約21.5Hzになります。端末によってサンプリングレートが違うので、周波数帯は毎回Hzからビン番号に計算し直しています。

```js
const hz = ac.sampleRate / an.fftSize;
bandLo = Math.round(3500 / hz);  bandHi = Math.min(an.frequencyBinCount, Math.round(11000 / hz)); // 水
midLo  = Math.round(250 / hz);   midHi  = Math.round(2000 / hz);                                   // 声
clLo   = Math.round(2000 / hz);  clHi   = Math.min(an.frequencyBinCount, Math.round(8000 / hz));  // 食器
```

## 水の音の特徴を4つの条件にする

蛇口の水の音と人の声は、だいたい次のように違います。

- **水の音**：高い音域まで「シャー」と平らに広がっていて、音量がほぼ一定
- **人の声**：低〜中音域が強く、音の高さ（倍音の山）があって、強弱が激しい

これをそのまま4つの条件にして、全部そろったときだけ「水の音」と判定しています。

```js
const loud    = over > thr;            // ① 静かなときより十分大きい
const steady  = sd < 4.5;              // ② 音量のゆれが小さい
const noisy   = flat > 0.25;           // ③ スペクトルが平ら（＝ノイズっぽい）
const notVoice = midOver - over < 8;   // ④ 声の音域だけが飛び抜けていない
const hit = loud && steady && noisy && notVoice;
```

### 帯域のパワーとスペクトル平坦度を一度に出す

`getFloatFrequencyData` はdB値で返ってくるので、いったんリニアのパワーに戻して平均します。同じループで幾何平均も出しておくと、**スペクトル平坦度（幾何平均 ÷ 算術平均）** がついでに求まります。

```js
function bandDb(lo, hi) {
  let sum = 0, lg = 0, n = 0;
  for (let i = lo; i < hi; i++) {
    const p = Math.pow(10, buf[i] / 10) + 1e-12;
    sum += p; lg += Math.log(p); n++;
  }
  return [10 * Math.log10(sum / n), Math.exp(lg / n) / (sum / n)];
}
```

平坦度は0〜1の値で、ホワイトノイズのように全部の周波数が同じくらいなら1に近づきます。声や楽器のように特定の周波数に山があると0に近づきます。水の音は「かなりノイズ寄り」なので、これが一番効く特徴でした。

### 基準は「最初の静かな1.5秒」の中央値

部屋の静かさは家ごとに全然違うので、絶対値のしきい値は使えません。マイクをオンにした直後の90フレーム（60fpsで約1.5秒）を「静かなときの音」として記録し、その**中央値**を基準にしています。

```js
if (base === null) {
  calib.push(db); calibM.push(mid);
  if (calib.length > 90) { base = med(calib); midBase = med(calibM); }
  return;
}
const over = db - base, midOver = mid - midBase;
```

平均ではなく中央値にしているのは、測っている最中に冷蔵庫が「ブーン」と鳴ったり、一瞬物音がしたりしても、基準が引っぱられないようにするためです。

感度スライダーは3〜20で、`thr = 23 - 感度` で「基準より何dB大きければ“大きい”とみなすか」に変換しています（初期値9なら14dB）。

### 「音量がほぼ一定」の判定

直近45フレーム（約0.75秒）の音量の標準偏差を見ています。

```js
hist.push(db); if (hist.length > 45) hist.shift();
const m  = hist.reduce((a, b) => a + b, 0) / hist.length;
const sd = Math.sqrt(hist.reduce((a, b) => a + (b - m) ** 2, 0) / hist.length);
```

しゃべり声は音節ごとに音量が上下するので、ここで大きく外れます。

### 声の音域だけが盛り上がっていないか

水の帯域（3.5〜11kHz）がどれだけ基準より大きくなったか（`over`）と、声の帯域（250Hz〜2kHz）がどれだけ大きくなったか（`midOver`）を比べます。声の帯域の増え方が水の帯域より8dB以上多ければ「たぶん人の声」として除外しています。

## 最初の版は、人の声で始まってしまった

実は最初の試作版は、こんなにシンプルでした。

```js
// 試作版
bandLo = Math.round(1500 / hz); bandHi = Math.round(8000 / hz);
const hit = over > thr && flat > 0.18;
if (!micState && onT > 0.6) micState = true;
```

これだと、**キッチンで話しているだけでゲームが始まってしまいました**。1.5kHzあたりは声の子音や倍音とかぶるので、声でも「大きくて、そこそこ平ら」になってしまいます。

改良版では次のように変えています。

| | 試作版 | 改良版 |
|---|---|---|
| 水の帯域 | 1.5〜8kHz | **3.5〜11kHz**（声の帯域から離す） |
| 平坦度のしきい値 | 0.18 | **0.25** |
| 音量の安定性 | 見ていない | **標準偏差 < 4.5dB** |
| 声の帯域との比較 | なし | **あり** |
| オンになるまで | 0.6秒 | **1.0秒** |

## オン・オフにはヒステリシスをつける

1フレームごとの判定はどうしてもチラつくので、状態の切り替えには時間差をつけています。

```js
if (hit) { onT += dt; offT = 0 }
else     { offT += dt; onT = Math.max(0, onT - dt * 1.5) }
if (!micState && onT > 1.0) micState = true;   // 1秒続いたら「水が出た」
if (micState && offT > 1.5) micState = false;  // 1.5秒途切れたら「水が止まった」
```

ポイントは、判定が外れたときに `onT` を0に戻すのではなく、**1.5倍速で減らしている**ところです。水の音は食器が当たったりして一瞬だけ条件を外れることがよくあります。そのたびに0に戻すと、なかなかオンになりません。逆に、声が一瞬だけ条件を満たしても、すぐ減っていくのでオンになりにくくなります。

## 食器の「カチャ」を数える

アップデートで、食器を洗う音があると速く進むようにしました。食器の音は水とは逆で、**2〜8kHzに一瞬だけ強く出る**音です。

```js
const [cdb] = bandDb(clLo, clHi);
const cmed = clHist.length ? med(clHist) : cdb;
clHist.push(cdb); if (clHist.length > 24) clHist.shift();
clinkT += dt; clinkGap += dt;
if (clHist.length > 12
    && cdb - cmed > thr + 2                  // 直前0.4秒の中央値より急に大きい
    && mid - midBase < cdb - cmed + 6        // 低い音（声）が主役ではない
    && clinkGap > .12) {                     // 連続で数えすぎない
  clinkT = 0; clinkGap = 0;
}
```

ここでも中央値が活躍しています。直前24フレームの中央値と比べるので、水がずっと流れていて全体の音量が上がっていても、そこから**飛び出した瞬間**だけを拾えます。

この「カチャ」を使って、ゲームの進み方を4段階に分けています。

```js
clinky = micOn && clinkT < 2.5;                     // 2.5秒以内にカチャがあった
saving = micOn && !micState && !manual && clinky;    // 水は止まってるのに、食器は洗っている
const mult = manual ? 1 : micState ? (clinky ? 1.25 : 0.45) : saving ? 0.9 : 0;
```

| 状態 | 進む速さ |
|---|---|
| 水を流して、食器も洗っている | 1.25倍 |
| 水を流しているだけ | 0.45倍 |
| 水を止めて、食器を洗っている（節水中） | 0.9倍 ＋「節水できた時間」がたまる |
| どちらもない | 止まる |

「水を出しっぱなしにするより、止めて洗ったほうが得」になるようにしています。水の音の判定と食器の音の判定を組み合わせるだけで、**節水できた時間**という、ちょっとうれしい数字が出せるのが気に入っています。

## キッチンで使うための小さな工夫

### 画面を消さない（Screen Wake Lock API）

洗い物中はスマホに触れないので、画面が消えるとマイクも止まってしまいます。

```js
async function keepAwake() {
  try {
    if ('wakeLock' in navigator && !lock && document.visibilityState === 'visible') {
      lock = await navigator.wakeLock.request('screen');
      lock.addEventListener('release', () => lock = null);
    }
  } catch (e) {}
}
document.addEventListener('visibilitychange', () => {
  if (document.visibilityState === 'visible' && (micOn || manual)) keepAwake();
});
```

Wake Lockはタブが裏に回ると自動で解除されるので、戻ってきたときに取り直しています。

### 濡れた手でも操作できるように

Canvas全体をタップすると手動でオン・オフできるようにしています。マイクが使えない環境でも遊べます。

### 「おつかれさま」カードを画像で共有

洗い物が8秒以上止まったら「おしまい」とみなして、ゲーム画面と今日の記録を1080×1350の画像にまとめます。ゲーム用のCanvasを `drawImage` で切り出して、別のCanvasに貼っています。下のメッセージ帯だけは消したいので、撮る瞬間だけフラグを立てて描き直しています。

```js
hideBar = true; render(); hideBar = false;
g.drawImage(cv, sx, sy, W * s, H * s, 60, 226, 960, 720);
```

共有はWeb Share APIで、ファイル共有ができないブラウザではダウンロードにフォールバックしています。

```js
if (navigator.canShare && navigator.canShare({ files: [file] })) {
  await navigator.share({ files: [file], text });
  return;
}
// 使えなければ <a download> で保存
```

`document.fonts.ready` を待ってから描かないと、Webフォント（Zen Maru Gothic）が読み込まれる前にカードが描かれて、文字がフォールバックフォントになってしまうので注意です。

### PWA：本体はネット優先、アイコンとフォントはキャッシュ優先

```js
if (req.mode === 'navigate') {
  // ページ本体はネット優先（更新をすぐ反映）、つながらなければキャッシュ
  e.respondWith(fetch(req).then(...).catch(() => caches.match('./index.html')));
  return;
}
// それ以外（アイコン・フォント）はキャッシュ優先
```

1ファイル構成でよく更新するので、HTMLはネットワーク優先にしています。キャッシュ優先にすると、更新してもしばらく古い版が表示されてしまうためです。

## 気づいている課題

- **判定がフレーム単位**：キャリブレーション（90フレーム）や音量のゆれ（45フレーム）を `requestAnimationFrame` の回数で数えているので、120Hzの端末では時間が半分になります。経過時間ベースにするのが正解です。
- **シャワーや換気扇**：「平らで一定の音」なので、水の音と区別できません。キッチン専用と割り切っています。
- **食洗機の音**：試していません。

## まとめ

- `getUserMedia` のエコーキャンセル・ノイズ抑制・自動ゲイン調整は切る
- 「水の音」は **帯域の音量・スペクトル平坦度・音量の安定性・声の帯域との比較** の4条件でかなり見分けられる
- 基準やしきい値は**中央値**で取ると、突発音に強くなる
- オン・オフは**ヒステリシス**をつけてチラつきを抑える
- 突発的な音（食器）は「直前の中央値からの飛び出し」で拾える

機械学習を使わなくても、音の性質を言葉にして条件に落とすだけで、意外と実用的なところまで行けました。洗い物のおともにどうぞ。

https://arimadevlab.github.io/shizuku-arai/
