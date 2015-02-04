.DRAFT

These are notes about technical debt, which will probably never be removed.

API
====

    public void perform(GraphRewrite event, EvaluationContext evCtx)

Why do we need both event and evaluation context? I think we don't, they could be merged.
What is an "event"? The name doesn't fit.

    GraphContext#setOptions()

What is this? Is it really related to graph?


Metadata
========

    Object cat = event.getRewriteContext().get(RuleMetadata.CATEGORY);

What does it do in `RewriteContext`? That should be bound to `Rule(Provider)`, not a context.
More, this metadata needs the executor to run, wheares other like `getExecuteAfter()` don't.