# boAt warranty replacement voice agent

Mesa School case study. Mock API and mock data. Not affiliated with or endorsed by boAt.

## Problem
A buyer's product stops working. Every support call needs the same checks: who is calling, which order, is it under warranty, when can a courier pick it up. This inbound voice agent does those checks and books a free replacement pickup, or raises a ticket and hands over to a human.

## Architecture

```mermaid
flowchart LR
  C[Caller] --> STT[STT: Bolna Syl]
  STT --> LLM[LLM: Gemma 4 26B + system prompt]
  LLM --> TTS[TTS: ElevenLabs Turbo v2.5]
  TTS --> C
  LLM <--> T[6 tools: verify, order status, warranty, slots, book, ticket]
  T <--> API[(Mock order API)]
  LLM --> H[Handoff: raise_ticket, then Transfer Call]
```

## Call flow
verify_customer, check_warranty, get_pickup_slots, read back, clear yes, book_replacement. `get_order_status` only when the caller asks where an order is.

## How to run
1. In Bolna, create an agent and paste [prompt.md](prompt.md) as the agent prompt.
2. Tools tab, Custom Function, Write manually: paste each file in [tools/](tools). Replace `<CLASS_KEY>` with the class key from the case brief. The key is never committed.
3. Add Transfer Call with your support number.
4. Test in Chat or Web Call with the mock records (for example phone 9200000301, pincode 560102).

## Files
| File | What it is |
|---|---|
| [prompt.md](prompt.md) | System prompt |
| [tools/](tools) | Tool JSON, key redacted |
| [eval_set.md](eval_set.md) | 34 test cases |
| [tests/api_truth.md](tests/api_truth.md) | Real API responses the prompt is built on |
| [one-pager/](one-pager) | Prompt, tool JSON and test log in one folder |

## Current status

29 pass, 5 partial, 0 fail in chat (see test_log.md). Transfer Call is configured but not tested on a live call, and the agent does not call it every time. The two-try verify limit is not always kept.
