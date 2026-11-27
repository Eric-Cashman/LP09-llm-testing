# Learning Practice: Enhancing Testing with Large Language Models

## Topics

- Large language models in software testing
- Human and AI collaboration
- Prompt context and specificity
- AI-assisted test design
- Evaluating AI-generated test ideas
- Hallucinations and unsupported assumptions

## Learning Objectives

- Identify ways an LLM can assist with software testing.
- Compare the results of vague and detailed prompts.
- Provide relevant requirements and context in a prompt.
- Evaluate AI-generated tests for accuracy and usefulness.
- Identify missing requirements, vague results, and unsupported assumptions.
- Use human judgment to improve AI-generated test ideas.

## The Product

You will use an LLM to help design tests for North Vacation Booking.

The application has the following requirements:

- A reservation must be between 1 and 31 nights.
- A reservation must include between 1 and 12 guests.
- The price is $200 per night.
- Each valid reservation includes a one-time $50 cleaning fee.
- Each guest over five costs an additional $25 per night.
- The check-in date must occur before the checkout date.
- The checkout date is not counted as a reserved night.
- All requested nights must be available.
- Invalid booking information produces an error.
- Unavailable dates produce an unavailable error.

You are responsible for reviewing and verifying everything produced by the LLM.

## Step 1: Create Your Own Test Ideas

Before using an LLM, create at least **five test ideas** from the requirements.

Include:

- The requirement being tested
- The input or action
- The expected result

<details>
<summary>Step 1: My Test Ideas</summary>

| Requirement | Input or Action | Expected Result |
| ----------- | --------------- | --------------- |
| A reservation must be between 1 and 31 nights | Book 1 night with 2 guests | Booking accepted; total is $250 ($200 + $50 cleaning fee) |
| A reservation must be between 1 and 31 nights | Book 32 nights with 2 guests | Error: invalid booking; no reservation created |
| A reservation must include between 1 and 12 guests | Book 3 nights with 13 guests | Error: invalid booking; no reservation created |
| Each guest over five costs an additional $25 per night | Book 3 nights with 6 guests | Booking accepted; total is $725 ($600 + $50 + $75 for the 6th guest) |
| Each valid reservation includes a one-time $50 cleaning fee | Book 10 nights with 2 guests | Booking accepted; total is $2,050 (cleaning fee charged once, not per night) |
| The check-in date must occur before the checkout date | Check-in and checkout both set to the same date | Error: invalid booking; no reservation created |
| The checkout date is not counted as a reserved night | Check-in Jun 10, checkout Jun 13, 2 guests | 3 nights billed; total is $650 |
| All requested nights must be available (unavailable dates produce an unavailable error) | Jun 10–13 is already booked; request Jun 12–14 | Unavailable error; no reservation created |

</details>

## Step 2: Use a General Prompt

Give an LLM the following prompt:

```text
Create tests for a vacation booking application.
```

Save the complete response.

Review the response and identify:

- Test ideas that are useful
- Test ideas that are too vague
- Ideas that are not supported by the requirements
- Important requirements the response missed
- Expected results that are unclear or incomplete

<details>
<summary>Step 2: Evaluation of the General Prompt Response</summary>

Prompt used: "Create tests for a vacation booking application."

Full response saved in: 02-general-prompt-response.md

