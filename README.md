# your-app

このリポジトリは「小〜中規模の業務自動化アプリ」を管理する統合プロジェクトです。  
各アプリは `apps/` フォルダ内に独立して存在し、共通処理は `shared_libs/` にまとめています。

## 構成
your-app/
├─ docs/ # 共通ドキュメント・テンプレート
├─ shared_libs/ # 共通ライブラリ
├─ apps/ # 個別アプリ（例：excel_auto）
│ └─ excel_auto/
│ ├─ src/
│ ├─ tests/
│ ├─ data/
│ └─ README.md
└─ requirements.txt

## 開発ルール
- main：安定ブランチ（納品用）
- develop：統合開発ブランチ
- feature/[app名]：個別開発ブランチ