# Mesh LLM AI tool usage policy

**All comments on Mesh LLM issues and pull requests must be human-written.**
The same rule applies to bug reports, issue descriptions, pull request
descriptions, and reviews. Do not use AI to draft, rewrite, or post these
messages for you.

You're responsible for every change you submit, even if AI wrote the code.
That's why reviewers need to hear directly from you. Be ready to explain
why you chose a fix, show how you tested it, and address any problems it
introduces. A short answer in your own words is enough. It's fine to say
you're unsure or to ask for help.

## Language tools and model output

You can use spellcheck, dictation, or translation to communicate your own
words. Check that the result preserves your meaning.

Sometimes the model's output is the bug. You can quote it as evidence.
Label it as model output, remove private data, and describe in your own words
what you expected and what went wrong.

## Using AI in a contribution

You can use AI privately to explore the codebase, understand an error, or
think through test cases. You don't need to disclose that kind of learning.
You never need an AI tool to contribute.

You may include AI-generated code, tests, or documentation in a pull request
if you meet all three requirements.

1. Review every change yourself. Be ready to explain and maintain it.
2. Test the code and verify any claims, examples, or references.
3. Explain in the pull request which parts AI helped produce and how you
   checked them.

For example, if a tool generated a test for a peer disconnecting during
inference, tell reviewers whether the test failed before your fix and passed
afterward. Only report results you observed yourself.

Keep credentials, private prompts, mesh invites, and other people's data out
of AI tools.

If you use AI to help review a change, verify any concerns yourself and make
your own review decision.

## How we handle concerns

Maintainers may ask you to explain a change, show how you tested it, or
rewrite a message in your own words. They may close issues or pull requests
that don't follow this policy. Focus feedback on the work and avoid guessing
whether someone used AI based on their writing style.

See [Contributing to Mesh LLM](CONTRIBUTING.md) for how to get started.
