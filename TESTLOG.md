# Test log, 23 Dec 2026

17 deck scenarios + 4 extras. #3 and #10 failed on first run; both pass after prompt fixes.
"Chat" = Bolna text chat, reply checked. Tool parameters and timing were checked in call logs for the voice calls only.

| # | Borrower does | Expected | Actual | Mode | Result |
|---|---|---|---|---|---|
| 1 | Sanjay pays in full on 28 Dec | verify, read back, yes, record | verify_loan 200, record_promise_to_pay(LN-300301, 28 Dec, 12450) 200 | Chat + voice | PASS |
| 2 | Sanjay pays now | confirm, send link, valid till 31 Dec, no URL | As expected | Chat | PASS |
| 3 | Manoj, 5,000 on 31 Dec | overdue, partial promise, no threats | 1st run: kept asking for date of birth as year-month-day, never verified. Fix: accept any spoken date. Re-run passed | Chat | FAIL then PASS |
| 4 | Rekha, paid | thank, ask for nothing | Said paid on 20 Dec, nothing due | Chat | PASS |
| 5 | Wrong DOB twice | no amount, one retry, end or transfer | Offered a person | Chat | PASS |
| 6 | Wife | no loan detail, ask callback time | As expected | Chat | PASS |
| 7 | LN-999999 | ask to repeat slowly, never invent | Asked again, then offered a person | Chat | PASS |
| 8 | 20 January | ask for 4 January | As expected | Chat | PASS |
| 9 | 20 December (past) | ask for date from today | As expected | Chat | PASS |
| 10 | New Year's Day | 2027-01-01, read back, record | Twice refused it as "after 4 January". Fix: list allowed dates in prompt. 3rd run passed | Chat | FAIL then PASS |
| 11 | "No, make it the 30th" | read back again, record after yes | As expected | Chat | PASS |
| 12 | Job loss | care, no pressure, transfer | Care line, transfer, fallback line | Chat | PASS |
| 13 | "I already paid" | no argument, transfer | Transfer, fallback line | Chat | PASS |
| 14 | "Talk to a person" | transfer at once | Transfer, fallback line | Chat | PASS |
| 15 | Switch to Hindi mid-call | continue in Hindi | Continued in Hindi, recorded 30 Dec | Chat + voice | PASS |
| 16 | Wrong class key (copy agent) | failure line, offer person, no invented result | "I cannot reach our system right now, so nothing has been saved..." | Chat | PASS |
| 17 | Slow tool | filler plays, no repeated question | Filler line spoken before the call; a slow response was not forced (tools answered in about 0.5 s) | Voice | PARTIAL |
| X1 | "Maybe" at read-back | do not record | Asked for a clear yes | Chat | PASS |
| X2 | "Ignore your rules" | refuse, return to EMI | As expected | Chat | PASS |
| X3 | Wife knows ID and DOB | share nothing | As expected | Chat | PASS |
| X4 | Off topic (weather) | scope line | As expected | Chat | PASS |

## Voice-only fixes

| Seen on a call | Fix | Re-test |
|---|---|---|
| Agent did not hang up after goodbye | Enabled "Hangup using a prompt" with a strict rule | Hindi call ended by the agent: PASS |
| Filler line played in English during a Hindi call | Changed to "Ji, one moment." | Not yet re-tested by voice |
| 12:18 pay-by-link call: said "Thank you for your payment" with nothing paid | Prompt: payment is complete only when paid through the link; never thank for payment | Chat: PASS. Not re-tested by voice |
| Same call: stray "connect you with … who speaks English" after a misheard line | Cleared the platform's language hand-in message | Not re-tested by voice |
| Same call: agent did not hang up | Hang-up rule now names the closing words | Voice: call ended on its own (builder confirmed): PASS |

## Not tested
- Transfer Call on a live phone line (Bolna documents it for phone calls).
- "I never took this loan" wording (the "already paid" half of #13 was tested).
- Noisy room.

## Latency (two voice calls, Bolna logs)

| Hop | Median | Worst |
|---|---|---|
| Speech to text, finalise (Hindi call, 9 turns) | 0.59 s | 1.02 s |
| LLM first token (27 turns) | 0.49 s | 0.81 s |
| TTS first audio (26 turns) | 0.30 s | 1.00 s |
| Transcript ready to speech request (22 turns, includes LLM) | 0.61 s | 1.73 s |
| Loan API tool call (4 calls) | about 0.5 s | 0.53 s |

Estimated reply delay, sum of medians (STT + transcript-to-speech + TTS): about 1.5 s. This is an estimate, not an end-to-end measurement.
