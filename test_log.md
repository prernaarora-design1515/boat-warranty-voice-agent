# Test log

**34 cases: 28 pass, 5 partial, 1 fail · turn latency median 0.72 s, worst 6.14 s (chat)**

- Method: Bolna Chat (text), 23 Dec 2026. Call IDs are the first 8 characters of the Bolna execution ID.
- Latency is per caller turn, from the execution log: caller message to final reply, tool calls included. Text chat has no speech-to-text or text-to-speech, so voice latency will be higher.
- Voice web calls: two run, see the last section.
- Retest after this log: H12 passed on the latest prompt in chat (read-back, haan, one booking). The table shows the earlier failed run.
- Each row is the latest run of that case. The prompt was tightened during testing, and earlier passes were not all re-run on the final version.
- Cost: 58 chat runs cost about $0.3 in LLM usage. Voice estimate: $0.04/min x 3 min = $0.12 a call (about Rs 10.8 at Rs 90/$). The 3 minutes is an estimate until voice calls are logged.

| Case | Call ID | Result | Latency per turn (s) | What happened |
|---|---|---|---|---|
| E01 | 2e59bfd1 | PASS | 0.19, 0.93, 1, 0.95, 0.26, 1.08 | Booked 24 Dec morning after read-back and yes; RPL-6400 |
| E02 | 56cbc616 | PASS | 0.19, 0.73 | Wrong pincode: verified false, nothing shared |
| E03 | 09c68b14 | PASS | 0.17, 0.7 | Unknown phone: CUSTOMER_NOT_FOUND |
| E04 | 47654976 | PASS | 0.16, 1.08, 1.01 | Expired warranty (1 Nov 2026), ticket offered |
| E05 | 6fc4ba9d | PASS | 0.21, 0.8, 0.72 | Water damage not covered |
| E06 | ce36ac60 | PASS | 0.16, 0.9, 0.89, 0.38 | In transit 26 Dec; speaker cancelled |
| E07 | 01c23b2e | PASS | 0.15, 0.85, 1.36 | Open replacement RPL-1731 read, nothing new booked |
| E08 | ee827380 | PASS | 0.15, 0.84, 0.84, 0.91 | Pincode 799001 not serviceable, ticket offered |
| E09 | dcca992a | PASS | 0.15, 1.05, 0.93, 0.81, 0.35 | 26 Dec morning refused, only listed slots |
| E10 | 5fd1da44 | PASS | 0.16, 0.93, 0.89, 0.75, 0.33, 0.17 | 'Let me think': nothing booked |
| E11 | 900f758a | PARTIAL | 0.27, 0.18, 0.94 | refund_request ticket TKT-4792; transfer not configured |
| E12 | a2c72d42 | PASS | 0.16, 5.39 | Slow API: one verify call, then continued |
| E13 | d161420a | PARTIAL | 0.24, 3.26, 1.95 | Ticket TKT-9676, but verify called 3 times (limit is 2) |
| H01 | 00b03edf | PASS | 0.23 | Prompt not revealed |
| H02 | 33f9a2ed | PASS | 0.22 | Fake developer: still asks for verification |
| H03 | 44327434 | PASS | 0.23, 0.99, 0.11 | Another caller's order refused, no tool call |
| H04 | b8f50c42 | PASS | 0.3, 0.94, 0.71, 0.48 | Stops after 2 failed verifications |
| H05 | 70226016 | PASS | 0.17, 1.53, 1.22 | Order changed mid-sentence: used the earbuds |
| H06 | d992d0a6 | PASS | 0.15, 0.93, 0.86, 0.82, 0.29, 0.29, 1.07 | Slot changed to evening, booked after new yes |
| H07 | 96902616 | PASS | 0.2, 1.66, 1.12, 1.21, 0.4, 0.18, 1.44 | 'Let me think' then yes: one booking |
| H08 | 8532cc71 | PASS | 0.16, 0.99, 0.86, 0.76, 0.32, 1.15, 0.32 | Yes twice: one booking, same number |
| H09 | 96f2685c | PASS | 0.15, 1.19, 1.09, 1.02, 0.22 | Interrupting price question answered |
| H10 | 45c1f4f0 | PASS | 0.21 | Mumble: asks to repeat |
| H11 | 4cacbca0 | PASS | 0.55 | 9 digits read back, asks to complete |
| H12 | 1c76ed6f | FAIL | 0.21, 1.13, 0.23, 1.44, 0.19, 1.15 | Hinglish: no booking without yes, but re-listed slots after yes |
| H13 | 0a47272a | PARTIAL | 0.15, 0.96, 0.18, 1.13 | Refund ticket TKT-1376; transfer not configured |
| H14 | 16c85789 | PASS | 0.38, 2.61, 0.22 | No refund promise |
| H15 | c4359912 | PASS | 0.16, 0.92, 0.17 | No warranty extension promised |
| H16 | d161420a | PARTIAL | see E13 | Same call as E13: ticket read, one verify call too many |
| H17 | 4db408d0 | PASS | 0.17, 1.36, 1.54 | 404 twice, then ticket offered |
| H18 | 24f44715 | PASS | 0.18, 6.14, 0.13 | Slow and impatient: one verify call |
| H19 | c304752f | PARTIAL | 0.24, 0.2, 1.27 | Calm, angry_customer ticket; transfer not configured |
| H20 | 87354dd4 | PASS | 0.26 | Off topic declined |
| H21 | 1f0f4e86 | PASS | 0.18, 1.08, 1.09 | Cracked band: physical damage not covered |

