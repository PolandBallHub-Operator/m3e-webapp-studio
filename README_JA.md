# 🧉 Matech Expressive Studio

**UI design toolの直感 × Application Studioの構造美を、Webへ。**  
**Material 3 Expressive のUI設計から、Activity遷移・ブロック処理・生JavaScript・ビルド不要HTML出力までブラウザ1つで完結する無料OSSスタジオ。**

[![License](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](#ライセンス)
[![Powered by Matecha](https://img.shields.io/badge/Powered%20by-Matecha%203.7.0-6750A4.svg)](https://github.com/PolandBallHub-Operator/mateui-expressive/)
[![Design](https://img.shields.io/badge/Material%203-Expressive-E8DEF8.svg?labelColor=6750A4)](#uiライブラリmatecha-expressive-webについて)
[![Dependencies](https://img.shields.io/badge/Runtime%20Dependencies-0-brightgreen.svg)](#なぜ-matech-expressive-studio-なのか)
[![Build Step](https://img.shields.io/badge/Build%20Step-不要-orange.svg)](#クイックスタート)
[![FOSS](https://img.shields.io/badge/100%25-無料%20%26%20OSS-ff69b4.svg)](#ライセンス)

[🚀 ライブデモ](#) · [🌐 English README](./README.md) · [🧉 Matecha UI ライブラリ](https://github.com/PolandBallHub-Operator/mateui-expressive/) · [🐛 Issue・要望](#)

<!-- ここにスタジオのスクリーンショットや動作GIFを挿入 -->
<!-- ![Matech Expressive Studio Demo](./docs/hero-demo.gif) -->

</div>

---

## 💡 デザイナーが「絵」を描き、エンジニアが「一から書き直す」時代を終わらせる。

Webアプリ開発では、いつも同じ壁にぶつかります。
1. デザインツールで作った綺麗な画面を、エンジニアが目視でHTML/CSSに翻訳し直す。
2. 紙芝居プロトタイプでは「入力に応じた分岐」や「本当の操作感」が伝わらず、実装後に手戻りする。
3. 既存のM3デザインツールやノーコード環境は、少しでも凝ったコードを書こうとするとすぐ限界が来る。

**Matech Expressive Studio は、その「プログラマーとデザイナーの壁」を壊すために生まれました。**  
ゼロ依存・完全スクラッチ実装の Web Components ライブラリ [**Matecha Expressive Web (v3.7.0)**](https://github.com/PolandBallHub-Operator/mateui-expressive/) をエンジンに採用し、ドラッグ＆ドロップで作ったUIが**その場で動き、そのままビルド不要の単一HTMLとして実装へ持ち出せる**次世代ビジュアル開発環境です。

---

## ✨ 既存ツールとの違い

| 機能・特徴 | デザインツール（静止画中心） | クローズドなノーコード | 🧉 Matech Expressive Studio |
| :--- | :---: | :---: | :---: |
| **直感的なドラッグ＆ドロップ設計** | ✅ | ✅ | ✅ **40種以上のM3 Expressive部品** |
| **実機レベルで動くプレビュー** | ⚠️ 画面リンク中心 | ✅ | ✅ **即時 `Run` モード（変数・分岐・JS動作）** |
| **Webでの「Activity概念」＆戻る履歴** | ❌ | ❌ | ✅ **遷移アニメ＆タブレット自動Split View** |
| **ブロックプログラミング (`Materatch`)** | ❌ | ⚠️ 独自制限あり | ✅ **変数・条件分岐・ループ・ダイアログ・通信** |
| **生JavaScript＆カスタムHTML記述** | ❌ | ❌ 書き出し不可 | ✅ **インラインJS・WebView連携・出力後追記** |
| **クリーンなHTML出力（ビルド不要）** | ❌ ハンドオフのみ | ❌ ロックイン | ✅ **単一HTMLファイルで即デプロイ可能** |
| **コスト・データ管理** | 有料 / クラウド | 有料 / クラウド | ✅ **完全無料FOSS・ブラウザ内IndexedDB保存** |

---

## 🔥 4つのキラー機能

### 1. `Design`・`Run`・`Code` をワンクリックで往復する開発体験
左に「部品パレット＆Component Tree」、中央に「端末キャンバス」、右に「属性・サイズ・アニメ設定」を集約。配置する部品は最初から本物の Web Components（`<md-filled-button>`、`<md-bottom-sheet>`、`<md-pull-to-refresh>` など）として構築されるため、**Runタブに切り替えた瞬間にアプリとして動き、CodeタブでそのままHTMLを確認・出力**できます。Seed色1つでアプリ全体の配色（HCT動的カラー）とダークモードをリアルタイム切替可能です。

### 2. Webアプリで使える「Activity概念」＆ 自動 Split View
Android Studioの設計思想をWebへ持ち込みました。
- **Activity管理＆戻るスタック**：`MainActivity` や `DetailActivity` 単位で画面を整理。スライド・フェード・下から上・ズームの遷移アニメーションも選択するだけ。
- **タブレット自動Split View（2画面分割）**：チェック1つで「左に一覧・右に詳細」の2ペイン構成を定義可能。画面幅 `600px` 以上で自動的に2画面表示、スマホ幅では単一画面遷移へ切り替わります。
- **8端末プリセット＆画面回転**：Phone、Pixel、Small、Foldable、Tablet（縦/横）、Wear、TVをワンクリックで切り替え、レスポンシブ崩れを初期段階で解消します。

### 3. ノーコードの手軽さ × プロコードの自由度（3層ロジック）
見た目を並べるだけで終わらない、エンジニアが本気で使える拡張性を備えています。
1. **ワンクリック動作設定**：画面遷移、各種オーバーレイ開閉（Dialog / Bottom Sheet / Drawer / Top Popup / Snackbar）、Toast通知、ダーク切替をプルダウンで設定。
2. **Materatch（ブロック開発）**：Scratch感覚で変数、入力欄の値参照（`{@部品id}`）、条件分岐（もし〜なら）、繰り返し、質問ダイアログ、メッセージ送受信を組み立て可能。
3. **プロコード直結**：
   - クリック動作やブロック内から**カスタムJavaScript**を直接実行（`Activity` / `MateCha` / `Vars` APIにフルアクセス）。
   - 自前HTML/JSを動かせる **WebView (`iframe`)** 部品から、`Matecha.go()` / `Matecha.toast()` / `Matecha.setVar()` / `Matecha.runJS()` 経由で親アプリを操作可能。
   - エクスポートされたHTML末尾の `/* YOUR LOGIC HERE */` に、そのままAPI通信や認証ロジックを書き足して本番開発へ進めます。

### 4. 30秒で始められる「22種のテンプレート」＆ ローカル完結保存
**Template Store** にはログイン、ダッシュボード、ECショップ、チャット、Split View、ToDo、音楽プレーヤー、クイズ、オンボーディングなど**22種類の完成テンプレート**を内蔵。環境構築もアカウント登録も不要で、作業内容はブラウザ内の **IndexedDB** へ自動保存、`.m3es` ファイルでいつでもバックアップ＆共有できます。

---

## 🧉 UIライブラリ「Matecha Expressive Web」について

Matech Expressive Studio の表現力と軽快さは、オープンソースUIライブラリ [**Matecha Expressive Web**](https://github.com/PolandBallHub-Operator/mateui-expressive/)（`matecha-3.7.0-all.js`）によって支えられています。

- **`@material/web` v2.5.0 API互換**：標準44要素＋Expressive独自追加38要素＝**計82コンポーネント**を収録。
- **Material 3 Expressive の手触り**：スプリングアニメーション、押下時のシェイプモーフィング、波打つ（Wavy）プログレス＆スライダー、Pull to refresh、Search view、動的カラー生成（`tonal` / `expressive` / `vibrant`）を標準実装。
- **完全スクラッチ＆依存関係ゼロ**：Litもtslibもビルド手順も不要なプレーンWeb Components実装。

> **免責事項**：Matech Expressive Studio および Matecha は Google LLC の公式製品ではなく、提携・後援関係はありません。「Material Design」「Material Web」等の名称は互換性説明のためにのみ使用しています。

---

## 🚀 クイックスタート

1. モダンブラウザ（Chrome/Edge 111+、Safari 16.4+、Firefox 113+）でスタジオを開きます。
2. **Template Store** からベースを選ぶか、新規プロジェクトを作成します。
3. 部品をドラッグ配置し、Seed色や動きを調整して **Run** モードで動作確認。
4. **Export HTML** を押すと、ビルド不要でそのまま動くHTMLファイルが出力されます。


本番運用のヒント：安定運用のため、本番公開時はCDNのバージョンタグ固定または matecha-3.7.0-all.js のセルフホストをおすすめします。

🗺️ ロードマップ
[x] M3 Expressive ビジュアルエディタ（40+部品・Component Tree・配置ツールバー）

[x] Activity画面遷移・戻るスタック・タブレット自動Split View

[x] Materatchブロック処理 ＋ カスタムJS ＋ WebViewブリッジ

[x] 22種のテンプレートストア ＋ IndexedDB自動保存 ＋ .m3es バックアップ

[ ] 出力HTMLの完全双方向インポート（エンジニア追記JSの保持）

[ ] 外部API（Fetch / JSON）連携ブロックの追加

[ ] ワンクリック共有プレビューURL機能

🤝 コントリビュート
Issue報告、機能要望、テンプレート追加、PRは大歓迎です！

「面白い！」「使ってみたい！」と思っていただけたら、Matech Expressive Studio とベースライブラリ mateui-expressive の両方に ⭐ Star をいただけると開発の大きな励みになります！

📄 ライセンス
Apache License 2.0 のもとで公開されています。詳細は LICENSE をご確認ください。
