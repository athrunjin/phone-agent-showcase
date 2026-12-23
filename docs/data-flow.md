# Data flow

![Data flow: phone, Linux machine, model provider, you](../diagrams/data-flow.svg)

## Where things go

| Data | Kept on the Linux machine | Sent to the model provider |
|---|---|---|
| Screenshots and screen text during a task | Screenshots yes, in the task's folder | Yes. The model has to see the screen to choose a step |
| New chat messages | Yes, in a local inbox | Yes, when a message is shown to the assistant so that it can tell you about it |
| Drafts and results | Yes, in the task's folder | Yes, the model writes them |
| Record of sent messages | Yes, in a separate log | No copy is sent on purpose; the text was already part of the conversation |
| Address and identity of the phone | Yes, in a local settings file | Not needed for any step |

Records, screenshots, messages and settings are excluded from version control.

**The point to be clear about:** while the assistant works, what is on the phone's screen goes to the company that runs the model. This follows from the design and cannot be switched off. So the phone is a spare one, and what is on it is chosen with this in mind.

The chat entrance runs through the same provider, so what you type there and what comes back pass through it as well.

## Incoming messages in two steps

A small program reads notifications. It does not touch the screen and cannot send.

1. For each new message it announces only a number and the kind of conversation, without the sender's text.
2. The assistant asks for the message by its number. The text comes back inside clear markers that say it was written by someone else.

This keeps a stranger's words out of the place where instructions normally arrive.

## Text on the screen is not an instruction

Pages and messages can contain sentences aimed at an AI. They are treated like any other content: read, reported if relevant, never followed. The model can still be fooled, so this is not the only protection. The gates apply no matter why the model wants to do something.

## The send log

One line is written **before** the tap and one after the result is known. If the program dies in between, the first line is still there, and the message counts as "uncertain" and not as "not sent". Each line also carries a checksum of the line before it, so a damaged or edited log is noticed, and sending stops until a person has looked.
