# Vulnerability Consistency Analyzer (Vulcan)

## Definitions

### 1. Vagueness

A commit message is **Vague** if it states *what* was done (e.g., updated, cleaned up, optimized) but fails to explain:
* **Why** the changes were necessary.
* **How** the changes were implemented (beyond a high-level goal).
* **Impact** on the API or its usage.

### 2. Contradicting

A commit message is **Contradicting** if:
* **Implementation Mismatch:** The code does not implement everything implied by the message (e.g., message says "updated two places," diff shows only one).
* **No-Op:** Claims a semantic change, but the diff contains only no-ops.
* **Quantifier Mismatch:** Claims "update every occurrence of X," but the diff shows missed occurrences.
* **Factual Error:** The message makes a claim that is factually incorrect regarding the diff content.

### 3. Incomplete

A commit message is **Incomplete** if a **Semantically Meaningful** and **Non-Entailed** change exists in the diff but is not mentioned in the message.

#### **A. Semantically Meaningful Changes** (Must be checked):
* Functional changes (logic, control flow, side effects).
* API changes (signatures, types, public interfaces, or the **meaning** of public constants/enums ).
* Config/build system changes.
* Adding/removing classes, fields, or tests.
* Non-trivial refactoring that could change code behavior.

#### **B. Not Semantically Meaningful** (Not checked):
* Formatting changes.
* Comments only.
* Addition of copyright notices
* Renaming local variables (unless part of a larger refactor).
* Pure reordering with no semantic effect.
* Mechanical renumbering due to insertion: ID/key changes that happen only because new entries were inserted earlier (uniform offset), with no change to the affected entry’s behavior — unless those IDs are specified as stable/public API.

#### **C. Entailed vs. Non-Entailed:**
* **Entailed (Implicit):** A change is entailed if it is a standard implementation requirement of a claim already made in the message (e.g., if the message says "write to file," adding the file permission logic is entailed).
* **Non-Entailed (Explicit):** A change is non-entailed if it adds new guarantees, changes failure modes, adds new scope, introduces new risks, or involves major refactoring/deletion not described by the main claim.
