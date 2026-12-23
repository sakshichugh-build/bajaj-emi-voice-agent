# One pager: EMI reminder voice agent (Bajaj Finance case)

Sakshi Chugh · Section A · Mesa School · student project, mock data, not affiliated with Bajaj Finance

**Problem.** Borrowers with an EMI due, overdue or disputed need a call: remind them, take a payment date or send a link, and pass hard cases to a person.

**Solution.** "Asha", a Bolna voice agent in English and Hindi. Confirms the person, verifies loan ID and date of birth, states the EMI, then records a promise to pay or sends a payment link. Nothing is recorded without a clear yes.

**Try it:** https://sakshichugh-build.github.io/bajaj-emi-voice-agent/ (LN-300301, 15 July 1990)

**Stack.** Bolna · Soniox v5 (speech to text) · gpt-4.1-mini · Sarvam Bulbul v3 (voice) · verify_loan, record_promise_to_pay, send_payment_link, Transfer Call

**Proof.** 17 case scenarios: 16 pass, 1 partial (slow tool not forced); 4 extra pass; many checked in text chat only. Median delay: speech to text 0.59 s, LLM 0.49 s, voice 0.30 s.

**Cost (1.5-minute call).** About ₹5.5 at list price against ₹9.4 for a human caller. The human figure, call volume and setup cost are estimates.

**Risks and guardrails.** Wrong-person disclosure: verify first. Action without consent: read back, then a clear yes. Invented statements: facts only from the API.

**Not verified.** Live transfer, noisy room. NBFC calling rules and vendor data regions need checking before a pilot.

**Pilot.** Four weeks against the human team; metric: share of contacted borrowers who pay by the due date.

**In this folder:** [prompt](prompt.md) · [tool JSON](tools/) · [test log](TESTLOG.md) · [call log](CALLLOG.md) · [decisions](DECISIONS.md) · [README](README.md)
