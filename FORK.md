# claude-code-webui — ma-home fork

Upstream: [sugyan/claude-code-webui](https://github.com/sugyan/claude-code-webui) @ `0.1.56` (archived).

This fork adds **`appendSystemPrompt`** to `POST /api/chat` so presence-ui can inject
sociality context without polluting the user message in Claude Code JSONL history.

## Delta from upstream

| File | Change |
|------|--------|
| `shared/types.ts` | `ChatRequest.appendSystemPrompt?: string` |
| `backend/handlers/chat.ts` | Pass `appendSystemPrompt` → `query({ options })` |
| `backend/package.json` | Package `claude-code-webui-ma-home`, bin `claude-code-webui-ma-home` |

## SDK mapping

```typescript
query({
  prompt: chatRequest.message,           // まーの純粋な発話
  options: {
    appendSystemPrompt: chatRequest.appendSystemPrompt,  // 社会性ブロック
    resume: sessionId,
    cwd: workingDirectory,
    ...
  },
});
```

Claude Code stores **user `prompt` in JSONL**; `appendSystemPrompt` affects the model only.

## Build & install (ma-home)

```powershell
cd C:\Users\ma\src\embodied-claude
.\scripts\setup-claude-code-webui-fork.ps1
```

Produces global command: **`claude-code-webui-ma-home`**

`run-webui-ma-home.ps1` prefers this binary when present.

## Git remotes（プッシュできないとき）

`git clone` 直後は `origin` が **upstream（sugyan）** を指す。upstream は **archived（読み取り専用）** なので `git push` は 403 になる。

| remote | URL | 用途 |
|--------|-----|------|
| `upstream` | `https://github.com/sugyan/claude-code-webui.git` | fetch のみ |
| `origin` | `https://github.com/ma0344/claude-code-webui-ma-home.git` | ma-home 差分の push 先 |

ローカルでリモートを直す:

```powershell
cd C:\Users\ma\src\embodied-claude\claude-code-webui-fork
git remote rename origin upstream   # まだ origin が sugyan のときだけ
git remote add origin https://github.com/ma0344/claude-code-webui-ma-home.git
```

## Publish fork

1. GitHub で **空のリポジトリ** を作成（README なし推奨）  
   例: `https://github.com/ma0344/claude-code-webui-ma-home`
2. push:

```powershell
cd C:\Users\ma\src\embodied-claude\claude-code-webui-fork
git push -u origin main
```

`Repository not found` → 手順 1 のリポジトリ作成がまだ。  
`403` + `archived` → まだ `origin` が sugyan を指している（上の remote 表を確認）。

## Tests

```bash
cd backend
npm install
npm test
```
