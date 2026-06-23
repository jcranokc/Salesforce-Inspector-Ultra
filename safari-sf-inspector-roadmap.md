# Salesforce Inspector for Safari: Build Roadmap

Base: **Salesforce Inspector Reloaded** (tprouvot), already Manifest v3 and already Firefox-compatible.
Add: three **Inspector Advanced** (dufoli) features: SOQL editor, flamechart Apex log viewer + Apex runner, flow analysis.
Targets: **macOS Safari first**, then **iOS/iPadOS** as a separate phase.

> Why this is more tractable than a Chrome-only port: Reloaded already supports Firefox, so it uses the WebExtensions `browser` API conventions rather than Chrome-only `chrome.*` calls. That puts it meaningfully closer to Safari-ready out of the gate.

---

## Licensing housekeeping (do once)

- Inspector Advanced is MIT. Confirm Reloaded's `LICENSE` file before publishing (it descends from Søren Krabbe's open-source original, expected MIT).
- This is a derivative work. Keep the upstream license text and attribution notices intact, and ship under a distinct name, icon, and bundle identifier.
- If you publish to the App Store, keep a NOTICE/attribution section crediting Krabbe, Prouvot (Reloaded), and Dufour (Advanced).

---

## Phase 0: The spike (gate before anything else)

The entire project depends on one question: can Safari read the Salesforce session and authenticate an API call? Answer this before investing in the full port.

```bash
# 1. Clone the base
git clone https://github.com/tprouvot/Salesforce-Inspector-reloaded.git
cd Salesforce-Inspector-reloaded

# 2. Convert the extension (macOS-only for the spike)
xcrun safari-web-extension-converter ./addon \
  --project-location ../SafariSpike \
  --app-name "SF Inspector" \
  --bundle-identifier com.YOURNAME.sfinspector \
  --macos-only \
  --no-open

# 3. Open in Xcode, build, and run the host app
open ../SafariSpike/*.xcodeproj
```

In Safari after running the app once:
- Safari > Settings > Extensions: enable the extension.
- Safari > Develop menu: **Allow Unsigned Extensions** (resets each session; needed for local dev without signing).
- Grant the extension access to your Salesforce domains when prompted.

### Pass/fail test

Drop this into the background service worker (or a temporary test page) and run it against a dev org you are logged into. Replace the host with your org's My Domain host.

```js
const HOST = "yourorg.my.salesforce.com";
const API = "v62.0";

(async () => {
  // Step 1: can Safari read the HttpOnly session cookie?
  const cookie = await browser.cookies.get({
    url: `https://${HOST}`,
    name: "sid",
  });
  console.log("sid read:", !!cookie, cookie && cookie.value.slice(0, 8) + "...");
  if (!cookie) return console.error("FAIL: cannot read sid cookie");

  // Step 2: does the session authenticate a REST call?
  const res = await fetch(
    `https://${HOST}/services/data/${API}/query?q=${encodeURIComponent(
      "SELECT Id FROM Account LIMIT 1"
    )}`,
    { headers: { Authorization: `Bearer ${cookie.value}` } }
  );
  console.log("query status:", res.status); // 200 = PASS
  console.log(await res.json());
})();
```

- **200 response = green light.** Proceed to Phase 1.
- **Cookie reads but query fails (401/403):** likely host-permission or CORS scoping. Fixable, keep going.
- **Cookie does not read at all:** Safari is blocking HttpOnly cookie access. This is the existential risk. On macOS, debug permissions first. On iOS this is the expected failure mode, where you fall back to OAuth (see Phase 4).

The converter also prints a list of incompatible or unsupported APIs at the end of step 2. Save that output. It is your Phase 1 fix list.

---

## Phase 1: Core surfaces on macOS Safari

- [ ] Clear every item the converter flagged (watch especially for `declarativeNetRequest` usage and service-worker lifecycle differences).
- [ ] Verify popup loads and renders (SLDS styling intact).
- [ ] Verify **Show All Data** on a record.
- [ ] Verify **Data Export** (SOQL query + results table).
- [ ] Verify **Data Import**.
- [ ] Confirm host permissions cover all SF domains you use: `*.my.salesforce.com`, `*.lightning.force.com`, `*.salesforce-setup.com`, `*.visualforce.com`, and sandbox variants.

---

## Phase 2: Port the three Advanced features

### Technique: diff against the common ancestor

Do not eyeball Advanced vs Reloaded. Both forked from Krabbe's original, so isolate Advanced's additions cleanly:

```bash
# In a scratch clone of Advanced
git clone https://github.com/dufoli/Salesforce-Inspector-Advanced.git
cd Salesforce-Inspector-Advanced
git remote add upstream https://github.com/sorenkrabbe/Chrome-Salesforce-inspector.git
git fetch upstream
git merge-base HEAD upstream/master   # find the common ancestor commit
git diff <ancestor-sha>..HEAD -- addon/   # exactly what Advanced added/changed
```

That diff is your shopping list. Cherry-pick the relevant deltas onto the Reloaded base.

### Feature map (confirm via the diff)

- [ ] **SOQL editor** (syntax highlighting + inplace suggestions). The Data Export editor component plus its autocomplete/suggestion logic. Most self-contained, lowest risk. Start here.
- [ ] **Flamechart Apex log viewer + Apex runner.** Advanced rewrote the log parser and adopted flame-chart-js (MIT). Lift the parser, the flamechart renderer, and the separate Apex runner page. Medium effort, mostly isolated. Add flame-chart-js as a vendored dependency with its license.
- [ ] **Flow analysis** (DML-in-loop, DML-before-callout, where-used). Static flow-metadata parsing. Most logic-heavy but most isolated from extension plumbing.

---

## Phase 3: Ship macOS

- [ ] Replace the unsigned-dev workflow with a real signing identity.
- [ ] Apple Developer Program enrollment ($99/yr) if not already active.
- [ ] App icon, host-app UI, privacy/permissions copy (the extension reads cookies and calls the SF API on the user's behalf, no third-party data egress, mirror Reloaded's privacy language).
- [ ] App Store Connect listing + review submission, or notarized direct distribution.

---

## Phase 4: iOS/iPadOS (separate, lowered expectations)

Two structural problems on iOS:

1. **Auth.** The HttpOnly cookie-reuse trick is exactly what iOS Safari restricts hardest. Plan to use the **OAuth connected-app flow** (the same path Reloaded already supports for API Access Control orgs) instead of session reuse. Build this as an alternate auth provider, not a rewrite.
2. **UX.** Full-page tools (Data Export, REST Explorer) and CSV/Excel downloads are cramped or limited on iPhone. The flamechart viewer wants real estate. iPadOS is far more usable than iPhone.

Suggested approach:
- [ ] Re-run the converter without `--macos-only` (default targets both, or use `--ios-only` for a dedicated target).
- [ ] Wire the OAuth auth path; treat cookie reuse as macOS-only.
- [ ] Trim the iOS feature set to what is usable on a touch screen. Consider gating the flamechart viewer to iPad.

---

## Open risks to track

- HttpOnly cookie access on iOS Safari (Phase 0 / Phase 4). Highest uncertainty.
- CORS / host-permission scoping for arbitrary SF instance hosts.
- Service-worker (MV3 background) lifecycle differences in Safari.
- App Store review treatment of a developer-tool extension that reads session cookies. Have the privacy rationale documented.

---

## Suggested build order

Phase 0 spike → SOQL editor (easiest Advanced win, proves the porting loop) → core surface hardening → flamechart + Apex runner → flow analysis → macOS ship → iOS/iPadOS with OAuth.
