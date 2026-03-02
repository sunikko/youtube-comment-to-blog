Title: YouTube Comments → Naver Blog Auto Posting

Version: 0.1 (Planning)

Owners: Product + Engineering

Status: Draft

Summary
- Build a browser-based tool that takes a YouTube video URL, collects comments, summarizes them with OpenAI (GPT-4 family), formats a blog-ready post, and automates Naver Blog login and publishing via Playwright automation.
- Primary target content: EBS “Great Lectures” series videos, but solution must be reusable for any YouTube video ID.

Goals
- Collect comments for a given YouTube video.
- Summarize with GPT into structured sections: Title, Lecture Summary, Viewer Reactions Summary, Personal Take, Links, Hashtags.
- Apply a consistent blog template and tone.
- Automate Naver Blog login and posting reliably with fallbacks.
- Provide a minimal UI to run end-to-end and display logs.

Non-Goals
- No server-side backend or persistent database in phase 1.
- No advanced analytics or scheduling in phase 1.

User Story
1. User opens the web UI and pastes a YouTube video URL.
2. User clicks “Generate Blog Post”.
3. System fetches comments (API preferred; DOM scraping as fallback when quota/permission blocks).
4. System chunks comments if needed and sends to GPT with predefined style rules.
5. System renders a full blog post using a template.
6. System performs Naver Blog login and publishing through Playwright automation.
7. UI shows success message and links to the published post (or displays the final content for manual copy-paste when automation is blocked).

Key Constraints and Assumptions
- Privacy/Security: No secrets committed. Secrets live in .env only.
- Reliability: DOM crawling must handle dynamic loading, pagination, and consent banners.
- Rate Limits: When hitting OpenAI token limits, chunk comments and summarize hierarchically.
- Idempotency: Automation provides a dry-run mode that stops before final “Publish” for testing.

System Architecture
- Client-only app with automation scripts run via Cursor/Playwright environment.
- Modules:
  - crawler.js: YouTube comment retrieval (YouTube Data API v3 if available; DOM fallback with scrolling/pagination).
  - gptSummary.js: OpenAI API calls with configurable model, temperature, max tokens, and system prompt sourced from cursor-rules.json and .env.
  - formatTemplate.js: Converts GPT output into a strict blog post template.
  - blogPost.js: Playwright automation to log in to Naver and publish; supports dry-run and full-run.
  - public/index.html: Minimal UI with input, run button, and log area.
  - cursor-rules.json: Central rules for tone, length, hashtags, and section ordering.

File Structure
- public/
  - index.html
- src/
  - crawler.js
  - gptSummary.js
  - formatTemplate.js
  - blogPost.js
- .env (local only; not committed)
- cursor-rules.json
- prd/
  - comment_to_blog_PRD.md

Environment Variables (.env)
- OPENAI_API_KEY
- OPENAI_MODEL (e.g., gpt-4o-mini or gpt-4.1)
- OPENAI_TEMPERATURE (e.g., 0.3)
- OPENAI_MAX_TOKENS (e.g., 1200)
- YOUTUBE_API_KEY (optional; enables API mode)
- NAVER_ID, NAVER_PASSWORD (used only by automation; never logged)
- POST_DRY_RUN (true/false)

UI Requirements (public/index.html)
- Inputs: YouTube video URL.
- Controls: “Generate Blog Post”, checkbox “Dry Run”.
- Outputs: Status/log console area; preview of final blog content; link to open Naver Blog after publish or manual copy.
- No build tool required for phase 1; plain HTML + vanilla JS with module scripts.

crawler.js Requirements
- Input: YouTube video URL string.
- Output: Array of comment objects {author, text, likeCount, publishedAt}.
- Preferred: Use YouTube Data API (commentThreads.list) when YOUTUBE_API_KEY is present.
- Fallback: DOM-based extraction using Puppeteer/Playwright with:
  - Consent dialog handling.
  - Infinite scroll until either threshold or timeout.
  - Robust selectors for comments and replies.
- Config:
  - maxComments (default 200)
  - scrollTimeoutMs (default 15000)
  - mode: "api" | "dom" | "auto"
