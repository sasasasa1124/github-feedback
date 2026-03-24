# @sasasasa1124/github-feedback

Floating feedback button for Next.js apps that lets users submit GitHub Issues directly from the UI.

- `?` icon fixed to bottom-right corner
- Markdown editor with **Write / Preview** tabs
- **Image paste** via Ctrl+V (uploads to your repo, embeds in the issue)
- Configurable via env vars — no code changes needed to point at a different repo

![demo](https://raw.githubusercontent.com/sasasasa1124/github-feedback/main/docs/demo.gif)

---

## Installation

```bash
npm install @sasasasa1124/github-feedback
```

**Peer dependencies** (must already be in your project):

```bash
npm install react next lucide-react
```

---

## Setup

### 1. Add env vars

```env
# .env.local
GITHUB_TOKEN=ghp_xxxxxxxxxxxxxxxxxxxx   # Personal Access Token — repo scope
GITHUB_OWNER=your-github-username
GITHUB_REPO=your-repo-name
```

> The token needs **`repo` scope** to create issues and upload image assets.

### 2. Create the API route

```ts
// app/api/feedback/route.ts
export const runtime = "edge"; // required for Cloudflare Pages / edge deployments
export { POST } from "@sasasasa1124/github-feedback/handler";
```

### 3. Add the component to your layout

```tsx
// app/layout.tsx
import { FeedbackPopup } from "@sasasasa1124/github-feedback";

export default function RootLayout({ children }) {
  return (
    <html>
      <body>
        {children}
        <FeedbackPopup />
      </body>
    </html>
  );
}
```

---

## Component Props

```ts
interface FeedbackPopupProps {
  /** API route path. Defaults to "/api/feedback" */
  apiPath?: string;

  /** GitHub issue labels to apply automatically */
  labels?: string[];

  /** Placeholder text for the Markdown textarea */
  placeholder?: string;
}
```

**Example with custom labels:**

```tsx
<FeedbackPopup
  labels={["bug", "user-report"]}
  placeholder="What went wrong? Include steps to reproduce..."
/>
```

---

## How image paste works

1. User pastes an image (Ctrl+V / Cmd+V) into the textarea
2. The image is shown as a thumbnail strip below the editor
3. On submit, each image is base64-encoded and sent to `POST /api/feedback`
4. The server uploads the image to `feedback-assets/` in your GitHub repo via the Contents API
5. The raw GitHub URL is embedded in the issue body as `![image](url)`

Images appear inline in the GitHub issue with no extra setup.

---

## Environment Variables Reference

| Variable | Required | Description |
|----------|----------|-------------|
| `GITHUB_TOKEN` | Yes | Personal Access Token with `repo` scope |
| `GITHUB_OWNER` | Yes | GitHub username or organization name |
| `GITHUB_REPO` | Yes | Repository name where issues will be created |

All variables are read server-side only — never exposed to the browser.

---

## Development

```bash
git clone https://github.com/sasasasa1124/github-feedback.git
cd github-feedback
npm install
npm run build   # outputs to dist/
npm run dev     # watch mode
```

---

## License

MIT
