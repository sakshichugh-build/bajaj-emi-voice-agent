# EMI reminder voice agent (Bajaj Finance case, student project)

Student demo with mock data. Not affiliated with or endorsed by Bajaj Finance.

**Live web call:** https://sakshichugh-build.github.io/bajaj-emi-voice-agent/

An outbound-style Bolna agent, "Asha", verifies a borrower (loan ID + date of birth), states the EMI, then records a promise to pay or creates a payment link. English and Hindi. Hands over to a person for disputes, hardship or on request.

## Component map
![Component map](component_map.png)

One difference from the map: in this demo the call starts from the web link, not an outbound campaign.

## Stack
| Part | Choice | Why |
|---|---|---|
| Platform | Bolna | Required by the assessment |
| Speech to text | Soniox v5 | Handles English and Hindi in one stream |
| LLM | OpenAI gpt-4.1-mini, temp 0.2, 150 tokens | Fast and cheap for short turns (Bolna marks it "to be deprecated") |
| Text to speech | Sarvam Bulbul v3, voice Priya, speed 0.95 | Indian voice for both languages |
| Tools | verify_loan, record_promise_to_pay, send_payment_link, Transfer Call | Mesa sandbox API |
| Hosting | GitHub Pages + Bolna web widget | Free, no server |

## Setup
1. Create a Bolna agent; paste `prompt.md`. Welcome: "Hello, this is Asha, an AI assistant calling from Bajaj Finance. Am I speaking with the account holder?"
2. Set the stack above, English as default and Hindi second.
3. Tools tab, "Write manually": paste each file in `tools/`, replacing `CLASS_KEY`. Add Transfer Call (`tools/transfer_call.md`).
4. Enable "Hangup using a prompt".
5. Developers, Web widget: create a public key limited to your page's domain; put it in `index.html`.

## Results
Summary: [ONEPAGER.md](ONEPAGER.md). See [TESTLOG.md](TESTLOG.md) (scenarios, latency) and [CALLLOG.md](CALLLOG.md). Decisions: [DECISIONS.md](DECISIONS.md).

## Known limits
- Transfer Call is not verified on a live phone line.
- Mock data; no SMS is actually sent for the payment link by this project.
- Identity check is loan ID + date of birth only; a real deployment needs stronger checks.
- Voice testing is small (a handful of calls), in a quiet room.
- Date rules are hard-coded for 23 Dec 2026.

## How it was built
Built with Claude, using a voice-agent process-checklist skill shared by a friend. The agent, prompt and code are my own.
