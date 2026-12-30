---
name: cloudflare-security-audit-integration
description: Route explicitly requested security audits, threat modeling and security-focused change reviews to the pinned upstream Cloudflare security-audit skill, preserving repository governance and safety boundaries.
---

# Cloudflare security-audit integration

## 目的と適用範囲

このSkillは当該プロジェクトからCloudflare公式の `security-audit` を利用するための接続規約である。通常の品質監査を置き換えず、既存のController／Worker権限、受入条件、公開条件を変更しない。セキュリティ監査が依頼された場合、または現行の作業契約が要求する場合に限り適用する。

重点領域（実装・権限の実在を確認してから対象を確定）: Gmailとの連携境界、メールデータ、権限、送信判定、外部入力、依存関係・配布。

## 公式依存Skill

- Source: https://github.com/cloudflare/security-audit-skill
- Pinned commit: `ff8913ca900023b4b50b7d0db54fb9c321d7d29f`
- Entry point: `skills/security-audit/SKILL.md`
- Install reference: https://github.com/cloudflare/security-audit-skill/blob/ff8913ca900023b4b50b7d0db54fb9c321d7d29f/README.md
- License: MIT（上流の著作権表示とライセンスを保持する）
- Prerequisites: Node.js 18以上、Git、利用するハーネスのサブエージェント対応。

公式Skill本体はプロジェクトごとに複製しない。Codexは `~/.codex/skills/security-audit/`、Antigravityは `~/.gemini/config/skills/security-audit/` を公式READMEの導入先として参照する。実際のハーネス設定が異なる場合は公式仕様と実環境を照合する。

初回導入は、上流を隔離された領域に取得し、指定コミットをcheckoutしてHEADを照合したうえで、Skillの全指示・参照ファイル・スクリプト・依存関係・権限・外部通信を静的確認する。未解決のセキュリティ懸念があれば導入しない。合格後、公式READMEに従い `skills/security-audit` ディレクトリ全体をリンク解決済みの実ファイルとしてコピーする。既存Skillを確認せず上書き・削除しない。コピー内容の照合、Node/Git前提確認、新規セッションでの `security-audit` 認識確認を実施し、実行検証結果と固定コミットを記録する。更新は別途検証した新しい固定コミットへの明示変更とし、自動追従しない。

公式Skillが未導入、固定版未確認、または利用不能の場合は、その事実を記録し、既存の許可済み監査手段で実行可能な範囲を継続する。公式Skillを実行したとは報告しない。

## 監査手順

1. 既存の正本、現行Issue/PR、監査対象・信頼境界・固定Base/Headを確認する。対象外の他プロジェクトへ権限を拡張しない。
2. 公式 `security-audit/SKILL.md` を実際に読み、依頼に応じてGuidance、Threat Model、Diff Review、Full/Incremental Audit、Six-phase Auditを選択する。通常の差分には必要最小限のDiff Reviewを用いる。全体監査・再現実験・有償実行を自動起動しない。
3. 監査は可能な限り使い捨ての隔離環境で、対象checkoutを読み取り専用、出力先を限定して実施する。ホーム・本番資格情報・個人情報・秘密鍵・実利用データをマウントしない。ネットワークは許可された範囲だけとし、外部送信や依存取得を無断で行わない。再現には合成データ・mock・隔離環境を使用する。
4. 実際のコード経路、信頼境界、悪用成立条件、影響、根拠、是正案を確認する。未検証の候補と独立確認済みの指摘を区別する。既存の監査証跡を再利用し、同じ検証を無意味に反復しない。
5. Controllerが既存の手順で指摘を判定し、必要な是正を既存タスク管理に接続する。導入だけではIssue作成、製品実装変更、CI追加、本番操作、リリースを起動しない。監査実施範囲、固定SHA、使用モード、確認済み指摘、未確認事項、KPTを既存の報告先に記録する。

このSkillの存在だけでは公式Skillのインストール、実行、監査PASSを証明しない。
