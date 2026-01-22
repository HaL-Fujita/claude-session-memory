# Claude Code Session Memory

Claude Codeでセッション間の記憶を自動的に保持するスキルです。

## 機能

- **自動読み込み**: セッション開始時に前回の作業内容を自動で復元
- **自動保存**: タスク完了ごとに自動で進捗を保存
- **プロジェクト別**: 各プロジェクトごとに独立したメモリを保持

## インストール

```bash
# スキルディレクトリを作成（なければ）
mkdir -p ~/.claude/skills

# スキルをコピー
curl -o ~/.claude/skills/session-memory.md https://raw.githubusercontent.com/HaL-Fujita/claude-session-memory/main/session-memory.md
```

## 設定

`~/.claude/CLAUDE.md` に以下を追加:

```markdown
## Active Skills
- **session-memory**: Automatically maintain `CLAUDE.local.md` in each project for persistent memory across sessions.
```

## 動作

### セッション開始時
1. プロジェクトルートの `CLAUDE.local.md` を確認
2. 存在すれば読み込み、前回の状況を報告
3. なければ新規作成

### セッション中
- タスク完了時に自動更新
- 重要な決定を記録
- エラーやブロッカーを記録

### CLAUDE.local.md の例

```markdown
# Session Memory

## Last Updated
2024-01-22 15:30

## Current Status
認証機能の実装中

## Recent Work
- [2024-01-22] ログイン画面のUIを作成
- [2024-01-21] データベーススキーマを設計

## Pending Tasks
- [ ] パスワードリセット機能
- [ ] メール認証

## Key Decisions
- **JWT使用**: セッション管理にJWTを採用（スケーラビリティのため）

## Context & Notes
- NextAuth.jsを使用
- テスト環境のDBは localhost:5432
```

## 注意

- `CLAUDE.local.md` を `.gitignore` に追加してください
- ファイルは200行以内に保たれます

## License

MIT
