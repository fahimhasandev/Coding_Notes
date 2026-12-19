---
up: []
related: []
created: 2026-12-18
URL: https://master.dev/courses/prompt-engineering/what-is-prompt-engineering/
---
## What is prompting?

## LLM
- Pattern predictors that generate one token at a time
- Token by token generation means no "planning ahead"
- Works like autocomplete
- LLMs are **non-deterministic**

**Deterministic** meaning they always produce the same output for a given input
**Non-deterministic** means produce different outputs for the same input.

What limitation do LLM's have regarding their training data, and how does this affect their reliability?
- LLM's are trained on data collected up to a certain cutoff data.
- many LLM's now have multi-modality features like internet searching that allow them to find then information after knowledge cutoff date.

What is the fundamental mechanism by which Large Language Models (LLMs) generate text?
- LLMs are pattern predictors that generate one token at a time. They predict the next most likely token based on the input provided, with no planning ahead. This means LLMs only "think" while they are typing, generating each token sequentially.

## Temperature and Top p 

What happens when the temperature parameter is set to 0 in a Large Language Model?
- When temperature is set to 0, the LLM becomes essentially deterministic and will always pick the next most likely token. It provides the most predictable and consistent output.

For what types of tasks should you use a lower temperature setting in an LLM, and why?
- Lower temperature settings are better for factual tasks, code generation, and data extraction. This is particularly important for applications in healthcare or banking where you want the LLM to behave very specifically and avoid making assumptions or guessing low-percentage tokens.

Token Limits & Context Windows:
- Token are roughly .75 words, but not always
-  Cumulative tokens = input + output history
-  Context window - maximus token the model can 'remember'
- When you hit limits, oldest context drops off silently


## System Message:
- The invisible "personality" behind every AI interaction
- set by the provider (OpenAI, Anthropic, GitHub, Custor etc)
- Takes up part of you context window
- Why the same modal acts differently in different tools


What is the approximate relationship between tokens and words in Large Language Models?
- Tokens are roughly 0.75 words, but not always. This ratio doesn't hold true for code or punctuation. Tokens are to LLMs what words are to humans - they are how LLMs understand and process language. Words are broken down into token IDs that the LLM ingests to understand input.


How do Large Language Models maintain conversation history if they technically have no memory?
- LLMs maintain conversation history through their context window by sending cumulative tokens (input and output history) with every chat message. For example, when asking a follow-up question, all previous messages and responses are sent along with the new message in the background, even though users don't see this happening.


What happens when an LLM reaches its context window token limit during a conversation?
When the token limit is reached, the oldest context drops off silently without notification. This means the earliest parts of the conversation will be forgotten first, which can cause the model to lose important initial instructions or context that was provided at the beginning of the conversation.