| AI-Generated Idea | Useful, Vague, Unsupported, or Incorrect | Explanation |
| ----------------- | ---------------------------------------- | ----------- |
| Back-to-back booking: check-in on the existing booking's checkout day is available | Useful | Matches "the checkout date is not counted as a reserved night" and has a specific expected result (true) |
| Overlap cases: overlaps start, overlaps end, contained within, encloses existing | Useful | Tests "all requested nights must be available" with clear true/false results |
| Rejects check-out on or before check-in | Useful | Matches "check-in must occur before checkout"; covers both equal and reversed dates |
| Throws for zero or negative nights | Useful | Relates to the 1-night minimum, but it only checks that an error occurs and never tests the 31-night maximum |
| Total = (200 × 3 + 50) × 1.10 = 715 | Incorrect | Adds a 10% tax that isn't in the requirements. With the actual rules, 3 nights is $650 |
| Applies a percentage discount before tax | Unsupported | Discounts and tax don't exist in the requirements |
| Rounds to 2 decimal places (99.99 rate, 8.75% tax) | Unsupported | The rate is fixed at $200 and there is no tax, so this tests a rule that doesn't exist |
| Rejects check-in in the past | Unsupported | The requirements say nothing about past dates |
| Payment declined, timeout and retry without double-charging | Unsupported | The requirements have no payments |
| Refund policy by days before check-in (100% / 50% / 0%) | Unsupported | Cancellations and refunds aren't in the requirements, and the percentages were invented |
| Idempotent booking with same key; refund if the save fails | Unsupported | Not in the requirements |
| API: 401 without auth, 403 on someone else's booking | Unsupported | No authentication or user accounts are described |
| API: returns 409 when dates conflict; returns 201 on success | Vague | The test bodies are empty comments ("seed a booking first", "happy path") with no inputs or expected values. The requirements also never mention HTTP status codes |
| Component test: shows an error when check-out is before check-in | Vague | The expected message ("check-out must be after") is invented and the real wording is unspecified |
| E2E: user books a vacation (Maui, card number, "Booking confirmed") | Unsupported | Assumes a destination search, a card payment form and a confirmation page, none of which are required |
| Edge cases: concurrency, time zones, currency, leap years, accessibility, security | Vague | Listed as one-line topics with no inputs or expected results. Time zones and currency are unsupported, while the leap year idea is plausible but too vague to run |

</details>

## Step 3: Create a Contextual Prompt

Write a new prompt that gives the LLM enough information to produce more useful test ideas.

Your prompt must include:

- The role you want the LLM to perform
- A clear testing task
- The North Vacation Booking requirements
- The testing techniques or risks it should consider
- The number of test ideas you want
- The information each test idea should contain
- A direction not to invent unsupported requirements

Your prompt should clearly demonstrate:

- **Mindset:** You remain responsible for the testing decisions.
- **Technique:** Your instructions clearly describe the requested task and output.
- **Context:** You provide the application requirements needed to complete the task.

Save your prompt and the complete response.

```text
You are a software QA analyst helping me design tests for a vacation booking application called North Vacation Booking. I am the tester and remain responsible for all testing decisions, so your output is a draft that I will review and verify.

Task: Create 12 test ideas for the booking rules below. Use boundary value analysis, equivalence partitioning, and pricing-calculation checks, and also consider date-overlap and availability risks.

Requirements:
- A reservation must be between 1 and 31 nights.
- A reservation must include between 1 and 12 guests.
- The price is $200 per night.
- Each valid reservation includes a one-time $50 cleaning fee.
- Each guest over five costs an additional $25 per night.
- The check-in date must occur before the checkout date.
- The checkout date is not counted as a reserved night.
- All requested nights must be available.
- Invalid booking information produces an error.
- Unavailable dates produce an unavailable error.

For each test idea, provide: an ID, the requirement being tested, preconditions, the exact input, and the exact expected result. For pricing tests, show the calculation.

Use only the requirements above. Do not invent requirements such as payments, logins, refunds, or taxes. If something is not specified, write "unspecified" instead of guessing.
```

Full response saved in: 03-contextual-prompt-and-response.md

## Step 4: Evaluate the Contextual Response

Review the response generated from your contextual prompt.

For each test idea, decide whether to:

- Accept it
- Revise it
- Reject it

Explain your decision.

Check whether:

- The inputs follow the requirements.
- The expected results are specific.
- Pricing calculations are correct.
- Boundary values are correct.
- The test can actually be performed.
- The LLM introduced unsupported assumptions.
- Any requirements are still missing from the tests.

<details>
<summary>AI response review table</summary>

