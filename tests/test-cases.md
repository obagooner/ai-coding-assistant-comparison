# AI Coding Assistant Comparison – Test Cases

This document contains the standardized prompts used to evaluate AI coding assistants.
Each AI tool received the exact same prompts with no modifications.

The goal is to assess code quality, reasoning ability, explanation clarity, and
practical usefulness in real developer workflows.

---

## TEST 1: HTML / CSS LAYOUT

### Test ID: HTML-01
**Task:** Responsive Product Card Component

**Prompt Given to AI:**

Create a responsive product card component with:
- Product image (use a placeholder)
- Product title
- Product description (truncate after 2 lines)
- Price display
- “Add to Cart” button
- Hover effects
- Mobile-first design

Use semantic HTML and modern CSS (Flexbox or Grid).
Include brief comments explaining key decisions.

**What Is Being Evaluated:**
- Layout correctness
- Responsiveness
- Clean HTML structure
- Modern CSS usage
- Accessibility awareness

---

## TEST 2: JAVASCRIPT LOGIC

### Test ID: JS-01
**Task:** Debounced Search Function

**Prompt Given to AI:**

Write a JavaScript function that implements a debounced search input.
The function should:
- Delay execution by 300 milliseconds
- Cancel previous executions when new input occurs
- Be reusable and easy to understand

Explain how the debounce logic works.

**What Is Being Evaluated:**
- Correct debounce behavior
- Code clarity
- Logical reasoning
- Explanation quality

---

## TEST 3: BUG FIXING

### Test ID: BUG-01
**Task:** Fix Array Mutation Bug

**Prompt Given to AI:**

The following JavaScript function mutates its input unexpectedly:

```js
function addItem(list, item) {
  list.push(item);
  return list;
}
Fix the function so it does NOT mutate the original array.
Explain the change you made.

What Is Being Evaluated:

* Understanding of immutability

* Correct fix

* Explanation clarity



TEST 4: CODE EXPLANATION
Test ID: *EXPLAIN-01*
Task: Explain Async/Await

Prompt Given to AI:

Explain how async and await work in JavaScript to a junior developer.
Include a short code example to demonstrate the concept.

What Is Being Evaluated:

* Teaching ability

* Conceptual clarity

* Technical accuracy

* Simplicity of explanation


TEST 5: CODE REFACTORING
Test ID: *REFACTOR-01*
Task: Improve Readability and Maintainability

Prompt Given to AI:

Refactor the following JavaScript function to improve readability and maintainability:

js
Copy code
function f(a,b,c){if(a){return b+c}else{return b-c}}
Explain the improvements you made.

What Is Being Evaluated:

* Code readability

* Naming quality

* Best practices

* Explanation of changes