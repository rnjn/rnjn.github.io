# Observability Needs a Quality Signal

> Systems with model calls can pass every metric while returning wrong answers. Why an eval score belongs in observability telemetry, on the same record as the trace.

By Ranjan Sakalley, 1 December 2026
Source: https://rnjn.in/articles/observability-needs-a-quality-signal/


![Observability needs a quality signal](../quality-signal.webp)

Observability tells you what a system did. For most of its history that was enough, because for deterministic code what a system did determined whether its output was correct. A request that ran to completion and returned 200 in 80ms had, by construction, produced the output the tests had already verified.

That stopped being true once model calls, retrieval steps and agent loops entered the request path. A system with probabilistic components can pass every metric you collect while returning wrong answers, and nothing in the telemetry records the difference, because the telemetry was never designed to describe output quality.

This post makes two claims. The first is that a scored judgement of output quality, what the AI engineering world calls an eval, is now part of the minimum telemetry for these systems. The second is that the score has to live in the same store as the trace, on the same record, for the signal to be usable in practice. I take the objections to both along the way and end with the questions I would put to any tool that claims to cover this.

## The assumption that made operational telemetry sufficient

It helps to be precise about what the last two generations of tooling answered, because the gap only shows up against that baseline.

**The first generation** gave us three pillars in three silos. Metrics in one system, logs in another, traces in a third, each with its own retention, query language and naming of services. Correlation was manual work: you opened three tabs, lined up timestamps and reasoned across them. I have written about what this looks like at scale in [Observability Theatre](https://rnjn.in/articles/observability-theatre/).

**The second generation** fixed the data model with wide events, high cardinality and one store you could ask arbitrary questions of. Instead of pre-aggregating into dashboards you kept the raw event with every attribute attached and sliced it at query time, so a question like which customer saw the slow path on which deploy in which region became a single query rather than a day of work. Most serious teams are on this generation or moving to it.

Both generations answered the same question, which is what the system did: latency, errors, saturation, the call graph and the attributes on the request. Neither asked whether the output was any good, and neither needed to, because of an assumption underneath both that was rarely stated.

The assumption is this: **for deterministic code, operational correctness implies output correctness.** The output is a pure function of tested code and its inputs, so if the function ran to completion without error, the output is what the tests said it would be. A 200 in 80ms therefore works, transitively, as a correctness signal, and every dashboard built on these generations relies on that transitivity.

That is why observability could afford to ignore the content of responses. The content was covered upstream by the test suite, the type checker and code review, and observability only had to confirm that the covered code ran.

## Why the assumption no longer holds

A model call is not a pure function of tested code. Its output depends on weights you do not control, on sampling you cannot reproduce, and on inputs that are natural language rather than typed structures. Retrieval adds a second source of variance, since the same question returns different context depending on what was indexed and when. An agent loop compounds both, because each step’s output becomes the next step’s input and the path through the loop is itself decided at runtime.

The practical consequence is that **operational correctness no longer implies output correctness.** A call can complete with a 200 in 1.4 seconds at a cost of 3,200 tokens and still have returned a response that is wrong, off-policy or fabricated, and there is no error to catch because, from the system’s point of view, nothing failed.

This is the ordinary failure shape of these components rather than an edge case. Three examples, each drawn from teams running these systems and each invisible to standard telemetry:

**A provider changes the model behind a stable API name.** The endpoint, the latency profile and the status codes are unchanged. The tone shifts enough that a formatting instruction in the system prompt stops being followed for a fraction of requests, and the first report of it comes from a customer.

**A reindex changes what retrieval returns.** Nothing in the request path errors. The retrieved chunks are shorter than before, the model answers from less context and the answers get vaguer, while every retrieval span stays green. The quality drop shows up as a slow decline in a satisfaction survey three weeks later.

**A new customer segment arrives with a different vocabulary.** The prompts were tuned on existing traffic. The new traffic phrases the same intents differently, the model misclassifies a share of them, and the misclassified requests are routed to the wrong tool, with throughput up, errors flat and the support queue filling.

In each case the dashboards reported accurately that the system did what it was asked to do, and the thing that went wrong was never among the things they measured.

A missing span or attribute would be a gap in coverage, which more instrumentation can close. This gap is different in kind, because the category of signal that would have caught these failures does not exist in the data model, and no query over existing telemetry can produce it.

## The missing signal is a score

An eval is a scored judgement of an output against criteria you define: whether the answer was correct, whether it was grounded in the retrieved context, whether it stayed within policy, whether it picked the right tool. The scorer can be a deterministic check, a small classifier, a human on a sample, or another model acting as a judge. The form varies and the output is the same, a number or a label attached to a specific response.

The AI engineering community treats evals as a testing concern. You build a dataset, run your prompt against it and compare scores before and after a change. That is useful, and I am not arguing against it, but it frames the score as something that happens in a harness, before release, on inputs you chose.

The framing I am proposing is different. **The score is an attribute of the request.** It belongs on the span, next to latency, status and token count, for the same reason those belong there: it describes what happened on this request, in production, for this user. Without it, the record of the request is complete on every dimension except the one that matters most for this class of system.

The objections to this are predictable, and most of them are right as far as they go.

**Judges are noisy.** A model grading a model is not ground truth, and a noisy instrument still gives you more than the absence of one. Calibrate the judge against a human-labelled sample, track its agreement rate, and treat the score as a trend rather than a verdict on any single response. Latency percentiles are handled the same way, in that nobody pages on one slow request and everybody pages when the p99 moves.

**This belongs in CI.** Offline evals score the traffic you predicted, and production carries the traffic you did not. The provider swap, the reindex and the new customer segment above would all have passed a CI eval suite, because the suite was built on the old model, the old index and the old vocabulary. Both are needed, and the production side is the one most teams do not yet have.

**SREs do not want to own prompt quality.** They should not have to. The SRE owns the signal and the alert, the same way they own error rate without owning the business logic that produces errors. When the quality score drops, the page goes to whoever owns the prompt, the retrieval pipeline or the agent, exactly as a latency page goes to the service owner. That division of labour, an operational signal routed to whoever can fix the cause, already exists for every other SLI.

**It is expensive.** A judge call per request at production volume is real money, as is a trace per request, and the same controls apply. Sample the scoring the way you sample traces, score every request on high-value paths and a fraction elsewhere, and use cheap deterministic checks wherever a model judge is more than the question needs. The cost is a tuning problem of the kind teams already handle for trace sampling.

## Where the score has to live

If you accept that the score is a signal, the next question is where it goes. I want to concede something before arguing, because the honest version of this argument is narrower than the one vendors make.

**“One platform” is vendor language.** Every observability vendor now sells an eval product, every eval vendor now sells tracing, and each will tell you the answer is to buy everything from them. Most teams I talk to already have an APM subscription and a separate eval tool, and the question they ask, which is what is actually wrong with that arrangement, deserves a direct answer.

The actual requirement is **one data plane**: the score and the trace on the same record, keyed by the same identity, subject to the same sampling decision and retained for the same period. Whether one vendor or two provides that is secondary to whether the join exists in the store or has to be rebuilt by a person after the fact.

There are three reasons the join has to be in the store, in roughly the order they tend to move people.

**The useful questions are joint questions.** The questions worth asking about a probabilistic system almost always combine quality with something operational. Did answer quality drop for requests where retrieval latency crossed 400ms? Did the score dip start at the deploy, at the model-version change, or when the traffic mix shifted? Which tool-call sequence in the agent loop produces the low-scored responses? Each of these needs the quality attribute and the operational attributes on the same row. With two tools you have two records about the same request, with different identifiers, different sampling and different retention, and the join happens in a notebook, after the incident, by hand. That is the first-generation problem again, a human correlating across silos, with evals as a fourth silo.

**The judge needs the trace.** A score computed from the prompt and the completion alone is grading in a vacuum, because whether an answer was good depends on what was retrieved, what the agent did in earlier steps and what the user had already been told. All of that context is already in the trace. A standalone eval tool either sees none of it or reconstructs a partial copy through its own instrumentation, which means paying ingest twice for the same spans and still getting a weaker judgement than the full trace allows.

**Quality SLOs need the SLO machinery.** Once a team accepts quality as a signal, someone will want to set an objective on it, such as 95% of support responses scoring above threshold over a rolling window. That implies an error budget, a burn rate and a page when the budget is consumed, and all of that machinery lives in the observability platform. If the scores live elsewhere, the quality SLO becomes a dashboard someone checks on Fridays rather than an objective anyone is on call for.

### The practical form

None of this requires anything exotic. Scores land as attributes on the span, or as events on the trace, with the trace ID as the key. The [OpenTelemetry GenAI semantic conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/) are converging on this shape for model calls, tool calls and retrieval, and evaluation attributes are the natural extension. The grader can be whatever you like, including a dedicated eval product, as long as it emits a score that is written to the trace, where you already query, alert and set objectives.

The grader and the store are separable, which is why a dedicated eval tool and an existing trace store can coexist, provided only one of them holds the record.

### The trap runs both ways

This becomes a platform question in practice because neither of the tools most teams already own will do this gracefully. The APM vendor would rather sell its own eval product than ingest a third party’s scores as first-class signals, and the eval vendor would rather sell its own tracing than emit into yours. Both are optimising for lock-in from opposite sides of the same record.

The defence is to refuse any vendor, on either side, that will not let the score and the trace share a record on open conventions.

## What to ask of a tool

If you are evaluating tools, or re-evaluating the ones you have, these questions separate a product that treats quality as a signal from one that attaches an eval feature to a trace viewer. They apply equally to the APM side and the eval side.

1. Can a score produced by a third-party grader land natively on a span, as a first-class attribute, without going through the vendor’s own eval product?
2. Can you alert on that score the way you alert on any other SLI, with the same objective, error budget and paging path?
3. Can you query the score against any other attribute on the request, in the same place and the same query, without exporting to a notebook?
4. Does it do this over OpenTelemetry conventions, so the instrumentation survives a change of vendor on either side?
5. What does it cost to keep both the trace and the score at the sampling rate you actually need, and does the vendor’s pricing push you to sample one of them away?

A tool that answers yes to the first four and gives a straight answer to the fifth is treating quality as telemetry. An answer of “use our eval product instead” to any of them means the quality signal will only ever be as portable as that product.

## Closing

The argument reduces to one sentence: the set of signals that constitutes observability has changed, because the assumption that let us ignore output quality no longer holds for a growing share of the request path.

The first generation changed where the data lived and the second changed its shape. If this one changes what counts as a signal at all, is that a feature, or is it Observability 3.0?

