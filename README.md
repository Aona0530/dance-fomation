# Formation

Plan dance formations, line them up against a video on a timeline, and export the result.

日本語の説明は[仕様](#仕様)へ。

- Drag dancers on the stage, add formations, set how long each one lasts on the timeline.
- Upload a video (it never leaves your device) and match the formations to it.
- Export a single video (your video on top, the formations below), PNG diagrams, or the project as JSON.

The interface is available in English and Japanese (日本語). It follows the browser's language at first; use the button next to the logo to switch.

Everything runs in the browser. Projects are saved in this browser (localStorage); use **Export JSON** to back them up or move them to another device. Videos are not stored, so re-attach the video when you reopen a project.

## 仕様

公開ページ: https://aona0530.github.io/dance-fomation/

ダンスのフォーメーションを作り、動画に合わせて並べ、動画や画像で書き出すアプリ。`index.html` 1ファイルで動き、サーバーは使わない。

### 舞台とダンサー
- 舞台は横10マス × 縦6マス。画面の上が客席側、下が舞台奥。画面の左が上手、右が下手。
- 客席側の中央にヘソ（▼）を表示する。
- 丸をドラッグして立ち位置を決める。位置は1/4マス刻みで揃う。
- ダンサーは24人まで追加できる。名前は18文字まで、色は自由に変えられる。
- 追加したダンサーは、すべてのフォーメーションの中央付近に入る。
- グリッド、名前、参考写真は表示 / 非表示を切り替えられる。

### フォーメーション
- 「新しいフォーメーション」は編集中のものをコピーしてすぐ後ろに、タイムラインの「+ フォーメーションを追加」は最後のものをコピーして末尾に入れる。どちらも長さは3秒。
- 名前の変更（24文字まで）、並べ替え、複製、削除ができる。最後の1つは削除できない。
- フォーメーションごとに参考写真（PNG）を1枚付けられる。長辺1200pxに縮めて保存し、再生中は表示しない。

### タイムライン
- 長さは、右端のドラッグか一覧の「長さ」で変える（0.05秒から）。ドラッグ中は動画の終わりと再生位置に吸い付く。Altキーを押している間は吸い付かない。
- 「ここで分割」は、再生位置でフォーメーションを2つに分ける。
- 「動画に合わせる」は、全体が動画と同時に終わるよう、すべての長さを同じ比率で伸縮する。
- 止まっているときは、常に再生位置のフォーメーションを編集できる。再生中に丸をつかむと、再生が止まってそのまま動かせる。

| キー | 動作 |
|---|---|
| Space | 再生 / 停止 |
| ← / → | 0.25秒ずつ移動（Shiftを押しながらだと0.04秒） |
| ⌘ / Ctrl + S | 今すぐ保存 |

### 移動の速さ
各フォーメーションの最初に、前の位置から移動する。移動時間は、そのフォーメーションの長さを超えない。

| 設定 | 移動にかかる時間 |
|---|---|
| 瞬時 | 0秒 |
| とても速い（初期値） | 0.15秒 |
| 速い | 0.3秒 |
| 標準 | フォーメーションごとの「移動 … 拍」とテンポから計算 |
| 秒数を指定 | 0〜30秒 |

テンポの初期値は120 bpm。

### 書き出し
| 種類 | 内容 |
|---|---|
| 動画 | 上に元の動画、下にフォーメーションを並べた幅1080pxの動画。音も入る。ブラウザが対応していればMP4、なければWebM |
| 画像 | フォーメーションごとのPNG図をまとめたzip |
| JSON | プロジェクト全体。バックアップや別の端末への移動に使う。読み込むと今の内容と置き換わる |
| メモ | ダンサー1人分の動きを文字か画像で出す（休んだ人用）。詳しくは [docs/absent-memo-spec.md](docs/absent-memo-spec.md) |

- 動画の書き出しは実際の再生時間だけかかる。終わるまでタブを前面に開いておく。
- 動画の書き出しは最新のChromeかEdgeを推奨。SafariとiPhoneでは未確認。
- ブラウザが再生できない動画（一部のiPhoneのHEVC形式など）は、MP4（H.264）に変換してから使う。

### 保存
- 変更すると、使っているブラウザの中（localStorage）に自動で保存する。別のブラウザや端末には引き継がれない。
- 保存するのは、ダンサー、フォーメーション（参考写真を含む）、テンポ、移動の設定、動画のファイル名と長さ。
- 動画そのものは保存も送信もしない。開き直したら、動画を読み込み直す。

### 言語
- 日本語と英語。初回はブラウザの言語に合わせ、ロゴの横のボタンで切り替える。選んだ言語は記憶する。
- 自動で付いた名前（「フォーメーション 1」など）は言語に合わせて変わる。自分で付けた名前は変わらない。

## Publish on GitHub Pages

1. Create a repository and upload `index.html` (and this README) to the `main` branch.
2. Open **Settings → Pages**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
3. After a minute the app is live at `https://<your-name>.github.io/<repository-name>/`.

Free GitHub Pages needs a public repository.
