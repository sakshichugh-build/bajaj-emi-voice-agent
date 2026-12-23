# Decisions (23 Dec 2026)

- Languages: English (default) and Hindi only. The case deck asks for these two; regional language dropped.
- LLM: OpenAI gpt-4.1-mini, temperature 0.2, 150 max tokens. Bolna marks it "to be deprecated"; kept for speed and cost.
- STT: Soniox v5 (both languages). Keywords: Bajaj, EMI, loan, LN, Sanjay, Rekha, Manoj.
- TTS: Sarvam Bulbul v3, voice Priya, speed 0.95.
- Engine defaults kept: interruption on, 2 words to interrupt, silence hang-up 15 s, max call 300 s.
- Agent built in the dashboard (no deploy script).
- Kept "AI assistant" in the greeting: the borrower should know they are talking to software.
- 11:45 voice call (2 m 32 s): verify and promise-to-pay both 200; agent did not hang up after goodbye. Fix: enabled "Hangup using a prompt" with a strict rule (only after a closing line or an explicit goodbye).
- Filler line changed to "Ji, one moment." on all three tools: Bolna documents one string per tool, and this works in both languages.
- Accept any spoken date of birth; allowed promise dates listed one by one in the prompt (the model mis-compared 1 January with 4 January).
- "Backend call" record: tools write to the loan API during the call; Bolna stores transcript, tool calls and recording. No post-call webhook (the case deck asks for none). Summary in CALLLOG.md.
- Component map: as attached, except calls start from a web-call link, not an outbound campaign.
- 12:18 call fixes: no payment thanks, hand-in message cleared, hang-up rule tightened. send_payment_link returned 200 by voice.
