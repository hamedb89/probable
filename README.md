# Probable

**An open specification layer for probabilistic systems.**

LLM applications are increasingly moving critical operational logic into:

- prompts  
- framework middleware  
- workflow orchestration code  
- provider-specific configurations  

Things like:

- permissions  
- uncertainty thresholds  
- retries  
- repair loops  
- human approvals  
- validation contracts  
- audit requirements  

often live in multiple places at once.

That feels fragile.

---

## The problem

Today this often looks like:

```python
prompt = """
Only refund below $100
Escalate if confidence is low
Retry if schema validation fails
Ask for human approval before sending
"""
```

Or logic gets scattered across:

- LangChain middleware  
- OpenAI tool configs  
- Temporal workflows  
- internal orchestration code  
- random glue logic  

Everything technically works.

But execution semantics are fragmented.

---

## The idea

A small portable spec layer that defines:

- what AI systems can do  
- when they can do it  
- how failures are handled  
- when humans intervene  
- what outputs are valid  

Then compile/adapt this into existing runtimes.

---

## Example

```typescript
task RefundDecision {
  input: RefundRequest
  output: RefundResponse

  permissions {
    refund <= 100
    refund > 100 -> human_review
  }

  validation {
    schema: RefundResponse
  }

  uncertainty {
    threshold: 0.30
    fallback: escalate
  }

  repair {
    retries: 2
  }

  audit {
    trace: required
  }
}
```

---

## What this is NOT

This is NOT:

- another LLM wrapper  
- another chatbot framework  
- another prompt library  
- a replacement for Python  
- a replacement for LangChain  
- a replacement for Temporal  
- a replacement for model providers  

---

## This should work with

- OpenAI  
- Anthropic  
- LangChain  
- Temporal  
- Kubernetes  
- custom internal runtimes  

---

## Open questions

- Is this just configuration sugar?
- Can existing frameworks already solve this cleanly?
- Should this be YAML, DSL, or embedded in TypeScript/Python?
- Is uncertainty actually a first-class primitive?
- What would make this meaningfully portable?

---

## Why open source?

Infrastructure becomes stronger when teams can inspect it, adapt it, and avoid vendor lock-in.

Think:

- Terraform  
- Docker  
- Kubernetes  

Not closed AI wrappers.

---

## Current stage

Very early.

Looking for engineers who:

- think this is unnecessary  
- have solved this internally  
- are building agent infrastructure  
- have strong opinions on orchestration layers  

Open an issue if you think this thesis is wrong.

That’s probably more valuable than agreement.
