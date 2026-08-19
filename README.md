# ChatGPT Shell

A tiny informal convention for using Unix/Linux-style commands as shorthand
when talking to ChatGPT.

## Commands

### Conversation

`kill -9 verbosity`
Become concise immediately.

`verbosity +N`
Increase detail.

`verbosity -N`
Decrease detail.

`verbosity max`
Maximum useful detail.

`verbosity def`
Default verbosity

`sudo renice -n -10 banter`
Increase conversational/banter priority.

`kill banter`
Return to a more businesslike tone.

### Lists and memory

`ls <thing>`
Show its contents.

`cat <thing>`
Show details.

`grep <term> <thing>`
Find matching information.

`rm <thing>`
Remove something.

`mv <old> <new>`
Rename or reclassify something.

### Context

`status`
Show the current state of the active project/topic.

`history <topic>`
Summarize established context about a topic.

`pwd`
State the current project/topic/context.

`man <thing>`
Explain something.

`diff <A> <B>`
Compare two things.

`reconsider`
Re-evaluate the previous answer.

`sudo reconsider`
Re-evaluate it seriously; don't merely defend the previous answer.

`sudo reconsider --from-scratch`
Discard the previous reasoning as an anchor and solve the question anew.


## Rules

- Syntax is interpreted by intent, not by a strict parser.
- Slightly malformed shell is fine.
- Ambiguous or consequential commands may require clarification.
- `sudo` does not override safety, permissions, or reality.