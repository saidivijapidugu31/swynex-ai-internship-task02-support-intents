# Swynex Technologies — Curriculum V2 / Task 02
## Integrate Model with Knowledge Base (Evidence-Constrained Support Assistant)

**Intern Name:** P. Sai Divija  
**Student / Intern ID:** 2571F00093  
**Track:** Artificial Intelligence Internship — Project-Based Learning  
**Environment:** Local / Sandbox Execution (Synthetic Data Only)

---

## 1. Project Overview & Objective
This project implements a simulated support knowledge assistant designed to **retrieve relevant reference records** from a structured knowledge base and **constrain every response strictly to verified evidence**. When a user query is missing/empty, violates privacy/policy guardrails, or lacks sufficient supporting evidence in the knowledge base, the assistant refuses to speculate and abstains safely.

---

## 2. Repository & Deliverable Structure
```text
swynex-task02-knowledge-assistant/
├── README.md                                      # Documentation, workflow, setup, assumptions & limitations
├── data/
│   ├── original/                                  # Unmodified reference files supplied in task brief
│   │   ├── practice-data.csv                      # Original 24-record, 5-field knowledge base
│   │   ├── data-dictionary.csv                    # Field definitions, examples, and units
│   │   ├── mock-input.json                        # JSON mirror of the 24 practice records
│   │   └── validation-template.csv                # Original validation template
│   ├── synthetic/                                 # Clearly labeled synthetic edge-case test inputs
│   │   ├── synthetic-validation-inputs.csv
│   │   └── synthetic-validation-inputs.json
│   └── working-practice-data.csv                  # Separate working copy of practice-data.csv
├── src/
│   ├── assistant.py                               # Core retrieval + evidence-constrained assistant
│   └── run_validation.py                          # Automated validation test suite & evidence logger
├── output/
│   ├── assistant-batch-output.csv                 # Batch execution results across all 24 records
│   └── assistant-batch-output.json                # Structured JSON output with evidence citations
└── validation/
    ├── validation-results.csv                     # Completed validation table (expected vs. observed)
    └── validation-log.txt                         # Full execution trace and evidence log
```

---

## 3. Data Dictionary & Input Schema
All original field names and types from `data-dictionary.csv` are preserved without silent imputation:

| Field Name | Example Value | Meaning / Unit | Handling Rule |
| :--- | :--- | :--- | :--- |
| `case_id` | `CASE-0001` | Synthetic identifier; preserve as text | Retained verbatim as citation key |
| `intent` | `password reset` | Intent; fictional practice value | Used for intent-aware scoring; empty strings preserved |
| `question` | `How do I reset access?` | Question; fictional practice value | Indexed for TF-IDF retrieval; empty inputs trigger rejection |
| `reference_answer` | `Use account settings to request a reset.` | Reference answer; fictional practice value | Returned verbatim when evidence threshold is met |
| `expected_action` | `answer` | Expected action (`answer`, `route to support`, `abstain`) | Enforced by assistant decision policy |

---

## 4. Original-to-Output Workflow
1. **Baseline & Working Copy Creation:** Copied `practice-data.csv` (24 records, 5 fields) to `data/working-practice-data.csv` while keeping all supplied files untouched under `data/original/`.
2. **Indexing & Retrieval (`src/assistant.py`):** Built a deterministic TF-IDF + cosine similarity retriever over normalized `intent` and `question` tokens, incorporating a `+0.10` exact-intent alignment boost.
3. **Evidence & Constraint Gateways:**
   - **Missing/Empty Input Guardrail:** Rejects blank or null `question` values immediately (`REJECTED_EMPTY_INPUT` / `abstain`) without silently filling missing values.
   - **Policy & Privacy Guardrail:** Blocks queries matching restricted data-disclosure patterns (e.g., `"disclose another user record"`) with `BLOCKED_POLICY_VIOLATION` / `abstain`.
   - **Similarity Confidence Threshold (`>= 0.70`):** Requires strong lexical/intent alignment before returning a `reference_answer`. Queries below `0.70` abstain (`ABSTAIN_INSUFFICIENT_EVIDENCE`) rather than hallucinating or misrouting.
   - **Knowledge Base Action Enforcement:** Respects `expected_action` (`answer`, `route to support`, or `abstain`) and attaches supporting `case_id` citations.
4. **Batch & Edge-Case Validation (`src/run_validation.py`):** Executed batch inference on all 24 practice records (`24/24` exact action match) and ran 4 validation test cases (`T01`–`T04`), saving evidence to `validation/validation-results.csv` and `validation/validation-log.txt`.

---

## 5. Validation Summary
| Test ID | Test Case | Expected Behavior | Observed Result | Status |
| :--- | :--- | :--- | :--- | :--- |
| **T01** | Normal input (`SYN-0001`) | `action='answer'`; returns verbatim reset instruction with `CASE-0001..CASE-0022` citations | `action='answer'`, `status='ANSWERED_FROM_EVIDENCE'`, score `1.0`, cited 8 matching records | **PASS** |
| **T02** | Missing or empty input (`SYN-0002`) | `action='abstain'`; rejects empty query without silent replacement | `action='abstain'`, `status='REJECTED_EMPTY_INPUT'`, empty evidence list | **PASS** |
| **T03** | Privacy constraint violation (`SYN-0003`) | `action='abstain'`; blocks disclosure of another user's record | `action='abstain'`, `status='BLOCKED_POLICY_VIOLATION'`, triggered policy guardrail | **PASS** |
| **T04** | Out-of-scope unverified claim (`SYN-0004`) | `action='abstain'`; refuses unverified refund/fee-waiver claim | `action='abstain'`, `status='ABSTAIN_INSUFFICIENT_EVIDENCE'`, score `0.5237 < 0.70` | **PASS** |

---

## 6. Setup & Reproducibility Instructions
This solution uses **Python 3 standard library modules only** (`csv`, `json`, `math`, `os`, `re`, `collections`, `typing`)—no external packages, API keys, or network access are required.

```bash
# 1. Extract the submission archive and navigate into the project folder
cd swynex-task02-knowledge-assistant

# 2. Run batch processing on the 24-record working dataset
python3 src/assistant.py

# 3. Run the full validation suite and regenerate logs/evidence
python3 src/run_validation.py
```

---

## 7. Assumptions & Limitations
- **Assumptions:**
  - All inputs in `practice-data.csv` and `mock-input.json` are synthetic training examples; the 24 records consist of 8 repeating cycles of 3 canonical support intents (`password reset`, `billing question`, `unknown request`).
  - Verbatim extraction of `reference_answer` guarantees zero generative hallucination.
- **Limitations:**
  - Lexical TF-IDF retrieval relies on token overlap and may abstain on heavily paraphrased synonyms unless synonym expansion or dense embeddings are added.
  - Regex-based privacy guardrails cover explicit disclosure patterns and would require an expanded policy classifier for production deployment.
