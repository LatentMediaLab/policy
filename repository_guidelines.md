# Latent Media Lab. レポジトリ運用ルール

## はじめに

本ドキュメントは，Latent Media Lab. の GitHub Organization におけるレポジトリ運用ルールを定めるものである．

ラボの活動では TouchDesigner，Arduino，p5.js，Unity，Python などを併用するため，各環境で扱うべき .gitignore や大容量ファイルの方針が異なる．本ドキュメントはその実務的な指針を提供する．

AI 利用に関する方針は別ドキュメント（[AI 利用方針](./ai_usage_policy.md)）を参照のこと．

随時更新される．不足や改善点があれば Issue または直接の対話で受け付ける．

---

## 共通ルール

### レポジトリの作成と命名

- 作成場所：Organization「Latent Media Lab.」
- 命名規則：英小文字とハイフンを基本とする（例：`shadow-pareidolia`，`workshop-2026-spring`）
- 1 プロジェクト 1 レポジトリ．バージョンが上がっても新規作成しない

### README.md は必ず置く

各レポジトリのルートに `README.md` を置き，最低限以下を記載する．

- プロジェクトの概要（何を作っているか，何を試しているか）
- 使用しているツール・環境（TouchDesigner 2023.11820，Arduino UNO R4，p5.js 1.9 など）
- セットアップ手順（必要なライブラリ，ハードウェア接続など）
- AI に手伝ってもらった部分の開示（簡潔で良い）

### コミット粒度

- 1 コミット 1 目的を原則とする（「機能追加」「バグ修正」「リファクタリング」を混ぜない）
- コミットメッセージは何をしたかが分かる粒度で書く（`update` `fix` だけのメッセージは避ける）
- 日本語・英語どちらでも構わない

### ブランチ運用

- 個人プロジェクトは `main` 直接 push で構わない
- 共同制作・複数人での開発時は，feature ブランチを切って Pull Request を出す
- 大きな改変や別バージョンを試す場合は，ブランチを切るか，タグを打って区切る

### 公開設定

- Public 推奨
- 外部公開できない事情（コンペ提出前，共同研究の NDA など）がある場合は private で構わない

---

## .gitignore の基本

### 必ず除外するもの

OS・エディタが生成するファイル，ビルド成果物，依存パッケージのキャッシュは Git に含めない．

```gitignore
# OS
.DS_Store
Thumbs.db
desktop.ini

# Editor
.vscode/
.idea/
*.swp
*~

# Logs
*.log
```

### .gitignore のテンプレート

GitHub が公式に提供しているテンプレートが使える．

- 公式テンプレート集：https://github.com/github/gitignore
- レポジトリ作成時に GitHub の UI から選択することもできる

新規レポジトリ作成時に，関連するテンプレート（後述）をベースに，プロジェクト固有のものを追加していく形を推奨する．

---

## ツール別の運用

### TouchDesigner

#### .gitignore 推奨設定

```gitignore
# TouchDesigner
*.toe.bak
Backup/
*.toeNNN
*.tox.bak

# Cache
.local/

# OS
.DS_Store
Thumbs.db
```

#### 大容量ファイルの扱い

TouchDesigner では，動画素材，高解像度画像，3D モデル，ポイントクラウド，オーディオなど大容量ファイルを扱うことが多い．これらは本ドキュメントの「メディアファイルと Git LFS」セクションに従って管理する．

- 10 MB を超えるメディアファイルは Git LFS で管理
- LFS の容量を圧迫する超大容量ファイル（数百 MB 以上）は外部ストレージを使い，`README.md` にパスを記載

**.toe ファイルの扱い**：

- `.toe` ファイル本体は Git で管理する（バイナリだが多くの場合 10 MB 以下に収まる）
- 10 MB を超える場合は LFS で管理する
- `.toe` はバイナリなので diff が取れない．大きな変更時はコミットメッセージに変更内容を文章で書く
- 共同制作時は `.toe` の同時編集による衝突に注意．編集前に Pull する習慣をつける

### Arduino

#### .gitignore 推奨設定

```gitignore
# Arduino
build/
*.hex
*.elf
*.bin

# IDE
.vscode/
.cache/

# OS
.DS_Store
```

#### ライブラリの扱い

- Arduino 標準ライブラリは Git に含めない
- カスタムライブラリやサードパーティライブラリで，プロジェクト固有のバージョンを使う場合は，`lib/` ディレクトリに含めて管理する
- `README.md` に，必要なライブラリ名とバージョンを記載する

#### スケッチの構成

- 1 プロジェクト 1 スケッチを基本とする
- 複数のスケッチを試す場合は，`sketches/` ディレクトリ下に分けて配置する
- センサー固有のテストコードや実験用スケッチは `experiments/` ディレクトリに置く

