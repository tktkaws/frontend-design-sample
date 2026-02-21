# Apple Music風 フロントエンドエンジニア ポートフォリオ

## 概要

Apple Musicのデスクトップ/Web版のデザイン言語を再現したフロントエンドエンジニアのポートフォリオサイト。フロストグラス効果、アニメーショングラデーション、カプセル型ボタンなどAppleらしい洗練されたUIを全面的に採用している。

---

## デザインコンセプト

| 項目 | 内容 |
|------|------|
| テーマ | ダークモード（Apple Music ネイティブ） |
| アクセントカラー | `#FC3C44`（Apple Music Red） |
| フォント | Outfit（見出し） / Noto Sans JP（本文） |
| レイアウト | フルワイド1カラム + 上部タブナビゲーション |
| ターゲット | 採用担当者・エンジニアリングマネージャー |

---

## カラーパレット

```
背景（ベース）       : #000000
背景（プライマリ）    : #1C1C1E
背景（セカンダリ）    : #2C2C2E
背景（ターシャリ）    : #3A3A3C
グラス              : rgba(30, 30, 32, 0.78)
グラスボーダー       : rgba(255, 255, 255, 0.08)
テキスト（主）       : #FFFFFF
テキスト（副）       : rgba(255, 255, 255, 0.55)
テキスト（控えめ）    : rgba(255, 255, 255, 0.3)
アクセント（赤）      : #FC3C44
ピンク              : #FF375F
ブルー              : #0A84FF
グリーン             : #30D158
オレンジ             : #FF9F0A
パープル             : #BF5AF2
ティール             : #64D2FF
```

Apple のシステムカラーに準拠した6色のアクセントパレットを使用。各スキルカード・経歴アイテムに個別のカラーを割り当てている。

---

## Spotify版との比較

| 要素 | Spotify版 | Apple Music版 |
|------|-----------|---------------|
| レイアウト | サイドバー + メインの2カラム | フルワイド1カラム |
| ナビゲーション | 左サイドバー固定 | 上部タブナビ（フロストグラス） |
| プレイヤー | 画面下部固定バー（全幅） | フローティングカプセル（中央配置） |
| アクセントカラー | `#1DB954`（緑） | `#FC3C44`（赤） |
| 背景 | 単色ダーク `#121212` | アニメーションメッシュグラデーション |
| ボタン形状 | 円形 / ピル型 | カプセル型（`border-radius: 980px`） |
| カード角丸 | `8px` | `12px` — `20px` |
| ガラス効果 | なし | `backdrop-filter: saturate(180%) blur(40px)` |
| フォント | Syne / DM Sans | Outfit / Noto Sans JP |
| 経歴表示 | トラックリストテーブル | リストビュー（角丸カード内） |
| モバイルナビ | ボトムタブバー | タブナビ非表示（ロゴ+アバターのみ） |

---

## Apple Musicライクなデザイン要素

### アニメーションメッシュ背景

- 3つの巨大なグラデーションオーブ（赤・紫・青）が `filter: blur(120px)` で配置
- `@keyframes orbFloat` により20〜28秒周期でゆるやかに移動・拡縮
- 各オーブに異なる `animation-delay` と `animation-duration` を設定し、不規則な動きを実現

### フロストグラスナビゲーション

- スクロール前: 完全に透明
- スクロール後: `backdrop-filter: saturate(180%) blur(40px)` で背景がぼかされたグラス効果
- Apple Musicと同一のタブ型ナビゲーション（「今すぐ聴く」「見つける」「ライブラリ」）
- タブはピル型の背景ハイライトで切り替え
- スクロール位置に連動してアクティブタブが自動切り替え

### ヒーローバナー

- `border-radius: 20px` の角丸カード内にフルワイドで配置
- 3色のアニメーショングラデーション背景（赤→紫→青、12秒周期で遷移）
- ドットパターンのオーバーレイでテクスチャを追加
- 角丸アバター（Spotifyの円形と差別化）に光沢シャインエフェクト
- 名前にグラデーションテキスト（上: 白100% → 下: 白70%）

### クイックリンクカード

- 4つの横長カードでセクションへのショートカットを提供
- 各カードにユニークなグラデーション背景
- ホバーで `scale(1.03)` + `box-shadow` のリフトアップ効果

### スキルカード（Browse風カテゴリ）

- Apple Musicの「見つける」ページのカテゴリカードを再現
- 左下にスキル名、右上に絵文字アイコン（`rotate(12deg)`）
- ホバー時にアイコンが回転解除 + 拡大（`rotate(0deg) scale(1.15)`）
- 各カードにユニークなグラデーション（Appleシステムカラー準拠）

### プロジェクトカード（アルバムアート風）

- 正方形アートワーク + タイトル + 説明のアルバム表示スタイル
- `box-shadow: 0 4px 24px rgba(0,0,0,0.3)` でアートワークに深みを追加
- ホバー時に半透明ブラックオーバーレイ + 白い円形再生ボタンが出現
- Spotifyの緑再生ボタンとの差別化として白いボタン + ダーク三角形アイコンを採用

### 経歴リスト（Apple Musicリストビュー）