Prompt and full response saved in: 03-contextual-prompt-and-response.md

| AI-Generated Idea | Accept, Revise, or Reject | Reason | Required Correction |
| ----------------- | ------------------------- | ------ | ------------------- |
| AI-TC-01: 1 night, 1 guest, total $250 | Accept | Lower nights boundary; 200 + 50 = 250 is correct | None |
| AI-TC-02: 31 nights, 5 guests, total $6,250 | Revise | Boundary and math are correct (6,200 + 50), but with exactly 5 guests it never exercises the surcharge at the 31-night limit | Optionally add a 31-night run with 6 guests: 6,200 + 50 + (1 × 25 × 31) = $7,025 (AI-TC-10 already covers 12 guests) |
| AI-TC-03: 32 nights, 2 guests, invalid-booking error | Accept | Upper boundary + 1; Mar 1 to Apr 2 really is 32 nights. Expected result is specific (no reservation created) | None |
| AI-TC-04: Check-in = checkout, 2 guests, error | Accept | Valid check of "check-in must occur before checkout" | None |
| AI-TC-05: Checkout before check-in, error | Revise | Precondition "Dates are available" is vague, so the test can't be run exactly as written | Replace with "2027-03-10 through 2027-03-12 are available" |
| AI-TC-06: 0 guests, error | Accept | Lower guest boundary below 1; specific expected result | None |
| AI-TC-07: 12 guests, 1 night, $425 | Accept | Upper guest boundary; 200 + 50 + (7 × 25) = 425 is correct | None |
| AI-TC-08: 13 guests, error | Accept | Upper guest boundary + 1 | None |
| AI-TC-09: 6 guests, 2 nights, $500 (plus 5-guest run, $450) | Revise | Both totals are correct, but two inputs are bundled into one test, so a failure wouldn't show which one broke | Split into two test cases: 5 guests = $450 and 6 guests = $500 |
| AI-TC-10: 31 nights, 12 guests, $11,675 | Accept | Combined maximum; 6,200 + 50 + (7 × 25 × 31 = 5,425) = 11,675 is correct, and it checks that the cleaning fee is charged once | None |
| AI-TC-11: Existing booking Jun 10–14 (checkout 15); new Jun 15–18, $650 (plus mirror run) | Revise | Correct: the checkout day isn't a reserved night and 3 nights + 50 = 650. The "mirror run" is again bundled into the same test | Split the mirror run (Jun 7–10) into its own case |
| AI-TC-12: Existing booking Jun 10–14; new Jun 14–17, unavailable error | Revise | Correctly rejects because the night of Jun 14 is reserved, but it claims this error is "distinct from" the invalid-booking error, which the requirements imply but don't state | Reword to "an unavailable error is shown" and note that error wording and type are unspecified |

</details>

## Step 5: Compare the Prompts

Compare the results of the general prompt and your contextual prompt.

Include:

- Which prompt produced more useful test ideas
- How adding requirements changed the response
- One weakness found in the general response
- One weakness that remained in the contextual response
- One test idea the LLM suggested that you had not considered
- One test idea you created that the LLM missed

### Which prompt produced more useful test ideas
The contextual prompt did. Most of its 12 tests could be run as written, with exact inputs and prices. In the general response, only the availability and date-validation tests matched the requirements. Most of the rest were about payments, refunds, and logins, which the application doesn't have.

### How adding requirements changed the response
Once I supplied the rules, the output moved from generic software tests to ones built around my application: boundary values (31/32 nights, 0/1/12/13 guests), the $25 guest surcharge starting at the sixth guest, and the one-time cleaning fee. It also showed its price calculations and wrote "unspecified" instead of guessing, which the general response never did.

### One weakness found in the general response
It invented requirements. For example, it assumed a 10% tax and expected a total of $715 for 3 nights, but the correct total under the real rules is $650. It also added discounts, refunds and payment handling that don't exist in the requirements.