### p5.js

#### .gitignore 推奨設定

```gitignore
# Node
node_modules/
package-lock.json
npm-debug.log

# Build
dist/
build/

# Cache
.cache/
.parcel-cache/

# OS
.DS_Store
```

#### ライブラリの扱い

- npm を使う場合：`package.json` のみ管理し，`node_modules/` は除外する
- CDN 経由で読み込む場合：`index.html` 内で URL を直書きする．`README.md` にバージョンを明記
- ローカルに置く場合：`libraries/` ディレクトリに配置し，Git に含める

#### アセットの扱い

10 MB を超えるアセット（動画，高解像度画像，音楽ファイル等）は Git LFS で管理する．本ドキュメントの「メディアファイルと Git LFS」セクションに従う．

### Unity / Unreal Engine

#### .gitignore 推奨設定

GitHub 公式テンプレートを使用する．

- Unity：https://github.com/github/gitignore/blob/main/Unity.gitignore
- Unreal Engine：https://github.com/github/gitignore/blob/main/UnrealEngine.gitignore

#### バイナリアセットの管理

ゲームエンジン系のプロジェクトはバイナリアセット（`.psd` `.fbx` `.wav` 等）が大きくなりやすい．本ドキュメントの「メディアファイルと Git LFS」セクションに従って LFS を利用する．

### openFrameworks

#### .gitignore 推奨設定

```gitignore
# Build
bin/
obj/
build/

# IDE
*.xcodeproj/xcuserdata/
*.xcworkspace/xcuserdata/
DerivedData/
*.suo
*.user
*.userosscache
*.sln.docstates
.vs/
.vscode/

# Compiled
*.o
*.obj
*.exe
*.app/

# OS
.DS_Store
Thumbs.db
```

公式テンプレートも参考にする：https://github.com/openframeworks/openFrameworks/blob/master/.gitignore

#### プロジェクト構成

openFrameworks のプロジェクトは，標準的に以下の構成で配置する．

- `src/`：自分のソースコード（`.h` `.cpp`）→ Git で管理する
- `bin/data/`：実行時に読み込むアセット（画像，音声，モデル等）→ 大容量ファイルは LFS または外部
- `bin/`（`data/` 以外）：ビルド成果物 → Git に含めない
- `addons.make`：使用している addon のリスト → Git で管理する
- IDE プロジェクトファイル（`.xcodeproj`，`.sln`，`Makefile`）→ Git で管理する

#### addon の扱い

oF の addon はプロジェクトの外側（`OF_ROOT/addons/`）に配置されるため，原則としてプロジェクトレポジトリには含めない．代わりに以下を行う．

- `addons.make` に使用 addon を記載する（標準）
- `README.md` に，使用している addon と入手先・バージョンを明記する
- カスタム addon やフォークした addon を使う場合は，submodule で管理するか，addon を `local_addons/` 等に置いて Git で管理する

#### bin/data/ のアセット管理

`bin/data/` には実行時に必要な素材が置かれる．サイズに応じて以下のように扱う．

- 10 MB 以下のアセット：通常の Git で管理
- 10 MB を超えるメディアファイル：本ドキュメントの「メディアファイルと Git LFS」セクションに従う
- 数百 MB を超える素材（長尺動画，AI モデル等）：外部ストレージに置き，`README.md` に配置先を記載

#### プラットフォーム間の差分

oF は macOS（Xcode），Windows（Visual Studio），Linux（Makefile）で IDE プロジェクトファイルが異なる．

- 共同制作で複数プラットフォームを跨ぐ場合，IDE プロジェクトファイルは全て含める
- `xcuserdata/` などのユーザー固有設定は `.gitignore` で除外する（上記テンプレートに含まれている）
- ビルド設定の差分が問題になる場合は，`README.md` にプラットフォーム別の手順を記載する

### Python（機械学習・AI 系）

#### .gitignore 推奨設定

```gitignore
# Python
__pycache__/
*.py[cod]
*$py.class
*.egg-info/
.Python

# Virtual env
venv/
.venv/
env/

# Jupyter
.ipynb_checkpoints/

# OS
.DS_Store
```

注：モデルファイル（`.pth` `.ckpt` 等）やデータセットは `.gitignore` で除外せず，Git LFS または外部ストレージで管理する．

#### モデルファイルとデータセットの扱い

学習済みモデル（`.pth` `.ckpt` `.safetensors` 等）やデータセットは，多くの場合 100 MB を超えるため，本ドキュメントの「メディアファイルと Git LFS」セクションに従う．

- 100 MB 以下のモデル：Git LFS で管理
- 100 MB を超えるモデル・大規模データセット：Hugging Face Hub または外部ストレージを使用
- `README.md` に，モデルやデータセットの入手先・配置場所を記載する