- `backdrop-filter: blur(40px)` のグラスカード内にリストを配置
- 各アイテム間に `0.5px` の区切り線（左インデントで番号部分を除外）
- 左に角丸グラデーションの番号バッジ
- 右にテック名のアクセントカラーバッジ（`background: rgba(252,60,68,0.15)`）
- クリックでイコライザーアニメーションが切り替わり、プレイヤーの情報が更新される

### フローティングプレイヤー

- 画面下部中央に浮遊するカプセル型（`max-width: 720px`、`border-radius: 16px`）
- フロストグラス背景 + 微細なボーダー + 深いドロップシャドウ
- プログレスバーはプレイヤー下端に統合（ホバーで太くなる）
- Spotify版の全幅固定バーと明確に差別化

### イコライザーアニメーション

- 4本のバーが `scaleY` で個別に振動
- 各バーに `0.15s` ずつずらした `animation-delay` で不規則な動きを表現
- 経歴リストの再生中アイテムとプレイヤーアートワーク内の両方に表示

---

## インタラクション・アニメーション

| インタラクション | 実装方法 |
|----------------|---------|
| ページ読み込みアニメーション | `@keyframes fadeUp` + `animation-delay` による段階的表示 |
| スクロール連動フェードイン | `IntersectionObserver` で `.scroll-in` 要素を監視 |
| ナビのフロストグラス | `window.scrollY > 40` で `backdrop-filter` クラスを切り替え |
| ヒーローグラデーション | `@keyframes heroShift` で `background-position` を12秒周期で遷移 |
| メッシュ背景の浮遊 | `@keyframes orbFloat` で3つのオーブを独立して移動・拡縮 |
| スキルカードアイコン回転 | CSS `:hover` で `rotate(12deg)` → `rotate(0deg) scale(1.15)` |
| プロジェクトカードオーバーレイ | CSS `:hover` で `opacity: 0` → `1` のフェードイン |
| 経歴クリックでプレイヤー更新 | JS でクリック対象の情報をプレイヤーに反映 |
| イコライザー | `@keyframes eqApple` で `scaleY(0.3)` — `scaleY(1)` を振動 |
| プログレスバー操作 | クリック位置から割合を計算し `width` を更新 |
| ナビタブのスクロール連動 | `IntersectionObserver` でセクション可視性を監視しタブを自動切替 |

---

## レスポンシブデザイン

### ブレイクポイント

| 幅 | 対応 |
|----|------|
| 768px以下 | ヒーロー縦並び / クイックリンク2カラム / タブナビ非表示 / 経歴メタ情報の縮小 |
| 480px以下 | クイックリンク1カラム / アバター縮小 / 経歴のメタ情報非表示 / コンテナパディング縮小 |

---

## 技術仕様

- **HTML/CSS/JS** のみで構成（フレームワーク不使用）
- **Google Fonts** から Outfit（ディスプレイ）と Noto Sans JP（本文）を読み込み
- CSS カスタムプロパティ（変数）で色・サイズ・フォントを一元管理
- `IntersectionObserver` によるスクロールアニメーション・タブ自動切替
- `backdrop-filter` によるフロストグラスUI
- セマンティックHTML構造

---

## ファイル構成

```
frontend-design-sample/
├── spotify/
│   ├── index.html      # Spotify風ポートフォリオ
│   └── DESIGN.md       # Spotify版デザインドキュメント
└── apple-music/
    ├── index.html      # Apple Music風ポートフォリオ
    └── DESIGN.md       # 本ドキュメント
```

---

## カスタマイズガイド

### 個人情報の変更

- ヒーローセクションの名前・肩書き・説明文を編集
- `hero-meta` 内の所在地・経験年数・プロジェクト数を更新
- コンタクトセクションのメールアドレス・各SNSリンクを差し替え

### プロジェクトの追加

`.projects-grid` 内に以下のテンプレートでカードを追加：

```html
<a class="project-card" href="#">
  <div class="project-card-art">
    <div class="art-inner" style="background: linear-gradient(145deg, #色1 0%, #色2 100%);">
      <span class="art-emoji">絵文字</span>
      <span class="art-label">ラベル</span>
    </div>
    <div class="project-card-play">
      <div class="project-card-play-icon">
        <svg viewBox="0 0 16 16"><path d="M3 1.713a.7.7 0 011.05-.607l10.89 6.288a.7.7 0 010 1.212L4.05 14.894A.7.7 0 013 14.288V1.713z"/></svg>
      </div>
    </div>
  </div>
  <div class="project-card-title">タイトル</div>
  <div class="project-card-sub">説明文</div>
</a>
```

### 経歴の追加

`.exp-list` 内に以下のテンプレートで行を追加：

```html
<div class="exp-item" data-idx="番号">
  <div class="exp-num">
    <div class="exp-num-art" style="background: linear-gradient(135deg, #色1, #色2);">
      <span class="exp-num-text">番号</span>
      <div class="exp-playing eq-apple">
        <div class="eq-apple-bar"></div>
        <div class="eq-apple-bar"></div>
        <div class="eq-apple-bar"></div>
        <div class="eq-apple-bar"></div>
      </div>
    </div>
  </div>
  <div class="exp-info">
    <span class="exp-title">ポジション名</span>
    <span class="exp-subtitle">企業名 — 担当業務</span>
  </div>
  <div class="exp-meta">
    <span class="exp-period">期間</span>
    <span class="exp-tech">技術スタック</span>
  </div>
</div>
```