### One weakness that remained in the contextual response
It only tested numeric boundaries and left several important cases as "follow-up" suggestions instead of writing them out: a stay that fully contains an existing booking, a stay inside one, identical dates, and one unavailable night in the middle. It also bundled two inputs into one test in AI-TC-09 and AI-TC-11, and it assumed the unavailable error is a separate type from the invalid-booking error.

### One test idea the LLM suggested that I had not considered
The LLM suggested the comparison run in AI-TC-09: testing 5 guests ($450) alongside 6 guests ($500) to prove the fifth guest adds no surcharge. It also raised the question of which error should appear when a request is both invalid and on unavailable dates, which I had not considered.

### One test idea I created that the LLM missed
My test that a 10-night stay with 2 guests costs $2,050 shows the cleaning fee is charged once and not per night. The LLM's AI-TC-10 only touched this in a 31-night case.


## Step 6: Create the Final Test Cases

Using your own ideas and any useful AI suggestions, create at least **five final test cases**.

Every test case must be reviewed and corrected by you.

Include:

- Test case ID
- Requirement being tested
- Preconditions
- Inputs or actions
- Expected result
- Source of the idea

For the source, use one of the following:

- Human-generated
- AI-generated and verified
- AI-generated and revised

<details>
<summary>Final test case table</summary>

| Test Case ID | Requirement | Preconditions | Inputs or Actions | Expected Result | Source |
| ------------ | ----------- | ------------- | ----------------- | --------------- | ------ |
| TC-01 | 1–31 nights (lower boundary); $200 per night; $50 cleaning fee | 2027-03-10 is available | Check-in 2027-03-10, checkout 2027-03-11, 2 guests | Booking accepted for 1 night. Total = 200 + 50 = $250 | Human-generated |
| TC-02 | 1–31 nights (upper boundary + 1); invalid booking produces an error | 2027-03-01 through 2027-04-01 are available | Check-in 2027-03-01, checkout 2027-04-02 (32 nights), 2 guests | Invalid-booking error; no reservation is created | Human-generated |
| TC-03 | 1–12 guests (upper boundary + 1) | 2027-03-10 through 2027-03-12 are available | Check-in 2027-03-10, checkout 2027-03-13, 13 guests | Invalid-booking error; no reservation is created | Human-generated |
| TC-04 | One-time $50 cleaning fee | 2027-03-10 through 2027-03-19 are available | Check-in 2027-03-10, checkout 2027-03-20 (10 nights), 2 guests | Booking accepted. Total = (10 × 200) + 50 = $2,050 (cleaning fee charged once) | Human-generated |
| TC-05 | Checkout date is not counted as a reserved night | 2027-06-10 through 2027-06-12 are available | Check-in 2027-06-10, checkout 2027-06-13, 2 guests | 3 nights billed, not 4. Total = (3 × 200) + 50 = $650 | Human-generated |
| TC-06 | 1–12 guests (upper boundary); guests over five cost $25 per night | 2027-03-10 is available | Check-in 2027-03-10, checkout 2027-03-11, 12 guests | Booking accepted. Total = 200 + 50 + (7 × 25 × 1) = $425 | AI-generated and verified |
| TC-07 | Guests over five cost $25 per night (no surcharge at exactly 5) | 2027-03-10 and 2027-03-11 are available | Check-in 2027-03-10, checkout 2027-03-12, 5 guests | Booking accepted. Total = (2 × 200) + 50 = $450 | AI-generated and revised |
| TC-08 | Guests over five cost $25 per night (first guest over five) | 2027-03-10 and 2027-03-11 are available | Check-in 2027-03-10, checkout 2027-03-12, 6 guests | Booking accepted. Total = (2 × 200) + 50 + (1 × 25 × 2) = $500 | AI-generated and revised |
| TC-09 | All pricing rules combined at the maximums | 2027-03-01 through 2027-03-31 are available | Check-in 2027-03-01, checkout 2027-04-01 (31 nights), 12 guests | Booking accepted. Total = 6,200 + 50 + (7 × 25 × 31 = 5,425) = $11,675 | AI-generated and verified |
| TC-10 | Check-in must occur before checkout | 2027-03-10 through 2027-03-12 are available | Check-in 2027-03-12, checkout 2027-03-10, 2 guests | Invalid-booking error; no reservation is created | AI-generated and revised |
| TC-11 | Checkout date is not counted; all requested nights must be available | An existing reservation covers the nights of 2027-06-10 through 2027-06-14 (checkout 06-15); 06-15 to 06-17 are free | Check-in 2027-06-15, checkout 2027-06-18, 2 guests | Booking accepted with no conflict. Total = (3 × 200) + 50 = $650 | AI-generated and revised |
| TC-12 | All requested nights must be available; unavailable dates produce an unavailable error | Same existing reservation as TC-11 (nights of 06-10 through 06-14) | Check-in 2027-06-14, checkout 2027-06-17, 2 guests | Unavailable error; no reservation is created; existing reservation unchanged | AI-generated and revised |

