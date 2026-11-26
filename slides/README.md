# Lecture slides

The six subjects below follow the order of the slide folders. Chapter references are to the [seventh edition of the course textbook](../textbook/formal-languages-and-automata-7e.pdf). Download the `.ppt` decks to open them in PowerPoint or another compatible viewer.

## Slide previews

Select a thumbnail to open its lecture deck.

| [Foundations](#foundations) | [Finite automata and regular languages](#finite-automata-and-regular-languages) | [Context-free languages and pushdown automata](#context-free-languages-and-pushdown-automata) |
| :---: | :---: | :---: |
| <a href="01-foundations/languages.ppt"><img src="../assets/slide-preview-foundations.png" width="220" alt="Concatenating two languages, with set notation and an example."></a> | <a href="02-regular-languages/regular-properties.ppt"><img src="../assets/slide-preview-regular-languages.png" width="220" alt="Operations under which regular languages are closed, including union, concatenation, and intersection."></a> | <a href="03-context-free-languages/pda.ppt"><img src="../assets/slide-preview-context-free-languages.png" width="220" alt="A pushdown automaton transition that pops the top symbol from its stack."></a> |

| [Turing machines and language classes](#turing-machines-and-language-classes) | [Decidability and reductions](#decidability-and-reductions) | [Computational complexity](#computational-complexity) |
| :---: | :---: | :---: |
| <a href="04-turing-machines/turing.ppt"><img src="../assets/slide-preview-turing-machines.png" width="220" alt="An input string, blank symbols, and a read-write head on a Turing machine tape."></a> | <a href="05-decidability/decidability-reductions.ppt"><img src="../assets/slide-preview-decidability.png" width="220" alt="A reduction from the DFA equivalence problem to the DFA emptiness problem."></a> | <a href="06-complexity/np-complete-reductions.ppt"><img src="../assets/slide-preview-complexity.png" width="220" alt="A graph with four red vertices marked as a vertex cover."></a> |

## Foundations

A formal language is a set of strings over an alphabet. This unit introduces the notation and proof techniques used to describe strings, languages, and machines throughout the course.

**Textbook** Chapter 1, §§ 1.1–1.2.

- [Mathematical preliminaries](01-foundations/mathematical-preliminaries.ppt) covers sets, functions, relations, and proof techniques such as induction and contradiction.
- [Formal languages](01-foundations/languages.ppt) covers alphabets, strings, and operations such as concatenation and Kleene star.

## Finite automata and regular languages

A finite automaton recognizes strings using a fixed set of states. Regular expressions and regular grammars describe the same family of languages in different forms.

**Textbook** Chapters 2–4.

- **Finite automata.** [Deterministic finite automata](02-regular-languages/dfa.ppt) and [nondeterministic finite automata](02-regular-languages/nfa.ppt).
- **Descriptions of regular languages.** [Regular expressions](02-regular-languages/regular-expressions.ppt) and [regular grammars](02-regular-languages/regular-grammars.ppt).
- **Closure and limits.** [Properties of regular languages](02-regular-languages/regular-properties.ppt), the [pumping lemma](02-regular-languages/regular-pumping.ppt), and [worked pumping lemma examples](02-regular-languages/regular-pumping-examples.ppt).

## Context-free languages and pushdown automata

Context-free grammars describe nested structures such as balanced parentheses. Pushdown automata use a stack to recognize these languages, and parsers use grammars to recover the structure of a string.

**Textbook** Chapters 5–8, with parsing in § 5.2.

- **Grammars and parsing.** [Context-free grammars](03-context-free-languages/context-free-grammars.ppt), [Chomsky and Greibach normal forms](03-context-free-languages/context-free-grammars-normal.ppt), and [parsers](03-context-free-languages/parsers.ppt).
- **Stack-based recognition.** [Pushdown automata](03-context-free-languages/pda.ppt), [recognizing context-free languages with pushdown automata](03-context-free-languages/pda-accept-context-free.ppt), and [deterministic pushdown automata](03-context-free-languages/dpda.ppt).
- **Closure and limits.** [Properties of context-free languages](03-context-free-languages/context-free-properties.ppt), the [context-free pumping lemma](03-context-free-languages/context-free-pumping.ppt), and [worked pumping lemma examples](03-context-free-languages/context-free-pumping-examples.ppt).

## Turing machines and language classes

A Turing machine computes by reading and writing symbols on a tape. This unit compares models of computation and uses them to classify the languages machines can recognize or decide.

**Textbook** Chapters 9–11 and §§ 13.1–13.2.

- **The machine model and simulation.** [Turing machines](04-turing-machines/turing.ppt), [variations of Turing machines](04-turing-machines/turing-variations.ppt), and [universal Turing machines](04-turing-machines/universal-turing.ppt).
- **Other models.** The [other models of computation](04-turing-machines/other-models.ppt) deck includes recursive functions and Post systems.
- **Language classes.** [Recursive and recursively enumerable languages](04-turing-machines/recursive.ppt) and the [Chomsky hierarchy](04-turing-machines/chomsky-hierarchy.ppt).

## Decidability and reductions

A decision problem is decidable if an algorithm gives a correct yes-or-no answer and halts on every input. Reductions connect problems and help establish which ones are undecidable.

**Textbook** Chapter 12, plus §§ 4.2 and 8.2 for decision problems on regular and context-free languages.

- **Decision problems and undecidability.** [Decidability and the halting problem](05-decidability/decidability.ppt) and [proofs by reduction](05-decidability/decidability-reductions.ppt).
- **Decision procedures for language families.** [Decidability for regular and context-free languages](05-decidability/decidable-regular-context-free.ppt).
- **A classic undecidable problem.** The [Post correspondence problem](05-decidability/post-correspondence.ppt).

## Computational complexity

Time complexity measures how running time grows with input size. P contains decision problems that can be solved in polynomial time. NP contains decision problems whose proposed solutions for yes instances can be verified in polynomial time.

**Textbook** Chapter 14.

- **Running time and the classes P and NP.** [Time complexity](06-complexity/time-complexity.ppt).
- **Polynomial-time reductions and NP-completeness.** [NP-completeness and SAT](06-complexity/np-complete.ppt) and [reduction examples](06-complexity/np-complete-reductions.ppt).
