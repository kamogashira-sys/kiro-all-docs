# 01_story - 開発経緯・秘話

**Kiro が 2025-07-14 の「AI IDE」から、5 つの入口を持つ「1 つのエージェント」になるまでの経緯を、公式ブログに基づいて追うセクションです。本サイトの中核です。**

---

## 📂 このセクションのファイル
<!-- sources: n/a -->

| ファイル | 内容 |
|---------|------|
| [01_timeline.md](01_timeline.md) | **Kiro の年表**。公式ブログ 113 本から節目の 30 本を選び、各 1〜2 行の要旨。誕生 → GA と CLI → エディタの外へ → クラウドとモバイル → 1 つのエージェント |
| [02_one-agent.md](02_one-agent.md) | **1 つのエージェント、5 つの入口**。IDE（TypeScript）・CLI（Rust）・Web（Python）で別々だったハーネスを 1 つに統一した経緯、成果、Crew の例外、技術的な判断 |
| [03_cli-journey.md](03_cli-journey.md) | **Kiro CLI の道**。Amazon Q Developer CLI の終わりと Kiro CLI の誕生（2025-11-17）から、ACP・新 TUI・2.0・V3 早期提供・既定化まで。CLI 3.0 の現在の状態 |
| [04_crew-origin.md](04_crew-origin.md) | **Kiro Crew の起源**。社内 side project MeshClaw から OSS 公開へ。原則から外れて出荷した理由、3 人で週 1,000 PR、品質を保つ仕組み |

---

## 読む順番
<!-- sources: n/a -->

- 短く知りたい: [1 つのエージェント、5 つの入口](02_one-agent.md) だけ
- 流れで知りたい: [年表](01_timeline.md) → [1 つのエージェント、5 つの入口](02_one-agent.md) → [Kiro CLI の道](03_cli-journey.md) → [Kiro Crew の起源](04_crew-origin.md)
- 全記事を自分で追いたい: [公式ブログ索引](../03_reference/01_blog-index.md)（必読度と内容説明つき）

---

## 主な出典

| 記事 | 公開日 |
|---|---|
| [One agent, every surface: how we built the Kiro agent harness](https://kiro.dev/blog/one-agent/) | 2026-08-03 |
| [Introducing Kiro Crew](https://kiro.dev/blog/introducing-kiro-crew/) | 2026-08-04 |
| [Which Kiro app should I pick?](https://kiro.dev/blog/which-kiro-app-should-i-pick/) | 2026-08-12 |
| [Kiro CLI V3 is rolling out as the default experience](https://kiro.dev/blog/cli-3/) | 2026-10-09 |

CLI 3.0 の公開有無は執筆時に公式 changelog（<https://kiro.dev/changelog/cli/>）を実測し、掲載が無いため「予告」として書いています。

---

## 関連セクション
<!-- sources: n/a -->

- [00_start](../00_start/) - はじめての人向け
- [02_why-kiro-cli](../02_why-kiro-cli/) - 筆者の推し
- [03_reference](../03_reference/) - リファレンス
- [04_tools](../04_tools/) - ツール
- [サイト全体の目次](../README.md)
