# Privacy-by-Design Voice AI: Mandatory AI Disclosure, European Processing, and Granular Retention Controls

![Privacy-by-Design Voice AI: Mandatory AI Disclosure, European Processing, and Granular Retention Controls](header.png)

When businesses evaluate AI voice agents for customer support, appointment scheduling, or patient intake, conversational speed gets the demo—but **trust and privacy decide whether the system ever reaches production.**

Voice interactions carry unique risks compared to text chat. Callers speak naturally, share personal details off the cuff, and expect to know whether they are speaking with a human or an automated system. Meanwhile, security and privacy teams have to answer hard questions before signing off: *Where is the live audio processed? Can we disable transcript storage? How do we guarantee every caller receives an AI disclosure without relying on prompt instructions that might be forgotten or overwritten?*

At **Orbitali**, privacy controls aren't an afterthought bolted onto a legal page. They are enforced directly inside the real-time voice runtime. Here is how Orbitali helps teams build transparent, privacy-first voice agents from the ground up.

---

## 1. Mandatory, Fail-Closed AI Identity Disclosure

Relying on a system prompt like *"Always tell the caller you are an AI"* is fragile. Long instructions drift, greetings get edited by different team members, and an unexpected turn in the conversation can cause an agent to skip its opening notice.

In Orbitali, AI identity disclosure is owned and enforced by the runtime itself across **every inbound call, outbound call, and browser voice session**:

* **Delivered before anything else:** Every interaction begins with a short, localized sentence identifying the assistant as an AI before the configured greeting or any substantive agent activity takes place.
* **Approved templates with natural grammar:** You select an approved disclosure template for each agent—including templates that interpolate your agent's name—while the runtime automatically handles localization (such as US English, Spain Spanish, and US Spanish) and voice-aware grammar matching the selected voice profile.
* **Cannot be disabled or contradicted:** The disclosure cannot be left blank, replaced with arbitrary wording, or contradicted by your custom greeting text.
* **Fail-closed enforcement:** If the mandatory disclosure cannot be requested, generated, or delivered, the interaction fails closed rather than proceeding silently without notifying the caller.
* **Minimal delivery evidence, zero caller content:** To give compliance teams verifiable proof without creating a new data-privacy risk, Orbitali logs only minimal delivery metadata—template identifier and version, locale, channel, timestamp, and delivery status. Caller audio, transcripts, and phone numbers are never added to disclosure evidence.

Orbitali enforces this provider-side AI disclosure automatically, while keeping a clean boundary for your own legal obligations: any organization-specific wording—such as call-recording notices, privacy pointers, or sector-specific disclosures—can be configured separately to follow right after the mandatory sentence.

---

## 2. Explicit European Processing for Voice and Knowledge

For European organizations—and global companies serving European callers—knowing *where* real-time audio and knowledge embeddings are processed is non-negotiable.

Orbitali's production real-time voice sessions, reasoning, and document embeddings are configured explicitly for **European processing**. Rather than silently routing traffic outside the region if a configuration is missing or invalid, the runtime is built to **fail closed**, ensuring regional boundaries remain predictable in production.

---

## 3. Granular Retention and Zero-Transcript Mode

Not every voice workflow should retain the same operational artifacts. A SaaS support line might keep transcripts and tool logs for 30 days to debug edge cases, whereas a medical clinic, insurance desk, or financial workflow may require strict data minimization from day one.

Orbitali lets organizations configure retention independently across each data category:

* **Call metadata**
* **Conversation transcripts**
* **Tool invocation records**
* **Knowledge documents and chunks**
* **Model usage metrics**
* **Agent runtime logs**

When a workflow calls for maximum minimization, **you can disable transcript storage and tool-payload storage altogether.** Automated retention schedules enforce deletion windows across stored categories, and runtime logging automatically masks known PII and secrets so operational diagnostics don't leak sensitive details.

---

## 4. Clean Architectural Boundaries That Minimize Exposure

Runtime privacy controls work best when paired with an architecture that avoids unnecessary data duplication in the first place:

1. **Keep customer records in your own backend:** With Orbitali's webhook agents, your backend serves dynamic per-call context via `agent:assistant-request` and executes transactional actions via `agent:tool-call`, signed with HMAC-SHA256 (`x-orbitali-signature`). Your CRM, EHR, or booking database remains the sole system of record.
2. **Minimize tool payloads:** Configure your backend endpoints to return only the compact, structured JSON fields the voice agent actually needs to answer the caller. Never include credentials, access tokens, payment details, or surplus personal data in tool responses—anything returned to the model can be spoken aloud or logged.
3. **Use ephemeral tokens for browser voice:** When embedding an Orbitali voice agent directly inside a web application, never expose your long-lived API key to browser code. Instead, have your backend mint a short-lived session via `POST /public/v1/agents/{agent_id}/realtime-sessions` and pass only the ephemeral `websocketUrl`—which expires after 60 seconds—to the client.

---

## 5. A Practical Privacy Checklist Before Going Live

Before connecting a voice agent to a production phone number or web experience, run through five quick checks:

1. **Select the right disclosure template:** Pick an approved AI identity template in your agent's language and configure any required recording or privacy notice right after it.
2. **Set per-category retention deliberately:** Match retention periods for metadata, transcripts, tool payloads, and logs to your internal data-retention policy—and turn off transcript or tool-payload storage when not needed.
3. **Sign and validate every webhook:** Set a strong `serverSecret` on webhook agents and verify `x-orbitali-signature` over the raw request body before running any backend action.
4. **Audit tool inputs and outputs:** Strip unnecessary personal fields from dynamic prompts and tool JSON responses so only essential context enters the live voice session.
5. **Define human escalation and consent:** Ensure callers can reach a person when needed, and verify that any controlled outbound reminders or callbacks have clear consent and respect local calling hours.

---

## Trust Is a Runtime Feature

Customers don't mind speaking with a fast, helpful AI receptionist—as long as the experience is upfront, respectful of their data, and engineered with clear guardrails.

By combining **fail-closed AI identity disclosure, European voice processing, configurable retention down to zero transcript storage, and clean backend boundaries**, **Orbitali** lets product teams and enterprises deploy real-time voice AI with confidence.

*Building a privacy-first voice workflow? Explore Orbitali at [orbitali.ai](https://orbitali.ai) or reach out to our team at `info@orbitali.ai`.*
