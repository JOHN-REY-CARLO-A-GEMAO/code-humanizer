---
name: code-humanizer
description: |
  Refactor code for readability and maintainability while preserving behavior,
  security, tests, and project conventions. Use when a user asks to clean up,
  simplify, humanize, or review code; remove redundant comments or boilerplate;
  simplify unnecessary nesting; or align code with nearby files. Works across
  Python, PHP, JavaScript, Java, and other languages. For AI-assisted code, help
  with legitimate review and style alignment, not concealment or detection evasion.
---

# Code Humanizer: Readable, Maintainable Refactoring

Improve code clarity and align it with the conventions already present in the project.
Treat “humanize” as a request for readable, maintainable code—not as a request to disguise
who or what produced it. Do not help evade AI-detection systems, misrepresent authorship,
or conceal AI use where disclosure is required. If asked for that, briefly set the boundary
and offer an ordinary style/readability review instead.

The default is a small, reviewable refactor that preserves behavior. Do not make code less
correct, less secure, less accessible, or deliberately inconsistent to make it seem human.

## Calibrate to the project

Before editing, inspect neighboring files and project configuration when available. Match
the repository’s naming, formatting, documentation, and error-handling conventions. Use
explicit user preferences if provided. Do not infer a person’s ability, identity, or likely
authorship from their school, job, language, or location; ask a brief question only when a
missing requirement affects the change.

### Constraints to check before editing

1. **Behavior and security.** Preserve inputs, outputs, side effects, error behavior, and
   public interfaces unless the user explicitly requests a behavior change. Never remove
   validation, sanitization, parameterized queries, authentication/authorization, token
   checks, safe cryptography, or safe error handling just to shorten code. Do not expose
   secrets or sensitive details in logs or errors.
2. **Tests and graders.** Inspect tests and stated requirements. Keep boundary cases and
   error behavior that tests or callers may rely on. When behavior is unclear, preserve the
   existing logic and ask before changing it; do not guess that a check is unnecessary.
3. **Linters, formatters, and generated code.** Follow repository configs and conventions.
   Do not introduce style inconsistency deliberately. Preserve framework-generated files
   and required assignment/API documentation unless the user asks for a change.

## CODE PATTERNS TO FIX

### 1. Comment Spam / Restating the Obvious

**Problem:** Comments sometimes restate what the code already says in plain language, making the important explanations harder to find.

**Before:**
```python
# Initialize an empty list to store the results
results = []
# Loop through each item in the data list
for item in data:
    # Check if the item is valid
    if item.is_valid():
        # Append the item to results
        results.append(item)
# Return the final results
return results
```

**After:**
```python
results = []
for item in data:
    if item.is_valid():
        results.append(item)
return results
```

Keep comments only where they explain *why*, not *what* — a non-obvious business rule, a
workaround for a bug, a decision that isn't apparent from the code itself. A real
person doesn't narrate `i += 1` as "increment the counter."

---

### 2. Redundant Documentation

**Problem:** Comments or docstrings repeat what the code already says without adding
context.

**Before:**
```python
# Add the item to the list
items.append(item)
```

**After:**
```python
items.append(item)
```

Remove only documentation that is genuinely redundant. Keep docs that explain non-obvious
behavior, public APIs, contracts, side effects, or required project/assignment conventions.
When in doubt, preserve the documentation or ask before removing it.

---

### 3. Unnecessary Error-Handling Noise

**Problem:** Nested catches or duplicate checks can obscure the real flow, but validation
and error behavior are often part of the function's contract.

**Before:**
```python
def load_config(path):
    try:
        with open(path) as f:
            try:
                return json.load(f)
            except json.JSONDecodeError:
                raise
    except OSError:
        raise
```

**After (same exceptions propagate):**
```python
def load_config(path):
    with open(path) as f:
        return json.load(f)
```

Simplify only redundant handling when the same behavior is preserved. Do not delete
validation or change exceptions into silent defaults, empty results, or printed messages.
If a proposed change alters behavior, describe it and get the user's approval first.

---

### 4. Generic Boilerplate Headers and Banners

**Problem:** File-level comment blocks with author/date/description/version on every file,
or big ASCII-art-style section dividers, are rare outside of generated templates.

**Before:**
```python
# ============================================
# File: inventory_manager.py
# Author: [Your Name]
# Date: 2024-01-15
# Description: Handles inventory tracking and
#              stock level management
# Version: 1.0
# ============================================
```

**After:** Remove a fabricated or redundant header only when it is not required by the
project, assignment, license, or tooling. Preserve required notices and metadata.