</details>

## Step 7: Reflect on Human and AI Responsibilities

Answer the following questions:

1. What did the LLM help you complete more quickly?
2. What information did the LLM misunderstand, overlook, or invent?
3. What knowledge did you need to evaluate its response?
4. What could happen if a tester used the response without reviewing it?
5. Which testing decisions should remain the responsibility of the tester?

### 1. What did the LLM help you complete more quickly?
The LLM produced a full set of 12 structured test ideas in seconds, with preconditions, inputs, expected results and the price math written out. It also listed boundary values and overlap scenarios that would have taken me longer to enumerate by hand, and it flagged unspecified behavior such as error wording and date format. This gave me a draft to check instead of a blank page.

### 2. What information did the LLM misunderstand, overlook, or invent?
With the general prompt, it invented requirements that don't exist: a 10% tax (producing an expected total of $715 instead of the real $650), discounts, refunds with made-up percentages, payments, authentication and a Maui search flow. It also missed the 31-night limit, the 12-guest limit, and the guest surcharge. With my contextual prompt, it stayed within the requirements, but it assumed the unavailable error is a different type from the invalid-booking error, bundled two inputs into single tests (AI-TC-09 and AI-TC-11), and left some overlap cases as "follow-ups" instead of writing them as tests.

### 3. What knowledge did you need to evaluate its response?
I needed to know the actual requirements well enough to spot ideas that weren't in them, like the tax and refunds. I needed to compute the price formula myself (nights × $200 + $50 + guests over five × $25 × nights) to check each total. I also needed testing knowledge: boundary value analysis (31 vs 32 nights, 12 vs 13 guests), how the checkout day works for back-to-back bookings, and that a test should check one thing so a failure is easy to diagnose.

### 4. What could happen if a tester used the response without reviewing it?
They could write tests for features that don't exist, such as tax or refunds, and waste time or report false failures. They could also encode wrong expected results (the $715 total) so that a correct application fails the test, or a buggy one passes. Missing coverage would go unnoticed too, such as the guest limits and the surcharge, so real pricing or booking bugs could ship to customers who then pay the wrong amount or get double-booked.

### 5. Which testing decisions should remain the responsibility of the tester?
The tester should decide what the requirements actually say and what is unspecified, which tests are worth running and how many, what the correct expected results are, which risks matter most, and when something needs clarification from the team (such as the error types or invalid input handling). The tester also decides whether the tests are accurate enough to rely on, and is accountable for the results. The LLM can suggest, but it can't be responsible for the testing.

## What to Submit

1. Create and initialize a GitHub repository.
2. Commit and push your work to the repository.
3. Make sure the repository is public. Private repositories will not receive credit.
4. Submit the URL on canvas

## AI Transparency

AI was used to help create and clean up this file.

I used Claude throughout this assignment. Claude ran the general and contextual prompts, and helped draft my test ideas, evaluation tables, comparison, final test cases and reflection. I reviewed the drafts, recalculated the prices, and edited them.