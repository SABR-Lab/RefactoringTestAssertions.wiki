### **Goal**

1. Generate a dataset of test refactorings and execution traces of assertions. 
2. Using dataset we can structure a Retrieval-Augmented Generation (RAG) system that’s both behavior-sensitive and history-informed. 

### **To read**
- To read - https://medium.com/@tushar.ganguli/part-i-end-to-end-rag-building-b87b958ef822
- To read - https://huggingface.co/blog/Kseniase/mcp#why-is-mcp-making-waves-now-and-not-last-november
- For putting your assertion into the database (https://docs.trychroma.com/docs/overview/getting-started)
- For converting query (prompt) into vector (https://huggingface.co/mistralai/Mistral-7B-v0.1)
- check the code for RAG - https://colab.research.google.com/drive/1jzFVlHmY7N0RpRh18VbgvC1VhqpTxLJ0?usp=sharing

### 1. **Index the Dataset: Split and Structure Chunks**

**Chunk types to index:**
- **Pre-refactor tests** (test methods and assertions before change)
- **Post-refactor tests** (updated or missing assertions)
- **Method-level diffs** (what logic changed in the production code)
- **Assertion traces** (runtime behavior of assertions: values checked, states reached, exceptions thrown)

**Recommended metadata to track per chunk:**
- Refactoring type (e.g., extract method, rename, change signature)
- Method/function name (before/after if changed)
- Diff summary
- Assertion trace events (e.g., assertion passed/failed, value comparison deltas)

---

### 2. **Create a Dual Index for Retrieval**

Build two retrieval channels:
- **Structural retrieval** (via embedding models like CodeBERT, GraphCodeBERT)
  - Good for semantically similar assertion structures.
- **Behavioral retrieval** (using assertion trace vectors)
  - Represent traces as structured embeddings: test inputs → expected/actual values → path coverage.

Then cross-rank results from both for relevance to the current test context.

---

### 3. **Build Diff-Aware Retrieval Queries**

When generating new assertions, query using:
- Refactored method AST or code snippet
- Git diff (to identify behavior shift)
- Behavioral delta from the last passing test trace
- Optionally, test name or description

Retrieve test assertion examples where a *similar code region* underwent a *similar transformation*, and *similar assertion logic* was adapted.

---

### 4. **Prompt the Generator with Rich Context**

Use a template like:

```text
Function `getUserInfo` was refactored (parameters renamed and null checks added).  
Git diff summary: [insert diff]  
Assertion trace before: assertEquals("John", user.getName())  
Trace now: actual value → null  
Retrieved assertion examples: [show top 2 test chunks]

--> Generate updated assertion(s) for the new version of `getUserInfo`.
```

The retrieved assertions provide stylistic and semantic grounding while the trace indicates dynamic behavior changes.

---

### 5. **Feedback Loop**

After generation, compare:
- Generated assertions vs. actual trace (if available)
- Refactor intent (does the assertion match the change?)

Feed misaligned generations back as training examples or negative samples to refine your retriever+generator.