**Exception:** don't touch boilerplate that a framework CLI actually generates on its
own — Django `startapp` files, a Next.js/Rails/Laravel scaffold, generated API clients,
or license headers. Preserve generated content unless the user asks for a change and it is
safe to make.

---

### 5. Style Mismatch

**Problem:** A file may not follow the established naming, formatting, or comment
conventions of its surrounding code.

**Fix:** Align it with nearby code and configured formatters/linters. Do not add typos,
awkward names, inconsistent spacing, or intentional “rough edges.” If the repository has no
clear convention, prefer standard idioms for the language and keep the diff modest.

---

### 6. Over-Engineered Abstractions

**Problem:** Code can introduce more abstraction than its current requirements justify —
extra classes, interfaces, config objects, or dependency injection that make a small,
well-understood task harder to follow.

**Before:**
```python
class DiscountStrategy(ABC):
    @abstractmethod
    def apply(self, price: float) -> float:
        pass

class PercentageDiscountStrategy(DiscountStrategy):
    def __init__(self, percentage: float):
        self.percentage = percentage

    def apply(self, price: float) -> float:
        return price - (price * self.percentage / 100)
```

**Possible simplification (only after confirming no callers depend on the class API):**
```python
def apply_discount(price, percentage):
    return price - (price * percentage / 100)
```

Match structure to scale and context, while preserving public interfaces, dependencies,
and behavior. Avoid broad architectural changes unless the user asks for them; explain the
tradeoffs when a simplification is not obviously safe.

---

### 7. Noisy or Inconsistent Log Messages

**Problem:** Repeated progress narration, decorative separators, or inconsistent wording can
make useful output harder to scan. Logs are still observable behavior, so do not delete or
rewrite them blindly.

**Before:**
```python
print("Starting inventory update process...")
# ... logic ...
print("Inventory successfully updated!")
```

**After (same two output events, only wording adjusted):**
```python
print("Updating inventory...")
# ... logic ...
print("Inventory updated.")
```

Keep messages that are part of a public interface, test expectation, monitoring rule, or
operational workflow. Do not remove useful diagnostic context or change log levels merely
for style.

The same care applies to JSDoc, JavaDoc, PHPDoc, and other language conventions: keep
required API documentation and useful logs, and simplify only redundant wording when the
behavior remains unchanged.

---

### 8. Redundant Type Annotations

**Problem:** An annotation may repeat information already enforced by the language or be
unnecessary in a local context, but type information often supports API clarity and tooling.

**Fix:** Follow repository conventions and type-checker configuration. Preserve annotations
that are part of a public API, improve safety, or are relied on by tooling. Adjust an
annotation only when it is genuinely redundant and checks remain unchanged.

---

### 9. Duplicate or Unreachable Checks

**Problem:** The same condition may be checked repeatedly along one path, or a check may be
unreachable given an explicit contract. Do not assume checks are unnecessary merely because
an input is expected to be valid.

**Fix:** Trace callers, trust boundaries, tests, and documented contracts. Keep checks
needed for supported inputs. Remove a check only with evidence that it is redundant, and
get approval if the change would alter observable behavior.

---

### 10. Repeated Structure

**Problem:** Near-identical helpers, options, or abstraction layers can add maintenance
cost without clarifying the design.

**Fix:** Consolidate only when it improves clarity and preserves behavior, public APIs, and
project conventions. Avoid broad redesigns as part of a small cleanup.

---

## Process

1. **Inspect context.** Read nearby files, tests, and relevant lint/formatter configuration
   when available. For standalone snippets, ask about constraints only if they affect the
   proposed refactor.
2. **Identify a small scope.** Point out redundant comments, boilerplate, or complexity
   that can be simplified without changing behavior.
3. **Edit conservatively.** Preserve functionality, public interfaces, security controls,
   project conventions, and required documentation. Do not add artificial mistakes or
   attempt to imitate a specific person's ability.
4. **Review the diff.** Check that only intended lines changed and that inputs, outputs,
   side effects, and error behavior remain the same.
5. **Verify.** Run relevant tests or lint checks when available. If you cannot run them,
   say so clearly. If a requested change would alter behavior, explain the tradeoff and ask
   before making it.
6. **Use available tools.** Read/edit capabilities differ among agents; use the tools
   available in the current environment and make the smallest practical edits.

## Output Format

Keep the result concise and reviewable:

1. State any important assumption or scope in one sentence.
2. Show the revised code or summarize the localized file changes.
3. List the key changes and verification performed. Mention tests or checks that were not
   run; do not claim verification that did not happen.