---

## メディアファイルと Git LFS

### 基本方針

ツールに関わらず，**10 MB を超えるメディアファイル（動画，画像，音声，3D モデル，AI モデル等）は Git LFS で管理する**ことを原則とする．

### サイズ別の管理方針

| サイズ | 推奨される管理方法 |
|--------|-------------------|
| 〜10 MB | 通常の Git で管理して構わない |
| 10〜100 MB | **Git LFS で管理する**（必須） |
| 100 MB 以上 | LFS または外部ストレージで管理する |

GitHub は 100 MB を超えるファイルの通常 push を拒否する．LFS を使えば push できるが，後述の容量制限に注意する．

### LFS で管理すべきファイルの例

```bash
# .gitattributes に記載する例
# 動画
*.mp4 filter=lfs diff=lfs merge=lfs -text
*.mov filter=lfs diff=lfs merge=lfs -text
*.mxf filter=lfs diff=lfs merge=lfs -text

# 画像（高解像度・レイヤー付き）
*.psd filter=lfs diff=lfs merge=lfs -text
*.tiff filter=lfs diff=lfs merge=lfs -text
*.exr filter=lfs diff=lfs merge=lfs -text

# 音声
*.wav filter=lfs diff=lfs merge=lfs -text
*.aiff filter=lfs diff=lfs merge=lfs -text

# 3D モデル
*.fbx filter=lfs diff=lfs merge=lfs -text
*.glb filter=lfs diff=lfs merge=lfs -text
*.obj filter=lfs diff=lfs merge=lfs -text

# AI モデル
*.pth filter=lfs diff=lfs merge=lfs -text
*.ckpt filter=lfs diff=lfs merge=lfs -text
*.onnx filter=lfs diff=lfs merge=lfs -text
*.safetensors filter=lfs diff=lfs merge=lfs -text
```

ただし上記でも，10 MB を下回るファイル（小さなテクスチャ，短い SE 等）は LFS に入れる必要はない．`.gitattributes` でファイル種別ごとに一律指定する場合と，個別に判断する場合がある．プロジェクトの実情に応じて使い分ける．

### LFS のセットアップ

```bash
# 初回のみ
git lfs install

# プロジェクトで LFS を使う場合
git lfs track "*.mp4"
git add .gitattributes
git commit -m "Track .mp4 files with Git LFS"
```

### LFS の容量制限

GitHub の Free プランでは以下の制限がある．

- **ストレージ**：1 GB まで無料
- **帯域**：月 1 GB まで無料

超過すると課金が必要になる．**AI モデル（数百 MB〜数 GB）や長尺動画**は LFS でも容量を圧迫するため，以下のいずれかを検討する．

- **Hugging Face Hub**：機械学習モデル・データセットの公開に
- **Google Drive / Dropbox**：研究室や個人で共有する素材に
- **研究室 NAS**：機密性のある素材や，大容量の動画素材に

外部ストレージを使う場合は，`README.md` にダウンロード先 URL またはパスを必ず記載する．

### 誤って大容量ファイルをコミットしてしまった場合

LFS を使わずに大容量ファイルをコミットして push した場合，履歴から削除する作業が必要になる．`git filter-repo` または `BFG Repo-Cleaner` を使う．対応に時間がかかるため，事前に `.gitattributes` を整えておくことが望ましい．

困った場合は相談すること．

---

## ライセンスと著作権

### LICENSE ファイル

公開レポジトリには `LICENSE` ファイルを置くことを推奨する．特に指定がなければ MIT License を選択して構わない．

### サードパーティ素材の扱い

- 自分が作成していない画像・音声・コードを含める場合，ライセンスを確認する
- ライセンス上 Git で公開できないものは，外部ストレージで管理し，個別に配布する
- 引用元・クレジットは `README.md` または `CREDITS.md` に明記する

---

## 今後追加予定の環境（ToDo）

以下の環境については，ラボでの利用実績や要望に応じて随時セクションを追加していく．現時点で利用予定がある，または追加してほしい環境があれば，Issue またはプルリクエストで提案すること．

- Processing
- Max/MSP
- Pure Data
- Cinder
- Three.js
- Blender（Python スクリプト・アセット管理）
- Houdini
- その他のクリエイティブコーディング環境

---

## 困ったときは

- `.gitignore` の書き方に迷う：[gitignore.io](https://www.toptal.com/developers/gitignore) で生成できる
- 大容量ファイルを push して拒否された：相談する
- バイナリの diff が取れず変更が分からない：コミットメッセージで補う

---

本ルールは Latent Media Lab. の運用実践に基づき随時更新される．
質問・指摘・提案は，Issue または直接の対話で受け付ける．
