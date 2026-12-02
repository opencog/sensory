Llama and chat interfaces
=========================
** December 2026 **

Two tasks to examine, here:
* Better chat interfaces
* Better LLM interfaces

The current chat demo is located in `examples/ollama-bot.scm` and it
works.

The current chat interface runs over IRC, and that's OK, but perhaps
a web chat would be better.

The current LLM interface just connects to ollama via sock calls, but
perhaps native calls to llama.cpp would be  better.

Chat interfaces
---------------
The `cogserver` already has a websocket endpoint. It currently exposes
scm, python and other shell interaces. It would make sense to also
expose a `chat` interface. However, there is no native chat shell to
plug in here. Instead, the interface should appear in the AtomSpace:
an endpoint that can be read and written. That endpoint should resemble
the existing sensory interfaces. Hmm.
