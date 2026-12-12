# Todo app constitution

The principles every spec, plan and task in this project must follow.
This one is almost finished. There are two gaps for you to fill in (block 5a).
Then give the whole text to `/speckit-constitution`.

## 1. Behaviour first
No feature without acceptance criteria. Every requirement is written so that a test
can pass or fail on it.

## 2. Keep it small
Build only what the spec asks for. No accounts, no cloud services, no extra features.

## 3. Runs on any laptop
The app is JavaScript (ES modules) on Node, with no build step and no Docker. The web page is plain
HTML and JavaScript, with no framework. Data is stored locally, in a file.

## 4. Clear errors
Invalid input gets a 4xx status and a message that says what was wrong.
An unknown id gets a 404. The app never crashes on bad input.

## 5. Tests are the referee
`npm test` runs once and exits. A change is finished when all tests pass.
`npm start` runs the app.
A failing test is never deleted or weakened to make it pass.

## 6. How we know an endpoint works
>>> GAP: As a tester, what must be true for every endpoint before you believe it works? Write the rule here. <<<

## 7. Your own principle
>>> GAP: Add one principle that matters to you. What have you seen go wrong in real projects? <<<