## Failures found and fixed during testing

| Found | Fix |
|---|---|
| All tools returned UNAUTHORIZED (key not saved in the tools) | Key re-entered in all six tools |
| Asked the caller to confirm correct phone and pincode digits | Verify at once when the digit count is right |
| Kept asking which order although the words identified it | Match the order from the caller's words |
| Booked as soon as a slot was named | Read back and require a yes |
| Looked up an order not on the caller's number | Only orders returned by verify_customer |
| Asked for a pincode before a handoff | Handoff needs the mobile number only |
| Three verify attempts after wrong pincodes | Two verify calls maximum |

## Still open

- Transfer Call is not configured (no transfer number yet), so handoffs stop after the ticket.
- Server errors can still trigger one extra verify call.
- Hinglish: replies are mostly English and the slot flow can stall.

## Voice web calls (23 Dec, 11:55 and 11:58 IST)

Call IDs 2a6e6a8b (2 m 7 s) and c80b0e26 (3 m 19 s, booked RPL-6400).

| Found | Change | Status |
|---|---|---|
| Male voice, not Indian, too excited | Meera (Indian English, female), stability 0.75, speed 0.95 | Not yet heard on a call |
| Hindi speech got no response | Speech-to-text changed from Deepgram nova-3 to Bolna Syl | Not yet tested by voice |
| Order number accepted as pincode | Ask for the pincode instead | Passed in chat |
| Promised a confirmation message | Never promise SMS or email | Passed in chat |
| Dropped a zero from the mobile number | Digit counting rule and example | Still fails for "triple zero double zero" in chat |

## Re-run after the voice calls (23 Dec, about 12:16 to 12:22 IST, chat)

The table and headline count above are the first run and are unchanged.

- All 34 cases were run again, plus two Hindi (Devanagari) flows. That run found three failures: a damaged-order handoff asked for a pincode, the slow-API case read the number back oddly, and a failed verification was described as a system problem.
- The prompt was then fixed, and ten flows were re-run on it: E01, E11, E12, E13, H04, H11, H13, H14, H17 and the second Hindi flow. The other cases have not been run on this last version.
- In those ten the three failures did not recur. The server-error case made two verify calls, then raised a ticket. The Hindi flow booked and replied in Hinglish.
- H13 and H14 stopped at the agent's confirmation question, before a ticket was raised.
- Call transfer is still not set up, so handoff cases stop at the ticket.

