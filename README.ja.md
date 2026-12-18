<p align="center">
  <img src="icon.svg" alt="Pixel Office icon" width="112">
</p>

<h1 align="center">dsh-pixel-office</h1>

<p align="center"><b>DeepSeek Harness のセッションを、眺めてクリックできるピクセルオフィスに。</b><br>
固定ピクセルのオフィスビル · DSH 0.3.0-rc.2 対応メンテナンス版</p>

<p align="center">
  <a href="README.md">简体中文</a> ·
  <b>日本語</b> ·
  <a href="README.en.md">English</a>
</p>

<p align="center">
  <img alt="version" src="https://img.shields.io/badge/version-0.1.3-5b7cfa?style=flat-square">
  <img alt="DSH" src="https://img.shields.io/badge/DSH-0.3.0--rc.2-6b7280?style=flat-square">
  <img alt="Web UI acceptance" src="https://img.shields.io/badge/Web%20UI%20acceptance-24%20passed-2fbf8f?style=flat-square">
  <img alt="MIT" src="https://img.shields.io/badge/license-MIT-2fbf8f?style=flat-square">
</p>

<p align="center">
  <a href="https://github.com/Namiyau/dsh-pixel-office/releases/latest">最新リリースをダウンロード</a> ·
  <a href="CHANGELOG.md">変更履歴</a> ·
  <a href="docs/VERIFICATION.md">検証レポート</a> ·
  <a href="https://github.com/Thunderunruly/agent-office">元プロジェクト</a> ·
  <a href="https://github.com/Namiyau/dsh-pixel-office/issues">Issue</a>
</p>

---

## まずはざっくり

`dsh-pixel-office` は、DeepSeek Harness に固定ピクセルのオフィスを追加します。

- **ビル全体 = すべてのワークスペース**
- **1 フロア = 1 ワークスペース**
- **1 オフィス = 1 トップレベルセッション**
- **明かりがついていれば、そこで作業中**

フロアをクリックし、オフィスをクリックし、ピクセルのキャラクターをクリックすると、そのキャラクターのネイティブセッションが開きます。スクリーンショットでも別のチャットクライアントでもありません。DSH が Client プラグインに公開しているセッションメタデータを読み、進行中の仕事を「眺めて、中に入れる場所」に変えるプラグインです。

