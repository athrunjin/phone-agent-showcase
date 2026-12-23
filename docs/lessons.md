# Lessons

Things that went wrong, or that we found could go wrong, and what changed.

### 1. A check that times out may let the action through
The AI client we use runs our check before each action. If the check takes too long, the client goes ahead. That is the opposite of what a safety check should do.
**Now:** the check has its own, shorter deadline and refuses when it is reached. Find out what your framework does on a timeout before you rely on it.

### 2. The screen changes between the check and the tap
Reading a screen takes a few seconds. In that time a banner can slide in, and the tap lands on the banner.
**Now:** the most sensitive steps look again right before the tap. The gap is smaller, not gone.

### 3. Real devices disagree with your test data
Password fields inside web pages did not show up where native ones do, so a check that worked in our tests saw nothing in the browser. It came out in the acceptance run on the real phone.
**Now:** each stage ends with a list of checks on the real phone, and test data is taken from real screens where possible.

### 4. Stop at a focused password field, not at a password page
Recognising every login page is hopeless. Asking the system whether the active input field is a password field is simple, and it covers web pages too (see lesson 3).

### 5. Notifications are not a mailbox
A notification keeps only the last few messages of a conversation. When many arrive at once, the older ones are gone.
**Now:** the reader notices when nothing it sees connects to what it saw before, and says that messages may be missing. An honest gap is better than a complete-looking list.

### 6. "Did it send?" has three answers
Treating "I do not know" as "no" leads to sending twice.
**Now:** uncertain is a state of its own. It is never retried automatically.

### 7. Tests can hurt the machine they run on
A unit test passed a made-up process number to code that stops a group of processes. The number was read as "every process of this user", and all of them got the signal.
**Now:** the code only signals processes it started itself, and the test suite blocks dangerous numbers.

### 8. Rules in a prompt are a wish
A model follows a rule most of the time. "Most of the time" is not enough for a lock or a password field, so those limits moved from the prompt into the check.
**Rule of thumb:** when a rule matters, make the tool refuse. Keep the prompt for judgement.
