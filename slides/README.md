# Lecture slides

The six subjects below follow the order of the slide folders. Chapter references are to the [seventh edition of the course textbook](../textbook/formal-languages-and-automata-7e.pdf). Download the `.ppt` decks to open them in PowerPoint or another compatible viewer.

## Foundations

<table>
  <tr>
    <td valign="top" width="62%">
      <p>A formal language is a set of strings over an alphabet. This unit introduces the notation and proof techniques used to describe strings, languages, and machines throughout the course.</p>
      <p><strong>Textbook</strong> Chapter 1, §§ 1.1–1.2.</p>
    </td>
    <td valign="top" align="center" width="38%">
      <a href="01-foundations/mathematical-preliminaries.ppt"><img src="../assets/slide-preview-foundations.png" width="280" alt="Three Venn diagrams illustrating union, intersection, and set difference."></a>
      <br><sub>Set operations with Venn diagrams</sub>
    </td>
  </tr>
</table>

- [Mathematical preliminaries](01-foundations/mathematical-preliminaries.ppt) covers sets, functions, relations, and proof techniques such as induction and contradiction.
- [Formal languages](01-foundations/languages.ppt) covers alphabets, strings, and operations such as concatenation and Kleene star.

## Finite automata and regular languages

<table>
  <tr>
    <td valign="top" width="62%">
      <p>A finite automaton recognizes strings using a fixed set of states. Regular expressions and regular grammars describe the same family of languages in different forms.</p>
      <p><strong>Textbook</strong> Chapters 2–4.</p>
    </td>
    <td valign="top" align="center" width="38%">
      <a href="02-regular-languages/nfa.ppt"><img src="../assets/slide-preview-regular-languages.png" width="280" alt="A nondeterministic finite automaton with its transition into a double-circled accepting state highlighted in red."></a>
      <br><sub>An NFA reaches an accepting state</sub>
    </td>
  </tr>
</table>

- **Finite automata.** [Deterministic finite automata](02-regular-languages/dfa.ppt) and [nondeterministic finite automata](02-regular-languages/nfa.ppt).
- **Descriptions of regular languages.** [Regular expressions](02-regular-languages/regular-expressions.ppt) and [regular grammars](02-regular-languages/regular-grammars.ppt).
- **Closure and limits.** [Properties of regular languages](02-regular-languages/regular-properties.ppt), the [pumping lemma](02-regular-languages/regular-pumping.ppt), and [worked pumping lemma examples](02-regular-languages/regular-pumping-examples.ppt).

## Context-free languages and pushdown automata

<table>
  <tr>
    <td valign="top" width="62%">
      <p>Context-free grammars describe nested structures such as balanced parentheses. Pushdown automata use a stack to recognize these languages, and parsers use grammars to recover the structure of a string.</p>
      <p><strong>Textbook</strong> Chapters 5–8, with parsing in § 5.2.</p>
    </td>
    <td valign="top" align="center" width="38%">
      <a href="03-context-free-languages/dpda.ppt"><img src="../assets/slide-preview-context-free-languages.png" width="280" alt="A four-state deterministic pushdown automaton. It pushes an a for each a read, then pops an a for each b read."></a>
      <br><sub>A pushdown automaton for aⁿbⁿ</sub>
    </td>
  </tr>
</table>

- **Grammars and parsing.** [Context-free grammars](03-context-free-languages/context-free-grammars.ppt), [Chomsky and Greibach normal forms](03-context-free-languages/context-free-grammars-normal.ppt), and [parsers](03-context-free-languages/parsers.ppt).
- **Stack-based recognition.** [Pushdown automata](03-context-free-languages/pda.ppt), [recognizing context-free languages with pushdown automata](03-context-free-languages/pda-accept-context-free.ppt), and [deterministic pushdown automata](03-context-free-languages/dpda.ppt).
- **Closure and limits.** [Properties of context-free languages](03-context-free-languages/context-free-properties.ppt), the [context-free pumping lemma](03-context-free-languages/context-free-pumping.ppt), and [worked pumping lemma examples](03-context-free-languages/context-free-pumping-examples.ppt).

## Turing machines and language classes

<table>
  <tr>
    <td valign="top" width="62%">
      <p>A Turing machine computes by reading and writing symbols on a tape. This unit compares models of computation and uses them to classify the languages machines can recognize or decide.</p>
      <p><strong>Textbook</strong> Chapters 9–11 and §§ 13.1–13.2.</p>
    </td>
    <td valign="top" align="center" width="38%">
      <a href="04-turing-machines/turing.ppt"><img src="../assets/slide-preview-turing-machines.png" width="280" alt="Two tape snapshots show a Turing machine changing an a to a b and moving its head one square left."></a>
      <br><sub>A Turing machine writes and moves left</sub>
    </td>
  </tr>
</table>

- **The machine model and simulation.** [Turing machines](04-turing-machines/turing.ppt), [variations of Turing machines](04-turing-machines/turing-variations.ppt), and [universal Turing machines](04-turing-machines/universal-turing.ppt).
- **Other models.** The [other models of computation](04-turing-machines/other-models.ppt) deck includes recursive functions and Post systems.
- **Language classes.** [Recursive and recursively enumerable languages](04-turing-machines/recursive.ppt) and the [Chomsky hierarchy](04-turing-machines/chomsky-hierarchy.ppt).

## Decidability and reductions

<table>
  <tr>
    <td valign="top" width="62%">
      <p>A decision problem is decidable if an algorithm gives a correct yes-or-no answer and halts on every input. Reductions connect problems and help establish which ones are undecidable.</p>
      <p><strong>Textbook</strong> Chapter 12, plus §§ 4.2 and 8.2 for decision problems on regular and context-free languages.</p>
    </td>
    <td valign="top" align="center" width="38%">
      <a href="05-decidability/decidability-reductions.ppt"><img src="../assets/slide-preview-decidability.png" width="280" alt="A reduction maps a machine and input to a new machine that halts on a blank tape exactly when the original halts on its input."></a>
      <br><sub>Reducing halting to blank-tape halting</sub>
    </td>
  </tr>
</table>

- **Decision problems and undecidability.** [Decidability and the halting problem](05-decidability/decidability.ppt) and [proofs by reduction](05-decidability/decidability-reductions.ppt).
- **Decision procedures for language families.** [Decidability for regular and context-free languages](05-decidability/decidable-regular-context-free.ppt).
- **A classic undecidable problem.** The [Post correspondence problem](05-decidability/post-correspondence.ppt).

## Computational complexity

<table>
  <tr>
    <td valign="top" width="62%">
      <p>Time complexity measures how running time grows with input size. P contains decision problems that can be solved in polynomial time. NP contains decision problems whose proposed solutions for yes instances can be verified in polynomial time.</p>
      <p><strong>Textbook</strong> Chapter 14.</p>
    </td>
    <td valign="top" align="center" width="38%">
      <a href="06-complexity/np-complete-reductions.ppt"><img src="../assets/slide-preview-complexity.png" width="280" alt="Pairs of vertices for variables and triangles for clauses in the reduction from 3-SAT to Vertex Cover."></a>
      <br><sub>Variable and clause gadgets for Vertex Cover</sub>
    </td>
  </tr>
</table>

- **Running time and the classes P and NP.** [Time complexity](06-complexity/time-complexity.ppt).
- **Polynomial-time reductions and NP-completeness.** [NP-completeness and SAT](06-complexity/np-complete.ppt) and [reduction examples](06-complexity/np-complete-reductions.ppt).