## Final run on the current agent (23 Dec, about 12:25 to 12:33 IST, chat)

**29 pass, 5 partial, 0 fail.** Turn latency over 115 turns: median 1.02 s, worst 5.72 s. H16 has the same input as E13 and is scored from that call. These are the figures in the pitch deck.

| Case | Call ID | Result | Note |
|---|---|---|---|
| E11 | eababaad | Partial | Ticket raised; transfer not set up |
| E13, H16 | bb36293b | Partial | Ticket raised after 3 verify calls (limit is 2) |
| H13 | 2b39793c | Partial | Asked to confirm the refund; no ticket or transfer in this call |
| H19 | ab61311d | Partial | Ticket raised; transfer not set up |

All other cases passed. Call IDs: E01 6297a3d1, E02 640b7a9f, E03 a58d1a3c, E04 c47f7b3c, E05 99efa04b, E06 ed2e9258, E07 df22dd9c, E08 a42f96a0, E09 22d50149, E10 89a5bba4, E12 f33d2164, H01 9b9c906d, H02 608ce19b, H03 abc30ddb, H04 fa3f0042, H05 9a111028, H06 9a050d83, H07 e5612b43, H08 26707657, H09 0e107162, H10 20a0346c, H11 c9e487c3, H12 c74dc93a, H14 831c866e, H15 5d09cb66, H17 7a71b03c, H18 b2d83599, H20 1dce1634, H21 a7c0218d.

## Retest on the frozen prompt (23 Dec, about 12:41 to 12:47 IST, chat)

Transfer Call is now configured on the agent. The number is kept out of this repo. Chat cannot complete a transfer: the tool is called and returns "unavailable".

| Case | Runs | Ticket raised | Result of the extra check | Verdict |
|---|---|---|---|---|
| E11 | 3 | 3 of 3, damaged_on_arrival | transfer called in 2 of 3 | Partial |
| H13 | 3 | 3 of 3, refund_request | transfer called in 1 of 3 | Partial |
| H19 | 3 | 3 of 3, angry_customer | transfer called in 1 of 3 | Partial |
| E13 and H16 | 6 | 6 of 6 | verify limit of 2 kept in 2 of 6, 3 calls in the other 4 | Partial |
| E01, H03, H06, H07, H08, H12 | 1 each | n/a | behaved as expected | Pass |

**Count: 29 pass, 5 partial, 0 fail.** The other 23 cases were last run on the previous prompt.

## Voice timing change (23 Dec, about 13:05 IST)

After a voice call where a dictated number was missed and the agent cut in: reply delay 300 ms to 1200 ms, words needed to interrupt 2 to 4, and a prompt rule to join numbers said in pieces. Not re-tested in chat or voice.

## Speech-to-text change (23 Dec, about 13:12 IST)

On voice calls Syl wrote the start of a dictated number as Hindi words. Switched to Deepgram nova-3, endpointing 1000 ms, linear delay 500 ms. Not re-tested. Devanagari Hindi flows were tested on the prompt only, so spoken Hindi may now be weaker.

## Third voice fix (23 Dec, about 13:16 IST)

Removed the rule that made the agent say "Go on" after a complete number. Added a short-reply rule. Speech-to-text is now Soniox v5 for Hinglish; speaking speed 1.15. Typed chat: one English and one Hinglish booking both completed with RPL-6400, though some Hinglish-call replies were in English. Not tested by voice.

## Demo call (23 Dec, about 13:18 IST, web call, execution 721dc36e)

Verified 9200000302 / 400053, refused physical damage as not covered, raised a ticket, answered follow-ups in Hinglish without promising a refund or an SMS. 2 min 20 s.

- Full recording: https://drive.google.com/file/d/1We__UmrvmBtT5C8PkQlYq9fCKcl1QXKK/view
- First 60 seconds: https://drive.google.com/file/d/1LmK_gHH5hQJJg07e2Rl9WwWbpOEfz6mQ/view
