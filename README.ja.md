<div align="center">

<img src="assets/icon.svg" width="96" height="96" alt="household-management Logo" />

# Household Management

**Rust と egui で構築されたクロスプラットフォーム戸籍管理デスクトップアプリ — 戸籍・家族メンバーの CRUD、検索、フォーム検証に対応。**

[![Release](https://img.shields.io/github/v/release/wangchaozhi/household-management?color=007aff&label=Release)](https://github.com/wangchaozhi/household-management/releases)
[![Stars](https://img.shields.io/github/stars/wangchaozhi/household-management?style=flat&color=f59e0b)](https://github.com/wangchaozhi/household-management/stargazers)

[English](README.md) | [简体中文](README.zh-CN.md) | **日本語**

[最新版をダウンロード](https://github.com/wangchaozhi/household-management/releases/latest)

</div>

---

Rust と egui で開発されたモダンなクロスプラットフォーム戸籍管理デスクトップアプリです。充実した CRUD 操作、リアルタイム検索、わかりやすいフォームバリデーションを備えています。

## スクリーンショット

画像は [Zhihu プロジェクト紹介記事](https://zhuanlan.zhihu.com/p/2096939827879060657) より引用しています。

**戸籍一覧と詳細（サンプルデータ）**

![戸籍一覧と詳細](docs/images/zhihu/2096939827879060657-01.jpg)

**新規戸籍登録とフォーム検証**

![新規戸籍登録とフォーム検証](docs/images/zhihu/2096939827879060657-02.jpg)

## 主な機能

- **戸籍管理**：戸籍情報の登録・閲覧・編集・削除（CRUD）に完全対応。
- **家族メンバー管理**：各戸籍に紐づく複数メンバーの詳細情報と続柄を管理。
- **検索・フィルタリング**：戸籍情報をリアルタイムに検索。
- **データ検証**：身分証明書番号の形式チェック、必須項目チェック、日付の妥当性検証と分かりやすいエラー表示。
- **モダンな UI**：`egui` による軽快でレスポンシブなインターフェース。
- **カスタムフォント**：中国語フォント表示をサポート。

## 技術スタック

- **Rust**：システムプログラミング言語
- **egui**：イミディエイトモード GUI フレームワーク
- **serde**：シリアライズ / デシリアライズ
- **chrono**：日時処理
- **uuid**：一意識別子生成

## ダウンロードとインストール

### ビルド済みリリース（推奨）

[Releases ページ](https://github.com/wangchaozhi/household-management/releases) からお使いの OS に合ったパッケージをダウンロードしてください：

- **Windows**：`household_management-windows-x86_64.exe.zip`
- **macOS**：`household_management-macos-universal.dmg`（Intel / Apple Silicon 対応）
- **Linux**：`household_management-linux-x86_64.AppImage`（ポータブル版）

### ソースからのビルド

#### 前提条件
- Rust 1.70+
- Cargo

#### Linux の追加依存パッケージ
```bash
sudo apt-get install libgtk-3-dev libxcb-render0-dev libxcb-shape0-dev libxcb-xfixes0-dev libxkbcommon-dev libssl-dev
```

#### ビルド手順
1. リポジトリをクローン
```bash
git clone https://github.com/wangchaozhi/household-management.git
cd household-management
```

2. ビルドして実行
```bash
cargo run --release
```

## プロジェクト構成

```text
src/
├── main.rs          # エントリーポイント
├── lib.rs           # ライブラリモジュール公開
├── app.rs           # アプリコア
├── config.rs        # 設定管理
├── data/            # データ層
│   ├── mod.rs
│   ├── models.rs    # データモデル
│   ├── manager.rs   # データ管理
│   └── validation.rs # バリデーション
├── ui/              # UI 層
│   ├── mod.rs
│   ├── components.rs # UI コンポーネント
│   ├── panels.rs    # パネル
│   ├── dialogs.rs   # ダイアログ
│   └── styles.rs    # スタイル・テーマ
└── utils/           # ユーティリティ
    ├── mod.rs
    ├── date.rs      # 日付ユーティリティ
    ├── format.rs    # フォーマット
    └── export.rs    # エクスポート
```

## コア機能

### 戸籍管理
- 戸籍の新規登録・編集・削除・詳細表示

### 家族メンバー管理
- メンバーの追加・編集・削除・続柄管理

### データ検証
- 身分証番号の形式チェック・必須項目チェック・日付妥当性チェック・エラーメッセージ表示

## 開発コマンド

```bash
# ビルド
cargo build

# テスト
cargo test

# リリースビルド
cargo build --release
```

## 自動ビルドとリリース

GitHub Actions による CI/CD を構成しています：

- **CI**：プッシュおよび PR ごとにテストとビルドを自動実行。
- **Release**：タグ作成時に全プラットフォーム向けパッケージを自動ビルド・公開。

```bash
git tag v1.0.0
git push origin v1.0.0
```

対応プラットフォーム：
- **Linux**：x86_64（AppImage）
- **Windows**：x86_64（実行ファイル + インストーラー）
- **macOS**：ユニバーサルバイナリ（Intel + Apple Silicon DMG）

## ライセンス

MIT License

## コントリビューション・お問い合わせ

Issue や Pull Request を歓迎します。ご質問は GitHub Issues よりご連絡ください。
