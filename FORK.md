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

## Publish fork (optional)

```bash
cd claude-code-webui-fork
git remote add ma-home git@github.com:<you>/claude-code-webui.git
git checkout -b ma-home/append-system-prompt
git push -u ma-home ma-home/append-system-prompt
```

## Tests

```bash
cd backend
npm install
npm test
```
