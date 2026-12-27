# Voice Beyond the Phone Line: Embedding Real-Time AI Agents in Your Browser App with Ephemeral Sessions

![Voice Beyond the Phone Line: Embedding Real-Time AI Agents in Your Browser App with Ephemeral Sessions](header.png)

When teams think about AI voice agents, they usually picture a phone number ringing at a front desk or support line. Telephony remains essential—especially when callers reach out from the road or dial a published business number—but many customer interactions already begin inside your web application.

A user is logged into your SaaS dashboard, filling out a pre-visit clinic portal, or configuring an order in your checkout flow. Forcing them to grab their phone and dial a separate number breaks momentum. On the other hand, wiring up browser voice from scratch—managing audio streams, speech recognition, turn-taking, tool execution, and credential security in client-side JavaScript—can easily stall a product roadmap for months.

With **Orbitali's ephemeral realtime sessions**, you can embed the exact same real-time AI voice agent that answers your phone lines directly inside any web browser—with zero telephony setup, natural interruption handling, and strict server-side API key security.

---

## 1. One Voice Runtime Across Phone Calls and the Browser

Maintaining one conversational system for phone callers and a completely separate bot for web users guarantees drift. Prompts diverge, knowledge bases fall out of sync, and backend integrations get duplicated.

In Orbitali, **browser voice sessions run on the exact same real-time runtime as phone calls**. Whether an agent is configured as `static`, `http`, or `webhook`, it carries the same core capabilities into the browser:

* **Full-duplex audio and natural barge-in:** Users speak naturally through their microphone and can interrupt the agent mid-sentence without awkward delays or push-to-talk friction.
* **Shared persona, voice, and knowledge:** Your agent uses the same identity, instructions, curated voice profile, language settings, and uploaded knowledge documents (`.txt`, `.md`, or `.pdf` retrieved via `search_knowledge`).
* **Identical tool and webhook execution:** Custom `http` tools and `webhook` Server URL integrations (`agent:assistant-request` and `agent:tool-call` signed with HMAC-SHA256 via `x-orbitali-signature`) work seamlessly inside browser sessions.
* **Built-in AI disclosure and privacy guardrails:** Every browser voice session automatically delivers Orbitali's mandatory, fail-closed AI identity disclosure before the greeting or substantive agent activity, while honoring European processing and your organization's granular retention settings.

---

## 2. How Ephemeral Sessions Keep Your API Key Out of the Browser

The single most common security mistake when embedding AI services in a web frontend is shipping a long-lived API key in client-side JavaScript. Anyone who opens browser DevTools can extract that key and impersonate your account.

Orbitali prevents credential exposure with a clean, two-step **ephemeral session architecture**:

1. **Your backend authenticates the user and mints a session:** When an authorized user clicks *"Talk to Assistant"* in your web app, your browser frontend calls your own backend route. Your backend—never the browser—sends a server-side `POST` request to Orbitali using your Bearer API key (stored in a secret manager or environment variable):

```ts
// Example backend route (Node.js / TypeScript)
// Keeps ORBITALI_API_KEY strictly on the server
export async function createBrowserVoiceSession(agentId: string) {
  const response = await fetch(
    `https://api.orbitali.ai/public/v1/agents/${agentId}/realtime-sessions`,
    {
      method: "POST",
      headers: {
        Authorization: `Bearer ${process.env.ORBITALI_API_KEY}`,
      },
    },
  );

  if (!response.ok) {
    throw new Error(`Failed to create realtime session: ${response.status}`);
  }

  const data = (await response.json()) as { websocketUrl: string };
  return { websocketUrl: data.websocketUrl };
}
```

2. **The browser connects with a 60-second `websocketUrl`:** Orbitali returns a short-lived `websocketUrl` containing an ephemeral token that **expires after 60 seconds**. Your backend forwards only that `websocketUrl` to the browser, which opens a direct real-time WebSocket audio session with Orbitali.

Because the primary API key never leaves your server and the ephemeral URL expires in 60 seconds, a leaked client token cannot be used to reconfigure agents, inspect call histories, or mint future sessions.

---

## 3. Multi-Agent Specialist Handoffs Inside a Single Web Session

Browser voice isn't limited to simple single-prompt FAQ widgets. If your organization uses **Orbitali's Visual Workflow and agent handoffs** (available on Advanced and Enterprise plans), specialist handoffs work natively inside browser voice sessions too.

A user speaking with your in-app concierge can be handed off smoothly to a dedicated Billing, Scheduling, or Technical Support agent without dropping the WebSocket or forcing the user to reconnect:

* **Context carries across specialists:** The receiving agent receives a concise summary of the conversation so far along with recent transcript snippets.
* **Dedicated voices and scoped tools:** Each specialist keeps its own prompt, voice profile, knowledge base, and tightly scoped backend tools.
* **Bounded routing:** Up to eight handoffs (including return routes) are supported per session, with every transition visible on the call's handoff timeline.

---

## 4. Where In-App Browser Voice Delivers Immediate Value

Teams use Orbitali's browser realtime sessions wherever typing slows users down or a phone call feels unnecessary:

1. **Interactive SaaS Onboarding & Support Triage:** Guide new users through complex setup steps or diagnose configuration issues verbally right inside your product dashboard, backed by your live knowledge base and support-ticket tools.
2. **Pre-Visit Clinic and Service Intake:** Let patients or customers complete intake questionnaires, verify details, and book follow-up slots directly from a web portal without waiting on hold.
3. **Guided Quotes and Booking Flows:** Pair visual UI state in your web app with a conversational voice assistant that clarifies requirements and calls your backend booking endpoints in real time.
4. **Zero-Carrier Staging and Developer Testing:** Test prompts, dynamic greetings, webhook tools, and handoffs directly in a browser before assigning a Twilio or Telnyx phone number—even spinning up test sessions via `@orbitali/mcp` using the `create_realtime_session` tool during development.

---

## 5. Production Best Practices for Browser Voice

Before launching a browser voice button to customers, follow four straightforward engineering habits:

1. **Gate session creation behind your own auth:** Only mint a realtime session after your backend verifies the current user's session, role, or rate limit.
2. **Mint on demand, right when the user starts speaking:** Because the returned `websocketUrl` expires after 60 seconds, request it when the user initiates a voice session rather than pre-fetching it on page load.
3. **Keep webhook responses lean and verified:** For `webhook` agents, verify `x-orbitali-signature` over the raw request body and return only the compact JSON fields the voice agent needs to speak or act on.
4. **Align retention settings with your workflow:** Configure independent retention windows for call metadata, transcripts, tool invocation logs, and runtime logs—or disable transcript and tool-payload storage entirely for sensitive workflows.

---

## Bring Real-Time Voice Wherever Your Users Already Are

Great voice experiences shouldn't be trapped behind a dial tone. When the same low-latency, privacy-first agent runtime powers both your phone lines and your web application, customers get instant help through whichever channel fits the moment—and your engineering team maintains one clean architecture.

With **ephemeral realtime sessions, server-side key isolation, unified webhook tools, and seamless specialist handoffs**, **Orbitali** makes real-time browser voice production-ready in a single API endpoint.

*Ready to add real-time voice to your web application? Explore Orbitali at [orbitali.ai](https://orbitali.ai) or reach out to our team at `info@orbitali.ai`.*