> 本リポジトリは、[Thunderunruly/agent-office](https://github.com/Thunderunruly/agent-office) をベースに **Namiyau** がメンテナンスする独立した適応版です。元プロジェクトの MIT ライセンスと著作権表示をそのまま保持しています。詳細は[元プロジェクトとライセンス](#元プロジェクトライセンス免責事項)をご覧ください。

## このバージョンでできること

### 🧩 DSH 0.3.0-rc.2 対応

- DSH 0.3 のネイティブな `agentTeam`（`{ enabled, tasks }`）と `subagentCatalog` を読み、カタログからチームメンバーの名前と役割を復元します。
- 通常のサブエージェント（`origin: 'subagent'`）とチームメンバー（`teammate`）を区別し、`side` / `rewind` の脇道セッションはオフィスに入れません。
- メインセッションは独立した社長室に、チームメンバーと通常のサブエージェントは共有オフィスのデスクに座ります。
- 古い `agentTeam.members` データ経路も引き続きサポートします。

### 🪟 小さいウィンドウでも部屋を切らない

固定された部屋のコアは 760×488 論理ピクセルです。ステージがコアより小さい場合：

- 部屋全体を**均等に縮小して中央に配置**し、6 つのデスク、社長室、すべてのキャラクターを表示します。
- キャンバスの論理解像度は 760×488 のまま保持します。
- ラベル、ホバー、クリック判定は同じ拡縮変換を共有するため、見えているキャラクターはすべてクリックできます。
- 広い画面では従来の固定ピクセル 2× を維持し、ビルとフロアの「広げればより多く見える」挙動も変わりません。

### 🫥 アイドルのサブエージェントを自動で非表示

`subagentCatalog` はセッションの進行に伴って履歴が増えていきます。現在は：

- チームメンバーまたは通常のサブエージェントが **24 時間**活動していない場合、オフィスのデスクを占有しなくなります。
- 実行中のワーカーは、作成から 1 日以上経っていても常に表示されます。
- 活動時刻には子セッションの `updatedAt` を使い、なければカタログ項目の `createdAt` にフォールバックします。時刻を取得できない項目は安全側に倒して表示したままにします。
- 非表示にするのはオフィス上の表示だけで、DSH のネイティブセッションやカタログの履歴は削除しません。
- オフィスページを開いたままでも 1 分ごとに再判定するため、新しいスナップショットを待たずに 24 時間の境界を反映します。

### 🏢 3 階層の固定ピクセルビュー

- **全体ビュー**：各フロアがワークスペース。明かりのついたオフィスは作業中のセッションです。
- **ワークスペースビュー**：各セッションがガラス張りのオフィス。チーム人数と実行状態が一目でわかります。
- **セッションビュー**：リードは専用オフィス、チームメンバーとサブエージェントは共有デスクにいます。デスクは最大 6 つ、それ以上のメンバーは人数で表示します。

### ⚡ リアルタイム・クリック・ナビゲーション

- `sessions.list` / `workspaces.list` のスナップショットを購読し、実行状態、タイトル、チーム人数、タスク進捗をその場で更新します。
- フロア → ワークスペース → セッションルームをクリックで移動。キャラクターをクリックすると対応するネイティブセッションが開きます。
- `Esc` またはパンくずリストで 1 階層上に戻れます。
- フロアやオフィスが画面に収まらない場合、エレベーターシャフトのピクセル矢印、ホイール、方向キーでページを切り替えられます。

### 🌗 昼夜とテーマ

- 07:00–19:00 は自動で昼、それ以外は夜。手動の「自動 / 昼 / 夜」切り替えもあります。
- 利用可能な場合はホストネイティブの `Button`、`SegmentedControl`、`Modal`、`Tooltip` を使用し、ライト / ダークテーマに合わせます。
- ローカルストレージのキーは `dsh.pixel-office.display.v1` の 1 つだけです。

## スクリーンショット

| 全体ビュー：タワー | ワークスペースフロア：オフィス一覧 |
| --- | --- |
| ![All view: one office tower, every floor is a workspace](docs/screenshots/city-day.png) | ![Workspace view: fixed-size glass offices, one per session](docs/screenshots/building-day.png) |

| セッションルーム：全メンバー表示（1440×900） | 夜間モード |
| --- | --- |
| ![Session room with all teammates visible in a fitted view](docs/screenshots/room-fit-day.png) | ![Night mode with lit windows](docs/screenshots/city-night.png) |

## インストール

**バージョンについて：プラグイン 0.1.3 は、DeepSeek Harness `0.3.0-rc.2` の分離された Web UI で 24 項目の受け入れ検証に合格しています。** `engines.dsh` の宣言範囲は `>=0.2.1-rc.3 <0.3.0-0 || >=0.3.0-rc.2 <0.4.0-0` のままですが、このバージョンは主に `0.3.0-rc.2` 向けに適応・検証しています。

### GitHub Release からインストール（推奨）

1. [最新リリース](https://github.com/Namiyau/dsh-pixel-office/releases/latest) を開き、`dsh-pixel-office-0.1.3.tgz` と対応する `.sha256` ファイルをダウンロードします。
2. ダウンロードしたパッケージを検証します（任意）：

   ```powershell
   Get-FileHash -Algorithm SHA256 .\dsh-pixel-office-0.1.3.tgz
   ```

3. DSH のプラグインマネージャーで tarball をインストールします：

   ```powershell
   dsh plugin --profile desktop add "<ダウンロード先>\dsh-pixel-office-0.1.3.tgz"
   ```

   または DSH のプラグイン管理画面でローカルパッケージ / ディレクトリを選択します（`install_bundle <tarball の絶対パス>` と同等）。

4. 初回インストール後は DSH のウィンドウを 1 回更新し、クライアントプラグインを起動グラフに入れます。以降の更新は通常ホット適用され、クライアントの再起動は不要です。

### ソースからインストール

```powershell
git clone https://github.com/Namiyau/dsh-pixel-office.git
cd dsh-pixel-office
node scripts/build.mjs
dsh plugin --profile desktop add "<リポジトリの絶対パス>"
```

`client.js` は `src/` から `node scripts/build.mjs` で生成してコミットしています。`src/` を変更した後は再ビルドしてください。

> **注意**：本リポジトリの変更版は GitHub Release とこのリポジトリのソースで配布しています。上流の npm パッケージ `dsh-pixel-office` と DSH プラグインマーケットの項目は元プロジェクトが管理しているため、本リポジトリの変更を含まないバージョンがインストールされる可能性があります。このバージョンを試すには上記の Release またはソースからのインストールを使ってください。

## 使い方

1. 左サイドバーの「ピクセルオフィス」エントリーをクリックします。
2. 全体ビューでフロアをクリックし、ワークスペースを開きます。
3. オフィスをクリックし、セッションルームを開きます。
4. 部屋の中のキャラクターをクリックし、そのネイティブセッションを開きます。
5. 上部の「自動 / 昼 / 夜」で明るさを切り替えるか、設定 → 一般 → **Pixel office display** から変更します。

## 仕組み

Host 側と Client 側を持つ DSH プラグインバンドルです：

- `index.js` — Host エントリー。バンドルの形を安定に保ち、現在のバージョンは主に Client の可視化を担当します。
- `client.js` — ブラウザーモジュール。セッション / ワークスペースのスナップショットを購読し、`OfficeModel`（ワークスペース → フロア → スタッフ）にまとめ、1 枚のキャンバスに 3 種類の固定ピクセルシーンを描画します。
- `cordis.patch.yml` — プラグイン行を登録するバンドルパッチ。
- `src/model.js` — 純粋なデータモデル。セッション / ワークスペース / Agent Teams / サブエージェントの帰属と 24 時間のアイドルフィルター。
- `src/render.js` — ビューポート、ピクセル拡縮、ヒットテスト、シーン遷移。
- `src/art-*.js` — ビル、フロア、部屋の固定ピクセル描画。
- `src/ui.js` / `src/app.js` — ページの外枠、ナビゲーション、ラベル、ヘルプ、昼夜切り替え。

依存パッケージもビルドフレームワークもありません。`scripts/build.mjs` が `src/` を単一ファイルの `client.js` に連結し、`scripts/verify.mjs` がモデル、シーン、ビューポート、アイドルフィルターを Node で検証します。

## 検証と開発

```powershell
node scripts/build.mjs --check   # 構文 / manifest / ポリシー検証
node scripts/verify.mjs          # モデル + シーン + ビューポート + アイドルフィルターのオフライン検証
node scripts/build.mjs           # client.js を再生成
```

このリリースの検証概要：

- `node scripts/build.mjs --check`：成功（9 sources, manifests valid）
- `node scripts/verify.mjs`：成功（6 viewports, 4 buildings, 15 sessions, 5 members, zh/en 67 keys）
- 分離された DSH `0.3.0-rc.2` Web UI の受け入れ検証：**24 PASS / 0 FAIL**。ネイティブの Team / 通常サブエージェントの識別、部屋のコア全体の表示、ラベルがステージからはみ出さないこと、ヒットターゲット、キャラクターをクリックしてネイティブセッションを開くこと、リアルタイムの `running → idle`、コンソール / ページエラーなしを確認しています。
- 分離検証ではテスト専用の決定論的 fake LLM provider を使い、ネイティブの DSH Agent loop、サブエージェントランタイム、Teams、永続化、Web 層を駆動しました。オンラインのモデルにはリクエストしていません。

詳細は [docs/VERIFICATION.md](docs/VERIFICATION.md)、モデルとシーンの仕様は [docs/SPEC.md](docs/SPEC.md)、リリース手順は [docs/RELEASING.md](docs/RELEASING.md) を参照してください。

## プライバシーと権限

- DSH がすでに Client プラグインへ公開しているセッションメタデータのみを読みます：タイトル、実行状態、更新時刻、作業ディレクトリ、親セッション、チームプロジェクション、コンパクトな作業 / タスクプロジェクション。
- セッションログファイルは読み書きせず、ネットワークリクエストもテレメトリーもありません。
- DSH 本体を変更せず、キャンバスから権限を付与したり、メッセージを送信したり、セッションを変更したりしません。
- ローカルストレージは `dsh.pixel-office.display.v1`（昼夜の表示設定）のみです。

## 既知の制限

- 共有オフィスのデスクは最大 6 つです。表示対象のメンバーがそれより多い場合は人数で表示します。非表示の履歴サブエージェントはデスクを使いません。
- アイドル非表示のしきい値は現在 24 時間固定です。変更するには `OFFICE_SUBAGENT_IDLE_MS` を書き換えて再ビルドします。
- `updatedAt` / `createdAt` がない項目は安全側に倒して表示します。トップレベルセッション / リードはアイドルを理由に非表示にしません。
- 小さいステージでは部屋全体を縮小するため、ピクセルアートは固定 2× よりやや小さく、やや柔らかく見えます。すべてのデスクを見せるためのトレードオフです。
- `sessionKanban` は DSH 0.3 のデフォルトプロジェクションではありません。外部のプロジェクション提供者がない場合、ホワイトボードは「タスクなし」と表示します。
- 読み取り専用の可視化であり、承認、権限付与、メッセージ送信のための画面ではありません。
- 分離検証は fake LLM provider を使い、オンラインのモデルにはリクエストしていません。実際のモデルの振る舞いは DSH 自体に依存します。

## 元プロジェクト・ライセンス・免責事項

本リポジトリは **Namiyau** がメンテナンスする独立した適応版で、**Thunderunruly** の元プロジェクトに基づいています：

- 元プロジェクト：[Thunderunruly/agent-office](https://github.com/Thunderunruly/agent-office)
- 原作者：Thunderunruly
- 元プロジェクトのライセンス：**MIT License**
- 元の著作権表示：Copyright (c) 2026 Thunderunruly

元プロジェクトの MIT ライセンス全文と著作権表示を [`LICENSE`](LICENSE) にそのまま保持しています。帰属、変更内容、再配布時の条件は [`NOTICE.md`](NOTICE.md) を参照してください。本リポジトリの追加変更には、DSH 0.3.0-rc.2 のデータ対応、小さいステージでの部屋の自動フィット、24 時間アイドルのサブエージェント非表示、検証資料と GitHub リリースの整理が含まれます。元のピクセルアート、シーン構成、UI デザイン、製品名は元プロジェクトによるものです。

> これは独立したコミュニティプラグインであり、DeepSeek の公式製品ではありません。「DeepSeek」「DeepSeek Harness」「DSH」は互換性を説明するためだけに使用しています。
