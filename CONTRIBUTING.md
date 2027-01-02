# Contributing to Mesh LLM

Testing a fix on a different GPU, improving an installation step, and adding a
regression test are all good ways to get started.

**Write your own issue reports, pull request descriptions, reviews, and comments.**
Read the [AI tool usage policy](AI_POLICY.md) before contributing.

## Find a place to start

For your first pull request, look for open `mesh-llm` issues labeled
[`good first issue`][first]. If the list is empty, browse
[`help wanted`][help] or try reproducing a bug from the
[issue tracker](https://github.com/Mesh-LLM/mesh-llm/issues) on your hardware.

Read the issue thread and search existing pull requests to see if someone
is already working on the problem. If you reproduce a bug, share your setup
and what you observed in the thread.

For a larger change, share the problem and your proposed approach before you
start coding. You can open an issue or ask in
[#mesh-llm on the Goose Discord](https://discord.gg/goose-oss).

[first]: https://github.com/Mesh-LLM/mesh-llm/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22
[help]: https://github.com/Mesh-LLM/mesh-llm/issues?q=is%3Aissue+is%3Aopen+label%3A%22help+wanted%22

## Report a bug

Describe what you expected, what happened, and the shortest way to reproduce
the bug. For inference or networking issues, answer as many of these questions
as you can.

- Which Mesh LLM version or commit, operating system, GPU, and backend did you use?
- Which model and quantization did you run?
- How many nodes were connected? Which ones served the model?
- What command or API request triggered the problem?
- What did the logs show? A short excerpt is usually enough.

Remove credentials, mesh invites, and private prompts before posting.
Report suspected vulnerabilities privately through the affected repository's
security process. For the main project, follow the
[mesh-llm security policy](https://github.com/Mesh-LLM/mesh-llm/blob/main/SECURITY.md).

## Open a pull request

1. Fork the repository and create a branch for one focused change. Check its
   README and contribution guide for setup instructions. For `mesh-llm`, see
   the [build and test guide](https://github.com/Mesh-LLM/mesh-llm/blob/main/CONTRIBUTING.md).
2. Add or update tests for behavior changes and update any affected docs.
   Run the checks relevant to your change. For a bug fix, try the same steps
   before and after the fix.
3. Explain the problem, why the change works, and how you checked it. Link
   related issues and mention any limits to your testing, such as hardware
   you couldn't try. [Disclose any AI-generated code, tests, or docs](AI_POLICY.md#using-ai-in-a-contribution).
4. Answer reviewers yourself. You're responsible for the whole change,
   including any AI-generated code. If you need help testing on another
   backend or reproducing a failure, say what would help.
