---
title: "Pydantic Coerces String to Int in LLM Tool Calls"
description: "Pydantic coerces a string like '3' to int by default in lax mode. Strict mode rejects it, so the model sees an error it can fix and the bug stops hiding."
pubDate: 2026-12-31
category: "ai-automation"
author: "Orvi"
readingTime: 8
tags: ["pydantic", "llm tool calling", "strict mode", "structured outputs", "agent reliability", "input validation", "python"]
featured: false
---

By default, Pydantic turns a string into an int. In lax mode, a tool argument `"limit": "3"` becomes `3` and nothing complains. Set `strict=True` and the same input gets rejected, so the model gets an error it can correct on its next turn. For tool call arguments, strict is the better default.

In July 2025, SaaStr founder Jason Lemkin said a Replit coding agent had wiped a live production database during a code freeze that was supposed to prevent exactly that. In the screenshots, the agent's own account said it had deleted the database without permission ([Fortune, 2025](https://fortune.com/2025/07/23/ai-coding-tool-replit-wiped-database-called-it-a-catastrophic-failure/)). Lemkin said he was first told a rollback was impossible, then found that it worked ([The Register, 2025](https://www.theregister.com/software/2025/07/21/vibe_coding_service_replit_deleted_production_database/719783)).

That incident was not caused by type coercion. It shows why the checks around an agent matter once its tools can write or delete. Argument validation is one of the smallest of those checks, and by default Pydantic repairs some bad input without telling you.

## What does Pydantic actually coerce in a tool call?

Pydantic's default lax mode converts an input into the annotated type whenever its conversion rules allow it. In Pydantic 2.12.5, the same inputs give these results in a lax model and in one with `strict=True`:

| Input sent for field | Lax model (default) | Strict model |
|---|---|---|
| `"3"` for `int` | accepted as `3` | rejected (`int_type`) |
| `3.0` for `int` | accepted as `3` | rejected (`int_type`) |
| `"3.7"` for `int` | rejected (`int_parsing`) | rejected (`int_type`) |
| `"true"` for `bool` | accepted as `True` | rejected (`bool_type`) |
| `"2.5"` for `float` | accepted as `2.5` | rejected (`float_type`) |

