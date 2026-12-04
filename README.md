# Survey Agent

A local dashboard focused on explicitly authorized **Swagbucks** survey work. It keeps browser logins and
answer history on your computer, can use your eligible ChatGPT plan for
supported answers, and sends **ntfy phone alerts** when you need to intervene.
No paid API fallback, CAPTCHA solving, authentication bypass, or concealment.

The app now defaults to autonomous Swagbucks in installed Google Chrome. Use **Open Chrome for ChatGPT login** and **Open Chrome for Swagbucks login** for normal, manual sign-in; quit those separate Chrome instances, then open ordinary ChatGPT and Start. Supported answers are used automatically; if personal information is missing or a question remains uncertain, an ntfy link lets you answer from your phone and the laptop continues. The survey waits instead of being skipped. Set up the private Tailscale reply connection in the guide below. See the guide below for the Google sign-in error and complete steps.

For continuous Swagbucks operation and the current unmerged branch, follow the [exact installation and setup guide](docs/swagbucks-setup.md).

## What you can verify locally

**Try local practice** in the dashboard opens the bundled mock form. You can test the review
screen there without signing in to ChatGPT, connecting phone alerts, or visiting an external
survey. Start with a fresh local data folder if you want to keep practice settings separate
from existing sessions.

The practice run and the automated tests use local fixtures. A passing practice run does not
verify eligibility for rewards, an external provider's permission, or compatibility with live
survey pages. Do not use automation on third-party surveys without explicit provider permission.
No paid-survey submission or payout is part of the project's local acceptance checks.

## 1. Download and launch the latest version

Use the updated **main** branch after the merge. An older downloaded ZIP will not
update itself.

