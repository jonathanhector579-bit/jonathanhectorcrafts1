# Product Requirements Document: Nexon (AI Assistant)

## 1. Project Identity
- **Name:** Nexon
- **Type:** Standalone AI-powered chat interface.
- **Objective:** Provide a premium, distraction-free, "Claude-like" experience for reasoning, code generation, and data analysis.

## 2. Technical Stack & Environment
- **Framework:** Next.js 15+ (App Router).
- **Styling:** Tailwind CSS + shadcn/ui.
- **AI Engine:** Anthropic Claude 3.5 Sonnet (via Vercel AI SDK).
- **Database:** Supabase (PostgreSQL).
- **Hosting:** Cloudflare Pages (or Railway).
- **Dev Environment:** GitHub Codespaces.

## 3. Core Functional Requirements
1. **Streaming Interface:** Real-time text generation with markdown and code-block support.
2. **Context Persistence:**
   - Every chat thread must be saved to the Supabase `chats` table.
   - Use JSONB to store the full `messages` array for history reconstruction.
3. **Multi-Thread Support:** UI must allow users to view, rename, and delete previous chat sessions.
4. **Mobile-First UX:** Design must be responsive, touch-friendly, and optimized for mobile browsers.

## 4. API & Integration Specs
- **Route:** `app/api/chat/route.ts`
- **Logic:** 
  - Server-side only (API keys hidden in environment variables).
  - Use `streamText` from `ai` SDK.
  - Inject custom System Prompts based on user selection.
- **Environment Variables:** `ANTHROPIC_API_KEY`, `NEXT_PUBLIC_SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`.

## 5. Success Metrics
- **Performance:** Time to first token < 1.5s.
- **Reliability:** 100% message history persistence across reloads.
- **Design:** Clean, minimalist UI (dark mode preferred).

## 6. Implementation Guidelines (Instructions for Copilot)
- **Always follow the App Router structure.**
- **Use TypeScript for all components.**
- **Ensure Shadcn/UI components are used for the chat window, input field, and sidebar.**
- **Keep the codebase modular:** separate UI components from business logic.
- **Prioritize security:** Never expose API keys on the client-side.
