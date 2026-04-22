# TODOS

## TODO-001: GET /api/status endpoint

**What:** Add `GET /api/status` to Bridge Server returning `{activeCalls: number, callSids: string[]}`.

**Why:** Required for safe deployment workflow. Fly.io process restart = active call dropped. Before running `fly deploy`, check this endpoint to verify no active calls. Without it, you're guessing.

**Pros:** 5 lines of code. Makes the deploy-safety check scriptable (`curl /api/status | jq '.activeCalls == 0'`). Clear operational signal.

**Cons:** Exposes live call metadata over HTTP — add basic auth if the Bridge Server is ever publicly routable beyond Twilio webhooks.

**Context:** Bridge Server in-memory `sessions` Map already has all active callSids. This endpoint just reads it. Zero new state.

**Depends on / blocked by:** Bridge Server basic structure (Step 1 of implementation).

---

## TODO-002: Explicit `beforeunload` cleanup on /session page

**What:** On the Vercel screen-share page, send `DELETE /api/session/:token` when the browser tab is closed or navigated away.

**Why:** Currently, if the senior closes the tab, the token stays valid for up to 10 minutes (the TTL). The 15-second screenshot timeout watchdog handles this implicitly (no POST in 15s → AI says "I lost your screen"). Explicit cleanup is faster and cleaner.

**Pros:** Token is immediately invalidated on tab close. Cleaner resource hygiene. Prevents a stale token from being reused if someone copies the URL.

**Cons:** `beforeunload` is unreliable on iOS and in some mobile browsers — fires inconsistently. The watchdog fallback is more reliable; this is additive polish.

**Context:** Add to the `useEffect` cleanup in the `/session/[token]` Next.js page. Use `navigator.sendBeacon` (works even as the page is unloading) rather than `fetch`.

**Depends on / blocked by:** `/session/[token]` page implementation (Step 4).

---

## TODO-003: Vision content validation (blank/black frame skip)

**What:** Before calling GPT-4o Vision, check if the captured screenshot is a blank or mostly-black frame (e.g., senior selected a minimized window or their desktop wallpaper).

**Why:** If the senior selects the wrong window in the `getDisplayMedia` picker, Vision gets called every 5 seconds on an irrelevant frame and describes it confidently. The senior hears the AI describe their wallpaper and is confused. A simple brightness check can skip obviously-invalid frames.

**Pros:** Cuts Vision costs for invalid frames. Prevents confusing AI narration. Simple to implement (canvas mean pixel value check).

**Cons:** Adds a heuristic that might skip a legitimately dark screen (e.g., a video paused on a black frame). Keep the threshold conservative (skip only if >95% of pixels are near-black or near-white).

**Context:** Run on the Vercel page before POSTing, or on the Bridge Server after receiving the screenshot. Vercel-side is preferable — fail fast, save the POST bandwidth.

```javascript
// Vercel page: quick blank-frame check
function isBlankFrame(canvas: HTMLCanvasElement): boolean {
  const ctx = canvas.getContext('2d')!;
  const data = ctx.getImageData(0, 0, canvas.width, canvas.height).data;
  let sum = 0;
  for (let i = 0; i < data.length; i += 4) {
    sum += (data[i] + data[i+1] + data[i+2]) / 3;
  }
  const avg = sum / (data.length / 4);
  return avg < 10 || avg > 245; // near-black or near-white
}
```

**Depends on / blocked by:** Vercel screen-share page (Step 4) + screenshot capture loop.

---

## TODO-004: Redis-backed sessionStore (outside voice gap)

**What:** Implement `sessionStore` module with Redis backend (Upstash free tier) instead of in-memory Maps. On Realtime API reconnect, rehydrate session state (conversationLog, token mappings) from Redis.

**Why:** Fly.io can restart the Bridge Server process at any time — OOM kill, health-check failure, infrastructure migration. When that happens, all in-memory session state is wiped. Active calls lose their WebSocket handles and conversation log with no recovery path. The Realtime reconnect logic fires into a blank session, negating the conversationLog injection that was added as a critical fix.

**Pros:** Survives any unplanned process restart. Reconnect rehydrates cleanly. Zero infra cost (Upstash free tier: 10k requests/day, 256MB). `sessionStore` abstraction already planned — this is completing the design, not adding scope.

**Cons:** One additional external dependency. Adds ~20 lines to `sessionStore` implementation. Requires `UPSTASH_REDIS_REST_URL` and `UPSTASH_REDIS_REST_TOKEN` env vars on Fly.io.

**Context:** Use `@upstash/redis` HTTP client (not `ioredis`) — works with Upstash's serverless Redis over HTTPS, no persistent TCP connection needed. Store session as JSON with 35-minute TTL (matches call + buffer). Token entries get 10-minute TTL matching existing logic.

```typescript
// sessionStore.ts
import { Redis } from '@upstash/redis';
const redis = new Redis({ url: process.env.UPSTASH_REDIS_REST_URL!, token: process.env.UPSTASH_REDIS_REST_TOKEN! });

export const sessionStore = {
  get: (callSid: string) => redis.get<Session>(`session:${callSid}`),
  set: (callSid: string, data: Session) => redis.set(`session:${callSid}`, data, { ex: 2100 }),
  delete: (callSid: string) => redis.del(`session:${callSid}`),
};
```

**Depends on / blocked by:** Bridge Server basic structure (Step 1). Upstash account + env vars.

---

## TODO-005: Pre-deploy active-call guard script

**What:** Add a `predeploy` script to `package.json` that calls `GET /api/status` and exits non-zero if `activeCalls > 0`, blocking `npm run deploy` (which wraps `fly deploy`).

**Why:** `fly deploy` restarts the Bridge Server process. An active call at deploy time = dropped call. Manual "remember to check" doesn't work — you will eventually forget.

**Pros:** Zero-friction safety. Can't accidentally deploy mid-call. Scriptable in CI if needed.

**Cons:** Requires `BRIDGE_URL` env var set locally. Doesn't block `fly deploy` run directly (only blocks via npm script).

**Context:**
```json
"scripts": {
  "deploy": "fly deploy",
  "predeploy": "node -e \"const https=require('https');https.get(process.env.BRIDGE_URL+'/api/status',r=>{let d='';r.on('data',c=>d+=c);r.on('end',()=>{const s=JSON.parse(d);if(s.activeCalls>0){console.error('BLOCKED: '+s.activeCalls+' active call(s). Wait for calls to end before deploying.');process.exit(1)}else{console.log('OK: no active calls.')}})}).on('error',e=>{console.error('Could not reach Bridge Server:',e.message);process.exit(1)})\""
}
```

**Depends on / blocked by:** TODO-001 (GET /api/status endpoint).
