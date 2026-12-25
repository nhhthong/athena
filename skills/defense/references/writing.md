# Writing rules

These rules apply to every report from **attack** and every document from **defense**. The reader is an engineer short on time who reads each sentence once.

## Give each document one job

Decide which of these four jobs the document does, and do only that job. This split comes from the Diátaxis framework (https://diataxis.fr).

- **Teaching**: the reader learns by doing. Every step produces something they can see, and the text says what they should see.
- **How-to**: the reader has a goal. Give the steps and nothing else. Assume they know the basics.
- **Reference**: the reader looks something up. Describe it completely and neutrally, in the same order as the thing itself.
- **Explanation**: the reader wants to know why. Give the context, the history, the constraints, and the options that lost. An opinion belongs here and nowhere else.

## Sentences

- Put the main point in the first sentence of the document and of each section.
- Keep one idea per sentence. Split a sentence over about 25 words. Split an instruction over about 20 words.
- Address the reader as "you", in the present tense and the active voice. Name who does what.
- Write steps as commands. Put a condition or a warning before the step it applies to.
- Use the common word. Write "use", not "utilize". Explain a term the first time it appears.
- Give each thing one name and keep it.
- Make every "it", "this", and "they" point to one clear thing.
- Use the exact name of each file, command, flag, and function.
- Give the number, the name, or the example. Write "renaming the column breaks the build", not "schema changes can cause issues".

## Structure

- Headings in sentence case. Each heading states what the section says.
- Numbered lists for steps in order. Bullets for everything else. Introduce each list with a full sentence, and keep its items parallel.
- Code, paths, and commands in code font. Buttons and menu items in bold.
- Link text says where the link goes.
- Keep a pull request description or a commit message short enough to read in under a minute. Link logs and tables instead of pasting them.

## Cut these

- Openers and closers: praise, "great question", "I hope this helps", "let me know if", "in conclusion".
- Filler: "it is important to note that", "in order to", "simply", "easily", "just".
- Vague sources: "experts say", "many believe". Name the source or delete the sentence.
- Inflated words: crucial, pivotal, robust, seamless, leverage, delve, landscape, journey, unlock, empower.
- Grand framing: "not only X but also Y", "from X to Y" with no real scale, lists forced into threes.
- Trailing phrases that add nothing, such as "..., highlighting its importance".
- Long dashes used as punctuation, and semicolons. Use a period.
- Emoji, bold on every other phrase, and a label that repeats its own line.
- More than one hedge per claim. Say "may" once, or give the evidence.
- Metaphors where a plain statement exists.

## Proof in prose

- Mark each claim as a fact, an inference, or unknown when the difference matters to the reader.
- Give each source a date.
- Show a command together with its real output.
- When the record does not answer something, say so.
