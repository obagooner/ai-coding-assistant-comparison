AI Coding Assistant Comparison

Overview

This project is a structured, evidence‑based comparison of multiple AI coding assistants (ChatGPT, DeepSeek, and Claude) using identical prompts across defined technical categories. Rather than focusing on opinions or marketing claims, the goal is to evaluate how these tools actually behave when faced with realistic developer tasks.

## Screenshots

### AI Coding Assistant Selector – UI Overview
![Selector UI](./assets/screenshots/selector-ui.png)

### Task Selection & Recommendation Output
![Selector UI State](./assets/screenshots/selector-ui-1.png)

### Alternate Recommendation Scenario
![Selector UI Extended](./assets/screenshots/selector-ui-11.png)


The repository is designed to be auditable, reproducible, and useful to:

Hiring managers assessing technical judgment

Developers choosing AI tools

Writers or researchers analyzing AI behavior in coding workflows

Why This Project Exists

AI coding tools are often evaluated anecdotally (“this one feels better”). This project instead asks:

What happens when different AI models receive the same prompt, under the same constraints, and are evaluated against the same criteria?

The result is not a winner‑takes‑all ranking, but a clearer picture of strengths, tradeoffs, and failure modes.

Methodology

Identical Prompts: Each AI received the same prompt with no wording changes.

Timed Responses: Response time was recorded when possible.

Raw Preservation: Responses were preserved with minimal editing.

Post‑hoc Scoring: Scoring was applied after collection to avoid bias.

Evaluation Principles

Correctness over verbosity

Respect for prompt scope

Code quality and maintainability

Explanation clarity

Overengineering counted as a negative

Test Categories
1. Bug Fixing (bugfix_1)

Prompt: Fix a JavaScript function so it does not mutate the original array, and explain the change.

What was evaluated:

Understanding of immutability

Correct JavaScript behavior

Clarity of explanation

Result Summary:

All three models produced correct fixes.

Differences appeared primarily in explanation depth and framing.

2. HTML / CSS (HTML‑01)

Prompt: Build a mobile‑first, responsive product card using semantic HTML and modern CSS (Flexbox). Include hover effects and truncate the description after two lines.

What was evaluated:

Semantic correctness

Mobile‑first discipline

Scope control

Accessibility awareness

Key Observation:

One model exceeded scope by adding JavaScript and external libraries.

Others stayed strictly within HTML/CSS as requested.

3. JavaScript Utilities (JS‑01)

Prompt: Implement a reusable debounce function and explain how it works.

What was evaluated:

Correct debounce logic

Closure usage

Explanation quality

Practical applicability

Key Observation:

All implementations were functionally correct.

Explanation styles varied from concise to highly instructional.

Scoring (Phase 5)

Each test was scored independently across:

Correctness

Scope adherence

Explanation quality

Professional judgment

Scores are recorded in the project data files, not embedded directly in marketing language, to preserve neutrality.

Repository Structure
ai-coding-assistant-comparison/
├── README.md
├── LICENSE
├── analysis/
│   └── scoring-notes.md
├── data/
│   └── raw-results.json
├── tests/
│   └── test-cases.md


How to Read This Project

Hiring managers: Review the README, then inspect raw-results.json and one scored test.

Developers: Focus on the code outputs and scope handling.

Researchers / writers: Use the methodology and raw data as reference material.

What This Project Demonstrates

Ability to design controlled evaluations

Strong prompt discipline

Understanding of software engineering tradeoffs

Clear separation between data and interpretation

This project is intentionally modest in surface area and strong in signal.




Case Study: Evaluating AI Coding Assistants Without the Hype
Context

AI coding assistants are increasingly part of professional workflows, yet most comparisons rely on subjective impressions or cherry‑picked demos. This case study documents a different approach: controlled prompts, preserved outputs, and explicit evaluation criteria.

Approach

Three AI tools were given the same prompts across bug fixing, frontend layout, and JavaScript utility design. No follow‑up nudges or clarifications were allowed.

What Emerged
1. Correctness Is Table Stakes

All tools handled baseline tasks competently. Differentiation happened after correctness.

2. Scope Discipline Matters

Some models added features not requested. While impressive, this can be a liability in professional environments.

3. Explanation Style Signals Maturity

Concise, accurate explanations tended to be more useful than verbose ones.

4. Overengineering Is a Hidden Cost

Additional libraries, JavaScript, or abstractions introduce maintenance and security considerations.

Takeaway

There is no universally "best" AI coding assistant. Instead, there are different personalities:

Some optimize for completeness

Others for restraint

Others for pedagogy

Choosing the right tool depends on context, not leaderboard claims.

Why This Matters

For teams adopting AI tools, the risk is not incorrect code—it is misaligned judgment. This project offers a small but concrete framework for evaluating that judgment.

Final Note

This project is intentionally limited in scope. Its value comes from clarity, not scale. It can be extended, but it does not need to be.