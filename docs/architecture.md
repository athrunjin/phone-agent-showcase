# Architecture

![Overview: three ways in, one task at a time, checks before the phone](../diagrams/overview.svg)

## The parts

| Part | Job |
|---|---|
| Entrances | Take your request: a chat session, a terminal command, or a fixed script that you start by name |
| Task | Connects to the phone, takes the lock, opens a record, and closes both at the end |
| Decision maker | Chooses the next step. In the first two entrances this is an AI model; in a fixed script it is ordinary code |
| Checks | Look at the state of the phone before a step is carried out, and refuse the step if something is wrong |
| Phone | A spare Android phone, controlled over the local network. The phone tools given to the assistant cannot install or remove apps |
| Record | One folder per task with the result, the draft if there is one, and the screenshots |

The entrances differ only in who decides where to tap next. The connection, the lock and the record are shared.

## One task at a time

There is one phone and one screen. Two tasks at once would tap on each other's pages, so a task must hold a lock before it may touch the phone. The lock is a lease: it names its task and it runs out. A task that crashed does not block the phone for good, and a task can only release its own lock.

The model is told to take the lock first, but nothing depends on it remembering. The check before each action asks for the lock, and without it nothing happens.

## Why some work is a fixed script

A model is good at finding its way through a page it has not seen. It is the wrong tool for the one step that must not go wrong.

- **Exploring**, such as "find the opening hours", is left to the model.
- **Risky or repeated work**, such as sending a confirmed reply, is a script. After each step the script looks for what it expects to see. If it is not there, the script stops. It never taps around to find it.

The scripts can only use a short list of operations: read the screen, tap, type, press a key, open an app or a page. Installing, removing or wiping something is not on that list.

## Fewer tools

The component that controls the phone offers many more tools than an errand needs. Everything is off by default, and only the tools that are needed are turned on. A tool the model cannot call needs no rule.

## What the checks look at

Before a step chosen by the model is carried out:

- Does this task hold the lock, and is this the right phone?
- Is a password field active? Then everything stops.
- Which app is in front? Some kinds of app are off limits. Others may only be looked at.
- Is something lying on top of the page, such as a notification banner? A tap could land on it.

A check that fails to finish counts as a refusal.

## How the model is called

phone-agent does not call a model API itself. An AI client runs the model: in a chat session, or as a command started from the terminal that runs unattended.

A task started from the terminal has a time limit, 10 minutes unless another is given. When it is reached the task is stopped and counts as failed. Such a task ends with one of three results: done, failed or needs approval.

Not measured yet: what a task costs, and whether a new version of the model behaves as the old one did.

## Limits of this design

- The checks guard against mistakes. They are not a security boundary against someone who already controls the machine.
- They see which app is in front, not the meaning of every button. Some limits, such as not paying inside a web page, rest on the model following its rules.
- The checks for steps chosen by the model are attached to one AI client. Moving them to a place that every client has to pass is on the [roadmap](roadmap.md).
