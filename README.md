# トキメキ ポリシーサイト

App Store 提出時に必要な「プライバシーポリシー外部URL」を提供するための GitHub Pages サイトです。

## 構成

```
tokimeki-policy/
├── index.html       トップページ（アプリ紹介）
├── terms.html       利用規約
├── privacy.html     プライバシーポリシー
├── community.html   コミュニティガイドライン
├── style.css        共通スタイル
└── README.md        この手順書
```

## GitHub Pages 公開手順（5分）

### 1. GitHub にリポジトリ作成

1. https://github.com/new
2. Repository name: `tokimeki-policy`
3. Public（必須／Privateでは GitHub Pages 無料枠で公開不可）
4. README は追加しない（このREADMEを使う）
5. Create repository

### 2. ローカルからプッシュ

```bash
cd "/Users/s30986/Library/CloudStorage/GoogleDrive-e72961202@gmail.com/マイドライブ/claud code用/tokimeki-policy"
git init
git add .
git commit -m "Initial: policy pages"
git branch -M main
git remote add origin https://github.com/<あなたのGitHubユーザー名>/tokimeki-policy.git
git push -u origin main
```

### 3. GitHub Pages 有効化

1. リポジトリページ → **Settings** タブ
2. 左メニュー **Pages**
3. Source: **Deploy from a branch**
4. Branch: **main** / **/(root)** → Save
5. 約1分後、上部に公開URLが表示される

### 4. 公開URL確認

```
https://<あなたのGitHubユーザー名>.github.io/tokimeki-policy/
```

各ページ：
- トップ: `https://<user>.github.io/tokimeki-policy/`
- 利用規約: `https://<user>.github.io/tokimeki-policy/terms.html`
- プライバシー: `https://<user>.github.io/tokimeki-policy/privacy.html`
- コミュニティ: `https://<user>.github.io/tokimeki-policy/community.html`

### 5. アプリの定数を更新

公開URL確定後、アプリ側の以下を書き換え：

`brand-events-app/lib/operatorInfo.ts`:
```ts
policyBaseUrl: 'https://<あなたのGitHubユーザー名>.github.io/tokimeki-policy',
```

## App Store Connect への登録

App Store Connect → アプリ情報 → 一般情報：

| 項目 | 値 |
|---|---|
| プライバシーポリシーURL | `https://<user>.github.io/tokimeki-policy/privacy.html` |
| 利用規約URL（任意） | `https://<user>.github.io/tokimeki-policy/terms.html` |
| サポートURL | `https://<user>.github.io/tokimeki-policy/` |
| マーケティングURL（任意） | 同上 |

## 更新方法

ファイルを編集してプッシュするだけ：

```bash
git add .
git commit -m "Update privacy policy"
git push
```

数十秒で本番反映されます。

## ⚠️ 公開前の確認事項

| 項目 | 現状 | 確定要 |
|---|---|---|
| 運営者名 | 「個人事業主 江夏」（仮） | 法人化時は法人名に差し替え |
| メールアドレス | `e72961202@gmail.com` | 専用メアド取得時に差し替え |
| 所在地 | 「東京都」（仮） | 正しい都道府県に差し替え |
| 最終更新日 | 「2026年X月X日」 | 公開日に差し替え |

これら全ては HTML ファイル内を検索置換、もしくは `lib/operatorInfo.ts` を更新後、HTMLを再生成すれば一括差し替え可能です。
