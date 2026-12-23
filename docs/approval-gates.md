# Approval gates

![Approval gates: look, draft, or confirm twice](../diagrams/approval-gates.svg)

## Four kinds of action

| Kind | Examples | What happens |
|---|---|---|
| Looking | Open, scroll, search, read, take a screenshot | Done directly |
| Visible to others | Post, comment, like, follow, submit a form, accept terms, call | Stops at a draft with a screenshot. You do the last step yourself, or not |
| Confirmed reply | Answer a private message in one chat app | Sent by a script after two gates |
| Never | Pay, order, log in, register, type a password or a code | Stops and leaves it to you |

The second row is wide on purpose. A "like" looks harmless, but another person can see it, and it cannot be fully taken back.

## The two gates of a reply

**Gate 1: you confirm the draft.** You see the text, the recipient and a screenshot. One confirmation covers one message. If a single character changes, it is a new draft and you are asked again.

The conversation is not opened before this point. Opening it could already show the other person that the message was read.

**Gate 2: the permission prompt.** The command that sends is shown to you with the recipient and the full text. It comes from the program, not from the model's own description of what it is about to do.

## After the second gate

The script does not trust what was true a minute ago. It opens the conversation and checks again:

- Is this the same conversation?
- Is the message being answered still the last one? If something new has arrived, it stops.
- Is the text in the input field exactly the confirmed text?

Then it taps "send" once and looks for the result. There are three outcomes, not two:

| Outcome | Meaning |
|---|---|
| Sent | The message was seen in the conversation |
| Not sent | It stopped before tapping |
| Uncertain | It tapped, but could not see the result |

"Uncertain" is never retried. Sending twice is worse than asking you to look at the phone.

## No answer is not a yes

Silence, a timeout, an error in a check and a screen that is not recognised all lead to the same place: nothing is sent.

## What the gates cannot do

- A prompt proves that it was shown, not that it was read. Someone who clicks "allow" by habit gets no protection from it. This is why prompts are kept rare.
- Gate 1 is a rule that the model follows. Gate 2 is enforced by the tools.
- The gates do not judge whether a message is wise. That stays with you.