1. Install **Node.js 24 or later** using the installer for your computer from
   [nodejs.org](https://nodejs.org/en/download). Reopen Terminal/PowerShell afterward.
2. Open [the repository](https://github.com/rehanjafar/survey-agent), select **main**,
   click the green **Code** button, then **Download ZIP**. Extract the ZIP completely.
3. Keep the extracted folder in a normal local folder. Do not open `public/index.html`
   directly: the dashboard needs its local server.
4. Launch from the extracted folder:
   - **Windows:** double-click `Start-Windows.cmd`.
   - **Mac:** double-click `Start-macOS.command`. If macOS will not run it, use Terminal
     as shown below instead; no system security settings need to be disabled.

For a fresh Mac download extracted to `Downloads/survey-agent-main`, open Terminal
and paste these two lines:

```sh
cd "$HOME/Downloads/survey-agent-main"
node scripts/launch.mjs
```

On Windows, open the extracted folder in File Explorer, type `powershell` in its
address bar, press Enter, then run `node scripts/launch.mjs` if the launcher did not
open. If your folder has another name/location, open a terminal there instead.

The launcher installs the locked dependencies, downloads its own Chromium browser,
builds the app, and opens **http://127.0.0.1:4317**. Allow several minutes on first
launch. You do not need to install Git, pnpm, Corepack, or Chrome separately for the
dashboard. Internet is required for installation. Keep the terminal window open
while using the agent; use **Stop** in the dashboard before closing it.

**Already downloaded an older version?** Stop its run and close its launcher first.
Download/extract the new main ZIP into a new folder and launch it. Default dashboard
settings, history, and Eureka login are kept outside the source folder and
reused. Swagbucks, Prolific, and Branded each receive a separate saved browser profile. Do not
run the old and new copies simultaneously. If you previously set a custom
`SURVEY_AGENT_DATA_DIR`, use the same absolute folder to retain that data.

## 2. Set up ntfy on your phone — once

You have not set this up merely by generating a topic on the computer. Your phone
must subscribe, and you must verify delivery.

1. Install **ntfy** from the [iPhone App Store](https://apps.apple.com/us/app/ntfy/id1625396347)
   or [Google Play](https://play.google.com/store/apps/details?id=io.heckel.ntfy).
   Open it and allow notifications.
2. In Survey Agent, open **Connections & setup** and click **Set up phone alerts**.
3. The dashboard displays two values:
   - **Server:** `https://ntfy.sh`
   - **Topic:** `survey-agent-` followed by random letters and numbers.
4. In the phone app, tap **+** / **Subscribe to topic**. Keep the server as `ntfy.sh`
   (or enter `https://ntfy.sh` if asked). In the **topic name** field enter **only**
   the displayed `survey-agent-…` text, not the full URL. Copy it through your own
   private notes/message to yourself if typing it is inconvenient. Subscribe.
5. Back in the dashboard, click **Send test alert**. Your phone should receive
   **Survey Agent test alert**. Only after you see it, click **I received it**.

The dashboard now says **Phone delivery confirmed**. It reuses the same topic on
future launches. No SMS service or account is required for this default public ntfy
setup. Treat the random topic as private: anyone who knows it may subscribe or
publish to it. Messages contain a review reason and hostname, not survey answers,
credentials, or complete survey URLs. [Official ntfy phone guide](https://docs.ntfy.sh/subscribe/phone/).

**No test alert?** Check the server/topic spelling, phone notification permissions,
and Focus/Do Not Disturb. Open the topic in ntfy to see whether a message arrived.
On Android, ntfy's instant-delivery option can help with delayed background alerts.
Do not confirm delivery until an actual notification reaches your phone.

An alert does **not** solve a CAPTCHA remotely. In continuous Swagbucks mode, solve a survey CAPTCHA in the survey browser; the agent rechecks and resumes automatically. Login and ChatGPT-window verification still require **Resume** after resolution. Failed delivery leaves the run stopped for local review.

## 3. Connect ChatGPT and choose your platform

**Use ordinary ChatGPT chats (no API key or OAuth model setup):**

1. In **Connections & setup**, click **Open ordinary ChatGPT**. Sign in manually
   in the separate browser window once. Choose a normal ChatGPT chat, not Work.
2. Select **Automatic — ordinary ChatGPT chat** under Answering mode and **Save settings**.
   This mode does not need the ChatGPT-plan model field. Confirm phone-alert delivery
   using section 2 before starting.
3. The agent sends the active question to the normal conversation selected in that
   window and reuses it. It asks ChatGPT to use only context actually available there.
   Add any missing personal context directly in that chat. No local facts setup is needed.
4. After restarting the app, its saved ChatGPT browser session is reopened when
   needed. Finish any login/CAPTCHA yourself. An unsent draft is preserved, and a
   timed-out message is never automatically resent.

Questions are shared with the selected chat; normal ChatGPT data controls, history,
and usage limits apply. Replies must match the request ID and supported answer format.

**Alternatively, use the existing ChatGPT-plan connection:**

In **Connections & setup**:

1. Click **Connect ChatGPT**. Complete the sign-in/authorization in the browser.
   If no tab opens, use the sign-in link displayed in the dashboard.
2. Wait for **Connected**. On a later launch, **Refresh available models** checks your
   saved connection. Choose a model from the available model list, then click
   **Test ChatGPT**. It sends one small arithmetic question using your plan allowance.
   Wait for **Verified: ChatGPT returned an automatic answer**. This checks the full
   request/response path rather than assuming that a saved login means inference works.
3. Select **Automatic — ChatGPT plan** as the answering mode. This uses eligible
   ChatGPT plan access, not browser copy/paste or an API key. Plan limits and any
   credits you enable in ChatGPT still apply; it is not a promise of unlimited/free
   inference. If access is unavailable, the app stops rather than enabling paid API
   billing. **Manual review** remains an optional mode.
   **ChatGPT-plan sign-in does not provide access to ChatGPT conversations or other
   account context.** See [OpenAI documentation](https://developers.openai.com/siwc/token-sharing-open-source).
   Use ordinary-chat mode for context available in a selected ChatGPT conversation.
   **For either ChatGPT mode, choose your platform:**

4. Choose **Swagbucks**, **Prolific**, **Branded Surveys**, or **Eureka**. This fills in the starting
   address and base domain. Leave **Allow the built-in survey-provider catalog** on
   for authorized third-party handoffs. It adds a bounded list of survey hosts and
   their subdomains, including Qualtrics, Cint/Samplicio, Dynata, Gorilla, Pavlovia,
   Alchemer, Decipher, Typeform and others. Existing panel settings receive this
   default on upgrade. Disable it if your authorization only covers your explicit
   domain list. Generic mode always uses only your explicit list.
   Put identity-provider hosts in **Login-only domains** so the agent
   can reach them without treating them as surveys. Do not paste a URL into a domain
   field; use a hostname such as `study.example.org` or an explicit `*.example.org` rule.
5. For Prolific, choose USD or GBP. For Branded, the minimum advertised hourly reward
   is **points per hour**, not dollars. Set the maximum study duration if desired.
   For Swagbucks, the minimum is **SB per hour**. These filters apply to
   Swagbucks/Prolific/Branded; Eureka has its own ranking selector.
6. Keep the browser visible for initial login. Enable **Automatically submit completed
   surveys** only if you want supported final Submit/Finish controls to run without
   another confirmation. Click **Save settings**.

Unknown destinations stop for review without automatically skipping the survey. The dashboard can explicitly approve a blocked
GET destination for the current run; it never silently trusts a redirect or replays
a blocked form submission. After stopping, add a recurring authorized provider to
settings for future runs. Login-only hosts remain separate from answerable hosts.

If using ChatGPT-plan mode, you can also enable **Ask my dedicated ordinary ChatGPT
chat before alerting me** and save settings. Low-confidence answers and provider failures then get one ordinary-chat attempt before a phone
alert. Practice mode never sends questions to either ChatGPT integration.

### Swagbucks setup

New installations default to **Swagbucks** and `https://www.swagbucks.com/surveys`.
Older defaults upgrade once to the Swagbucks workflow. Later explicitly saved preferences remain intact.
Use **Displayed reward per minute** to prioritize SB per minute, set a minimum
**SB/hour** and maximum survey duration, then save settings. For example, 80 SB in
5 minutes is 960 SB/hour advertised. This is a ranking estimate, not credited income.

The adapter reads visible SB amounts and durations from supported survey cards or
rows, supports comma-separated SB rewards, ignores displayed hourly rates when
reading total reward, and excludes ambiguous rewards and shopping/game offers.
A stable survey ID prevents repeating an attempted card within a run even if its
link changes. Returning to the offer list resets the prior survey's answer memory.
In continuous mode, completion, explicit screen-outs, and full surveys return to the list; no eligible offers cause a timed wait and refresh. Outside continuous mode, these outcomes stop with a specific message. Unfamiliar visible SB cards can be interpreted through ChatGPT, with observed-number checks and the same eligibility filters. Supported provider redirects, popup
windows, and nested question frames use the existing browser flow.

Check credited rewards in Swagbucks Activity. The application does not equate a
screen-out, advertised reward, or completion page with paid SB. Swagbucks' public
[reward guidance](https://help.swagbucks.com/hc/en-us/articles/205642094-In-what-cases-will-I-NOT-receive-SB-for-doing-surveys)
explains reasons responses may not receive credit. No live signed-in Swagbucks
layout has been validated; tests use local representative layouts.

All ChatGPT prompt paths start with:

> Select the correct answer. If there is no correct answer or not enough context, select the most appropriate answer. You must select at least one answer.

Responses still use the structured answer format and confidence validation. The
preface improves guidance; it cannot guarantee model output or supply missing
personal context. ChatGPT-plan requests use the supported `instructions` field
rather than a system-role input, following the
[Sign in with ChatGPT request requirements](https://developers.openai.com/siwc/token-sharing-open-source/preview-limitations).

## 4. Log in and run

1. Optionally use **Try local practice** first. It uses local mock pages and manual mode.
2. Click **Start**. Complete login or verification in the survey browser, then **Resume**.
3. New questions go to your selected ChatGPT connection without a local personal-facts
   prerequisite. Confirmed answer mappings can still be reused. Autonomous mode resolves supported uncertainty or waits for a phone answer when personal context is unavailable. Stop the run before changing settings.

Enable **Keep doing Swagbucks surveys** to return to the list and continue automatically after each recognized terminal outcome. Enable **Automatically submit completed surveys** and **Automatically accept privacy policies, cookies, and survey participation consent on my behalf** for those authorized actions. Otherwise, the dashboard finishes at detected survey completion; click Start for another run.
Discovery also works in Generic mode: start at an authorized platform homepage and
the agent can follow visible survey/study hubs, compare offer cards in the same
reward unit, and open start/detail links. It uses observed links rather than fixed
platform URLs. Ambiguous hubs or unrecognized designs still stop; arbitrary websites
are not guaranteed. Known Swagbucks/Prolific/Branded reward and duration filters remain active.

The current survey also keeps a separate short-term answer history. Repeated
normalized questions reuse their earlier validated answer, and a conflicting manual
answer to that same question is stopped. This history resets when you start a new
run. This deterministic check covers repeated
questions, not every possible contradiction between differently worded questions.
Complex study instructions, ambiguous consent, platform completion-code forms, unsupported
widgets, ambiguous controls, and unavailable context can require manual review. Never
invent a completion code. Keep the computer awake and online during runs.

Existing databases remain readable. Legacy personal-fact tables are left untouched
for recovery, but the app no longer reads, exposes, updates, or sends their contents.
New databases do not create these tables. Clear reusable mappings in **Connections &
setup** when a previously saved answer should change.

## What the browser can handle

- Read and answer supported questions inside nested, authorized survey frames,
  including cross-origin frames and open shadow DOM.
- Use native form fields and accessible custom radio/checkbox controls, and verify
  that selections actually changed. Read common question containers and submit-input labels.
- Follow authorized GET handoffs and redirect chains; recognize more Start/Next/
  Continue wording. For unfamiliar continuation labels, automatic mode asks ChatGPT
  to choose from observed controls, then checks the page again before clicking.
- Wait briefly for delayed survey controls, instead of immediately declaring the
  page unsupported. Footer sign-in links no longer count as login challenges.
- Load reCAPTCHA, hCaptcha and Turnstile verification frames so you can solve them
  manually. The agent never answers or operates a CAPTCHA.

This remains a survey workflow assistant, not an unrestricted general-purpose web
agent. Closed shadow roots, canvas/image-only questions, custom sliders/drag-and-drop,
complex consent flows and unknown providers can still need review. New-window GETs
are moved into the managed survey tab; flows requiring a live opener window or a
new-window POST still need manual handling. The dashboard stops after one detected
survey completion unless continuous Swagbucks mode is enabled. No real-survey integration tests are run; browser tests use local
fixtures. The **Test ChatGPT** button verifies your own connection separately.

## Updating and finding your data

The dashboard's **Getting started** area shows the actual data folder. Defaults:

- Mac: `~/Library/Application Support/SurveyAgent`
- Windows: `%LOCALAPPDATA%\SurveyAgent`
- Linux: `~/.local/share/survey-agent`

Stop the app before backing up this folder. It contains answer history, browser
sessions, ChatGPT credentials, and the ntfy topic. Do not commit or publicly share it.
Older terminal-only runs used `./data`; they are separate and are not silently
imported into the dashboard. Do not copy an older terminal `settings.json` over the
dashboard settings. See [advanced commands](docs/advanced.md) if you still use that workflow.

## Troubleshooting

| What you see                              | What to do                                                                                                                                                                                                 |
| ----------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ChatGPT never answers                     | Choose **Automatic — ChatGPT plan**, select an available model, click **Test ChatGPT**, and **Save settings**. New questions go directly to the connection; unavailable context may still need your input. |
| Repeated third-party host stops           | Turn on the provider catalog for your authorized panel. For hosts outside it, approve the specific host or add it to your saved domains.                                                                   |
| `node` is not found                       | Install Node.js 24+ and reopen the terminal/launcher.                                                                                                                                                      |
| Blank page or disconnected                | Use the launcher; browse to `http://127.0.0.1:4317`, not an HTML file.                                                                                                                                     |
| Port already in use                       | Close the older launcher, or open the already-running dashboard.                                                                                                                                           |
| ChatGPT not connected / model unavailable | Connect or refresh models, select a listed model, save settings. Check account eligibility/usage.                                                                                                          |
| Automatic run asks for phone setup        | Send a test, receive it on your phone, then click **I received it**.                                                                                                                                       |
| New provider blocked                      | Review the host and approve only within your authorization. POST handoffs need manual inspection.                                                                                                          |
| Missing information                       | Answer in the review panel or provide context in the selected ordinary ChatGPT chat.                                                                                                                       |
| CAPTCHA/login alert                       | Resolve in the survey browser, then **Resume**.                                                                                                                                                            |
| No matching offers                        | Check currency, rate and duration filters. Unknown layouts or unavailable offers need manual review.                                                                                                       |

## Scope and verification

The dashboard supports recognized native radio buttons, checkboxes, dropdowns, text,
numeric inputs, scales, labelled matrices, and conditional questions. Embedded
survey frames and custom controls may stop. Swagbucks/Prolific/Branded ranking compares
advertised reward per minute within one unit; actual earnings depend on eligibility,
time, approval, and availability. Displayed rewards are not recorded as paid income.
Live platform layouts and account eligibility remain unverified.

Use only specifically authorized environments. General
[Prolific rules](https://participant-help.prolific.com/en/articles/445029-can-i-use-ai-assistance-tools-in-my-submission)
and [Branded terms](https://surveys.gobranded.com/page/branded-surveys-terms-of-service/)
restrict AI/automated participation outside applicable authorization. Domain approval
controls navigation; it does not grant research permission.

Developers: `corepack pnpm check` runs formatting, lint, strict TypeScript, build,
and local mock-browser tests. OAuth/model/ntfy calls are mocked in tests. See
[AGENTS.md](AGENTS.md) for the repository working agreement.

### Multilingual surveys

Questions and answer labels stay in their original language, including mixed-language and right-to-left pages. The browser captures each question's inherited HTML `lang` hint; ChatGPT infers the language when that hint is missing. All prompt modes request original-language free text, exact option labels, unchanged JSON fields, and standard numeric values. Unknown-language navigation labels go through model classification, with separate continuation and final-submission handling. Existing confidence and submission controls still apply.

Swagbucks offer parsing uses the declared locale for digits, decimal/group separators, and localized minute units. It requires recognizable offer metadata and unambiguous reward/duration values; it never guesses exchange rates. Missing or incorrect locale metadata, unsupported layouts, unclear translations, and localized terminal pages without a completion marker can still require review. Language coverage depends on the connected model; this is not a guarantee that every survey in every language can run unattended. Tests use local mock surveys only.