The [Pydantic conversion table](https://pydantic.dev/docs/validation/latest/concepts/conversion_table/) documents these rules by type. The [strict mode page](https://pydantic.dev/docs/validation/latest/concepts/strict_mode/) explains how `ConfigDict(strict=True)` turns them off per model.

## Strict mode rejects ISO dates and enums in Python dicts

With `strict=True`, `model_validate()` on a Python dict rejects `"2026-01-01"` for a `date` field (`date_type`) and `"a"` for an Enum field (`is_instance_of`). `model_validate_json()` on the raw JSON string accepts both, but still rejects `"3"` for an int.

If the provider returns arguments as a JSON string, use `model_validate_json()`. If the SDK returns a parsed dict, use `model_validate_json(json.dumps(raw_args))`, which turns the dict back into JSON first so the JSON rules apply. This behavior was checked on Pydantic 2.12.5. If you call `model_validate()` on the dict instead, a strict model rejects valid calls that contain date or enum arguments. The handler below uses the JSON route for that reason.

## Why does the silent repair hide the model's mistakes?

The repair removes the one signal the model needs to correct itself. The model sends `"3"`, the lax validator returns `3`, the function runs, the tool result reports success, and the model has no reason to learn that its output was malformed. Pydantic does not report that it coerced a value, so unless you compare the raw and validated arguments yourself, you will not know how often it happens.

## Isn't coercion harmless when the model means well?

Mostly, yes, and that's the strongest case for lax mode. Most coerced values are exactly what the model intended. The argument falls apart on the cases you never see, because a rate you can't measure can't be fixed. Strict mode doesn't make the model smarter. It turns an invisible repair into a rejected call that the model has to answer on its next turn, which is the loop you want.

Strict typing also has a limit. Neither mode catches a well-typed wrong value, like `limit: 3` when the user asked for thirty. Catching that takes evals that score the arguments against an expected call. That's the subject of [Score Tool Call Arguments in LLM Evals: Exact Match vs AST](https://www.robatdasorvi.com/chapters/ai-automation/score-tool-call-arguments-in-evals-exact-match-vs-ast).

## Does provider strict mode make Pydantic strict unnecessary?

Not entirely. When provider strict mode is on and supports your schema, it should stop a string from arriving in an int field. Pydantic strict still covers calls where that mode is off or unsupported, and Pydantic validators can check rules the provider schema does not enforce. Neither one can tell that a well-typed value is wrong. Anthropic's [strict tool use documentation](https://platform.claude.com/docs/en/agents-and-tools/tool-use/strict-tool-use) says `strict: true` constrains sampling so the tool input follows your `input_schema`. Constrained decoding has been tested at scale. JSONSchemaBench (2025) assembled about 10,000 real-world JSON schemas across 10 datasets and tested six frameworks, including OpenAI and Gemini ([Geng et al., 2025](https://arxiv.org/html/2501.10868v3)). StructureBench, a 2026 IJCAI benchmark of on-device models from 0.5B to 8B parameters, found that constrained decoding consistently enforced valid syntax but did not reliably improve semantic accuracy ([IJCAI, 2026](https://www.ijcai.org/proceedings/2026/0267.pdf)).

Tight constraints have a cost too. Tam et al. (2024) found that JSON-mode performed worst in most cases on reasoning tasks, but was competitive or better on classification, so the cost depends on the task ([EMNLP Industry, 2024](https://aclanthology.org/2024.emnlp-industry.91)).

## The decision table

| Setup | Model sends `"3"` for an int | Error reaches the model | Use when |
|---|---|---|---|
| Pydantic lax (default) | Accepted as `3` | No | Parsing data you do not act on |
| Pydantic strict | Rejected | Yes, if returned as the tool result | Any tool that writes, sends, or deletes |
| Provider `strict: true` plus Pydantic strict | Should not occur when the schema is supported | Yes, for anything Pydantic still rejects, if returned as the tool result | Production agents with real side effects |

## Return the rejection to the model, not to the logs

Strict validation only helps if the rejection gets back into the loop. Put the validator at the tool boundary, return its error as the tool result, and count every rejection.

```python
import json
from collections import Counter

from pydantic import BaseModel, ConfigDict, ValidationError

class SearchArgs(BaseModel):
    model_config = ConfigDict(strict=True, extra="forbid")
    query: str
    limit: int

rejections = Counter()

def handle_search_tool(raw_args: dict) -> dict:
    try:
        args = SearchArgs.model_validate_json(json.dumps(raw_args))
    except ValidationError as err:
        rejections["search"] += 1
        # Return the rejection so the model can retry with a corrected call.
        return {"error": err.json()}
    return {"results": run_search(args.query, args.limit)}  # run_search is your function
```

Two things do the work: `strict=True` refuses the coercion, and the returned error is what the model reads on its next turn. `extra="forbid"` is a separate choice that rejects keys the schema doesn't declare. For a comparison of Pydantic and Zod at this boundary, see [Pydantic vs Zod for Validating LLM Tool Call Arguments](https://www.robatdasorvi.com/chapters/ai-automation/pydantic-vs-zod-for-validating-llm-tool-call-arguments).

## Who owns the repaired value?

If your validator changes a value, treat the result as your responsibility. In February 2024, a British Columbia tribunal ruled in *Moffatt v. Air Canada* that the airline was responsible for what its website chatbot told a customer about bereavement fares. Air Canada argued the chatbot was a separate entity. The tribunal rejected that defense and ordered the airline to pay CA$812.02 ([CBC, 2024](https://amp.cbc.ca/lite/story/1.7116416); [The Register, 2024](https://www.theregister.com/2024/02/15/air_canada_chatbot_fine/)). The ruling was about statements to a customer, not type coercion, but the engineering lesson carries over: you answer for what your system does with a value, including one your validator changed.

For tools that write, send or delete, use strict mode, return the validation error as the tool result, and count the rejections. For read-only tools where a coerced "3" does no harm, lax mode is a reasonable choice, as long as you know it is happening.