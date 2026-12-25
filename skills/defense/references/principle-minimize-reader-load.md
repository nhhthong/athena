# Minimize reader load

Reader load is the work a reader does to understand something. It has two separate parts: the number of layers they trace between their question and its answer, and the hidden or changing state they have to keep in their head. Reduce both.

- **Remove layers that only pass things along.** In code, inline wrappers with one caller, adapters with one implementation, and methods that only forward. In a document, put the answer where the question comes up instead of behind another link or section.
- **Shrink the state the reader holds.** In code, prefer return values over mutation, locals over fields, and fields over module or global state, and derive values instead of syncing them. In a document, define each term once, near its first use, and keep one name for it.
- **State a rule once, at the boundary,** not again in every place that depends on it.

The test: can a new reader answer "where does this come from?" and "what can change it?" in under 30 seconds? If not, remove layers or remove state.