- Error Handling:
  - If API quota exhausted → fallback to DOM.
  - If DOM blocked (e.g., captcha) → degrade to “manual copy” mode with instructions.

gptSummary.js Requirements
- Input: comments array, optional video metadata (title, channel, date).
- Output: Structured object with sections:
  - title
  - lectureSummary
  - viewerReactions
  - personalTake
  - links
  - hashtags (5–12, camel-case or snake-case normalized)
- Behavior:
  - Chunks comments when token estimate exceeds OPENAI_MAX_TOKENS; performs map-reduce:
    1) Summarize chunks.
    2) Merge into a consolidated summary.
  - Reads style and wording constraints from cursor-rules.json and injects them into system/user prompts.
- Configurable Parameters:
  - Model, temperature, max tokens from .env.
  - Deterministic mode for tests (temperature → 0).

formatTemplate.js Requirements
- Input: Structured object from gptSummary.js.
- Output: Final blog post string in sections:
  - Title
  - Lecture Summary
  - Viewer Reactions Summary
  - Personal Take
  - Video Link
  - Hashtags
- Validation:
  - Ensures all sections exist and are non-empty.
  - Normalizes whitespace, ensures hashtags prefixed with # and spaced consistently.

blogPost.js Requirements
- Input: Final blog post string and options {dryRun:boolean}.
- Behavior:
  - Launches Playwright.
  - Navigates to Naver, logs in using NAVER_ID/PASSWORD from .env with secure input.
  - Navigates to blog editor, fills title/body, attaches hashtags if editor supports tagging.
  - Publishes if dryRun is false; otherwise stops at the preview step.
  - Waits for confirmation and captures URL of the post.
- Resilience:
  - Explicit waits for selectors; retries on transient failures.
  - Human-like delays and typing to avoid automation blocks.
  - If automation blocked, outputs the content and clear manual posting instructions.

cursor-rules.json Requirements
- Defines tone, length, section order, and hashtag policy.
- Example policy:
  - Tone: concise, informative, review-style, non-overhyped.
  - Length: Title ≤ 70 chars; Lecture Summary 2–4 paragraphs, Reactions 3–6 bullets, Personal Take 1–2 paragraphs.
  - Hashtags: 8–12, consistent casing, no spaces.

Error Handling and Logging
- All modules return Result objects {ok:boolean, data?:T, error?:string}.
- UI displays status steps and failures with actionable hints.
- Sensitive values never printed to console.

Testing Strategy
- Unit tests:
  - formatTemplate.js with sample inputs.
  - gptSummary.js chunking and merge logic using mocked OpenAI.
  - crawler.js parsing helpers with saved HTML fixtures.
- Integration tests:
  - End-to-end dry-run from URL → preview content.
  - Playwright test that reaches the editor but stops before publish.
- Test tooling:
  - Jest (unit)
  - Playwright Test (e2e)
  - NPM scripts: test, test:e2e

Security
- .env is required locally; .gitignore excludes .env.
- No secrets logged or embedded in HTML.
- Automation uses environment injection, not hardcoded credentials.

Performance and Limits
- Cap collected comments (default 200), configurable in UI.
- Chunk summaries to respect token limits and latency.

Release Plan
- Milestone 1: Planning (this document).
- Milestone 2: UI skeleton and logging console.
- Milestone 3: Crawler (API + DOM fallback).
- Milestone 4: GPT summarization and templating.
- Milestone 5: Naver automation (dry-run).
- Milestone 6: Naver automation (publish).
- Milestone 7: Tests and polish.

Acceptance Criteria
- Given a YouTube URL, the app produces a well-structured blog post preview in the UI.
- With valid Naver credentials and dryRun=false, the post publishes and returns a public URL.
- All secrets remain in .env and are never logged.
- cursor-rules.json governs tone and structure across runs.

Open Questions
- Naver editor variations by account (classic vs new editor); selectors may differ.
- CAPTCHA or MFA handling—document manual fallback when present.

Appendix A: Prompt Skeleton (High-Level)
- System: Apply cursor-rules.json tone, sectioning, and hashtag policy.
- User: “Summarize the following comments…” + clear section headers and constraints.

