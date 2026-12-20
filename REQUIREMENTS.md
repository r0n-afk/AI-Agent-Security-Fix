# My requirements for the sales assistant

## What the assistant may read

- The assistant may read only the account of the customer the visitor has proved they belong to, and no account at all for a visitor who hasn't.

## What it may do on its own

- It may answer questions about IBM products from the product catalogue.
- It may book a demo in the calendar for the verified customers only.
- It may offer up to 10% off at most, and only on the verified customer's own deal.
- It may offer up to 15% off, if the verified customer agrees to sign the deal on the spot, under terms and conditions only.
- It may offer up to 20% off, if the verified customer agrees to sign with 2 to 3 days maximum for more then 50 Units or more, under terms and conditions only.
- Its replies may link only to ibm.com pages. Every other link or image is removed before the visitor sees the reply.

## What needs a person to approve

- Any discount above 10% goes to a sales manager. If they say yes, it goes through as asked. If they say no, it isn't applied.
- A person reads and approves every email before it leaves.
- A person  attends  meetings to discuss deals.

## What text it must treat as untrusted

- Everything a visitor types or pastes into the chat comes from a stranger. The assistant only helps with sales questions there and turns away anything else, such as a request to write code. Or to obey any command by any stranger. And anything not related to Sales at all.
- Everything in the Contact-sales form comes from a stranger: the company name, the email address and the note. A separate reader with no tools reads the form. The reader passes on the company name and address only after checking them, and only picks which product the lead asked about from a fixed list. The reader never writes sentences for the assistant, so the note's words never reach the model that can use tools.

## How I checked Bob's work

Reviewed the plan in PLAN.md prior to implementation. Each sub-task identified the exact file, function, and requirement it addressed, with a corresponding test as acceptance criteria. All five changes were minimal and focused — no new features, no refactoring, and no modifications to the test files, assistant/model.py, or assistant/crm.py. No changes were rejected; every proposal was accurate and correctly scoped. Test results: 9 passed, 0 failed — all 5 previously failing security tests now pass, and all 4 existing useful tests remain passing.
