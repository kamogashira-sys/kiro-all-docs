# 04_tools - ツール

**Kiro の設定を確かめるツールと、組織のポリシーを作るツールを、HTML ファイル 1 本ずつで配るセクションです。**

---

## 📂 このセクションのファイル
<!-- sources: n/a -->

| ファイル | 内容 |
|---------|------|
| [kiro-conf-app.html](kiro-conf-app.html) | **猫でもわかるKiro 参照・設定補助アプリ**（設定アプリ）。Kiro の設定ファイルを読み込み、中身と実際の効き方を確かめるアプリ |
| [kgl-policy-generator.html](kgl-policy-generator.html) | **KGL ポリシージェネレータ**（試作版）。Kiro の Enterprise Management で使う組織のポリシーを、KGL（Kiro Governance Language。ルールと設定を YAML で書く形式）で作る道具 |

どちらも非公式のツールです。AWS や Kiro の公式のツールではありません。

---

## GitHub の画面では動きません

GitHub の画面で HTML を開くと、アプリは動かず、ソースが出ます。
使うときは、ファイルをダウンロードして、手元のブラウザーで開きます。
Web 版 <https://kiro-conf.kamogashira.net/> を使える人は、そちらでも同じツールを使えます。

---

## 使い方

### 1. ダウンロードする

1. 上の表のファイル名を押して、ファイルの画面を開きます。
2. 画面の右上にある「Download raw file」（下向きの矢印のボタン）を押します。
3. 2 本とも、同じフォルダーに置きます。設定アプリから KGL ポリシージェネレータへのリンクは、同じフォルダーにある `kgl-policy-generator.html` を開きます。
4. ファイル名は変えません。ブラウザーが `kgl-policy-generator (1).html` のように名前を変えたときは、元の名前に戻します。

「Raw」の画面を「名前を付けて保存」すると、中身が変わることがあります。「Download raw file」でダウンロードしてください。

### 2. Chrome か Edge で開く

| OS | 開き方 |
|---|---|
| Windows | エクスプローラーでファイルを右クリックし、「プログラムから開く」で Chrome か Edge を選びます。Chrome か Edge の画面にファイルをドラッグしても開けます |
| Mac | Finder でファイルを右クリックし、「このアプリケーションで開く」で Chrome か Edge を選びます。Chrome か Edge の画面にファイルをドラッグしても開けます。ダブルクリックすると、既定のブラウザーで開きます。Mac の既定のブラウザーは、変えていなければ Safari です |

設定アプリでは、「読み込み」の画面で `~/.kiro` などのフォルダーを選びます。
ブラウザーは、読み取りだけの許可を聞きます。
いまの設定アプリは、ファイルに書き込みません。

---

## Safari では一部の機能が使えません

設定アプリは、ブラウザーでフォルダーを選んで読む仕組み（`showDirectoryPicker`）を使います。
この仕組みは Chrome と Edge にあり、Safari にはありません。
Safari では、フォルダーを選ぶ代わりに、各行の「フォルダを読む（読み取り専用）」の欄で読みます。

---

## データを外に送りません

2 本とも、ブラウザーの中だけで動きます。
読み込んだファイルの中身は、どこにも送りません。

確かめ方は次のとおりです。

1. ツールを開き、ブラウザーの開発者ツールを開きます（Windows は F12、Mac は Command + Option + I）。
2. 「ネットワーク」（Network）のタブを開きます。
3. ツールを使います。フォルダーを読んでも、YAML を作っても、通信が出ないことを見ます。

kiro.dev などへのリンクを押したときだけ、ブラウザーがそのページを開きます。
Web 版は、配信のときに CSP（ブラウザーに「このページに許す通信」を伝える仕組み）を付けて、裏での通信を止めています。
ダウンロードした HTML を手元で開くと、CSP は付きません。

---

## KGL ポリシージェネレータは試作版です

出力は、公式の KGL ではありません。
そのまま組織のポリシーに使わないでください。
ページの上にも、閉じられない注意文が出ます。

---

## 確認した日と Kiro の版

| ツール | 確認した日と版 |
|---|---|
| 設定アプリ | 解説は 2026-11-25 の kiro.dev に合わせました。サンドボックス、Skills の置き場所、管理者の設定（Enterprise Management）は、2026-12-10 の kiro.dev に合わせ直しました。`/settings` の一覧は Kiro CLI 3.10.0 です（2026-12-10 に確認）。Crew のポリシーの項目は Kiro Crew v0.14.0 です |
| KGL ポリシージェネレータ | 公式の一覧は、2026-12-10 に確かめました。コンソールの名前は、2026-12-04 に確かめました |

ここに置いた 2 本は、2026-12-10 に組み立てました。同じ日に、手元のファイルとして Chrome で開き、エラーが出ないことと、設定アプリから KGL ポリシージェネレータへのリンクが開くことを確かめました。

---

## SHA-256

ダウンロードしたファイルが、ここに置いたファイルと同じかを確かめる値です。

| ファイル | SHA-256 |
|---|---|
| `kiro-conf-app.html` | `2cc850e1ed5e3fb200731c2fd569adf0758085dc1105d9dee4f554c829ea908b` |
| `kgl-policy-generator.html` | `abcb7ea0f64325c2f34dacfb8155dc7f1cd00a75c5d4cf55de2a5a3417a91355` |

ダウンロードしたフォルダーで、次のコマンドを動かします。
出た値が上の表と同じなら、同じファイルです。

```bash
# Mac（ターミナル）
shasum -a 256 kiro-conf-app.html kgl-policy-generator.html
```

```powershell
# Windows（PowerShell）
Get-FileHash -Algorithm SHA256 kiro-conf-app.html, kgl-policy-generator.html
```

PowerShell は、値を大文字で出します。大文字と小文字の違いは気にしなくてかまいません。

---

## 作り方とライセンス

2 本は、Web 版 <https://kiro-conf.kamogashira.net/> と同じ組み立てから作りました。
Web 版との違いは次の 2 つです。

- Web 版のページの上にあるサイト共通の帯は、入れていません。
- 2 本の間のリンクは、同じフォルダーのファイルを開く形のままです。

ライセンスは、このリポジトリと同じ [MIT License](../../LICENSE) です。

---

## 主な出典

- 設定アプリ: 公式ドキュメント <https://kiro.dev/docs/>（リファレンス <https://kiro.dev/docs/reference/>・Kiro CLI <https://kiro.dev/docs/cli/>・Kiro Crew <https://kiro.dev/docs/crew/>）
- KGL ポリシージェネレータ: Enterprise Management <https://kiro.dev/docs/enterprise/enterprise-management/>・KGL <https://kiro.dev/docs/enterprise/enterprise-management/kgl/>

---

## 関連セクション
<!-- sources: n/a -->

- [00_start](../00_start/) - はじめての人向け
- [01_story](../01_story/) - 開発経緯・秘話
- [02_why-kiro-cli](../02_why-kiro-cli/) - 筆者の推し
- [03_reference](../03_reference/) - リファレンス
- [サイト全体の目次](../README.md)
