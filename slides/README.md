# Lecture slides

The six subjects below follow the order of the slide folders. Chapter references are to the [seventh edition of the course textbook](../textbook/formal-languages-and-automata-7e.pdf). The [PowerPoint originals](powerpoint/) are available for download.

## Foundations

<table>
  <tr>
    <td valign="top" width="62%">
      <p>A formal language is a set of strings over an alphabet. This unit introduces the notation and proof techniques used to describe strings, languages, and machines throughout the course.</p>
      <p><strong>Textbook</strong> Chapter 1, §§ 1.1–1.2.</p>
    </td>
    <td valign="top" align="center" width="38%">
      <a href="01-foundations/mathematical-preliminaries.pdf"><img src="../assets/slide-preview-foundations.png" width="280" alt="Three Venn diagrams illustrating union, intersection, and set difference."></a>
      <br><sub>Set operations with Venn diagrams</sub>
    </td>
  </tr>
</table>

- [Mathematical preliminaries](01-foundations/mathematical-preliminaries.pdf) covers sets, functions, relations, and proof techniques such as induction and contradiction.
- [Formal languages](01-foundations/languages.pdf) covers alphabets, strings, and operations such as concatenation and Kleene star.

## Finite automata and regular languages

<table>
  <tr>
    <td valign="top" width="62%">
      <p>A finite automaton recognizes strings using a fixed set of states. Regular expressions and regular grammars describe the same family of languages in different forms.</p>
      <p><strong>Textbook</strong> Chapters 2–4.</p>
    </td>
    <td valign="top" align="center" width="38%">
      <a href="02-regular-languages/nfa.pdf"><img src="../assets/slide-preview-regular-languages.png" width="280" alt="A nondeterministic finite automaton with its transition into a double-circled accepting state highlighted in red."></a>
      <br><sub>An NFA reaches an accepting state</sub>
    </td>
  </tr>
</table>

- **Finite automata.** [Deterministic finite automata](02-regular-languages/dfa.pdf) and [nondeterministic finite automata](02-regular-languages/nfa.pdf).
- **Descriptions of regular languages.** [Regular expressions](02-regular-languages/regular-expressions.pdf) and [regular grammars](02-regular-languages/regular-grammars.pdf).
- **Closure and limits.** [Properties of regular languages](02-regular-languages/regular-properties.pdf), the [pumping lemma](02-regular-languages/regular-pumping.pdf), and [worked pumping lemma examples](02-regular-languages/regular-pumping-examples.pdf).

## Context-free languages and pushdown automata

<table>
  <tr>
    <td valign="top" width="62%">
      <p>Context-free grammars describe nested structures such as balanced parentheses. Pushdown automata use a stack to recognize these languages, and parsers use grammars to recover the structure of a string.</p>
      <p><strong>Textbook</strong> Chapters 5–8, with parsing in § 5.2.</p>
    </td>
    <td valign="top" align="center" width="38%">
      <a href="03-context-free-languages/dpda.pdf"><img src="../assets/slide-preview-context-free-languages.png" width="280" alt="A four-state deterministic pushdown automaton. It pushes an a for each a read, then pops an a for each b read."></a>
      <br><sub>A pushdown automaton for aⁿbⁿ</sub>
    </td>
  </tr>
</table>

- **Grammars and parsing.** [Context-free grammars](03-context-free-languages/context-free-grammars.pdf), [Chomsky and Greibach normal forms](03-context-free-languages/context-free-grammars-normal.pdf), and [parsers](03-context-free-languages/parsers.pdf).
- **Stack-based recognition.** [Pushdown automata](03-context-free-languages/pda.pdf), [recognizing context-free languages with pushdown automata](03-context-free-languages/pda-accept-context-free.pdf), and [deterministic pushdown automata](03-context-free-languages/dpda.pdf).
- **Closure and limits.** [Properties of context-free languages](03-context-free-languages/context-free-properties.pdf), the [context-free pumping lemma](03-context-free-languages/context-free-pumping.pdf), and [worked pumping lemma examples](03-context-free-languages/context-free-pumping-examples.pdf).

## Turing machines and language classes

<table>
  <tr>
    <td valign="top" width="62%">
      <p>A Turing machine computes by reading and writing symbols on a tape. This unit compares models of computation and uses them to classify the languages machines can recognize or decide.</p>
      <p><strong>Textbook</strong> Chapters 9–11 and §§ 13.1–13.2.</p>
    </td>
    <td valign="top" align="center" width="38%">
      <a href="04-turing-machines/turing.pdf"><img src="../assets/slide-preview-turing-machines.png" width="280" alt="Two tape snapshots show a Turing machine changing an a to a b and moving its head one square left."></a>
      <br><sub>A Turing machine writes and moves left</sub>
    </td>
  </tr>
</table>

- **The machine model and simulation.** [Turing machines](04-turing-machines/turing.pdf), [variations of Turing machines](04-turing-machines/turing-variations.pdf), and [universal Turing machines](04-turing-machines/universal-turing.pdf).
- **Other models.** The [other models of computation](04-turing-machines/other-models.pdf) deck includes recursive functions and Post systems.
- **Language classes.** [Recursive and recursively enumerable languages](04-turing-machines/recursive.pdf) and the [Chomsky hierarchy](04-turing-machines/chomsky-hierarchy.pdf).

## Decidability and reductions

<table>
  <tr>
    <td valign="top" width="62%">
      <p>A decision problem is decidable if an algorithm gives a correct yes-or-no answer and halts on every input. Reductions connect problems and help establish which ones are undecidable.</p>
      <p><strong>Textbook</strong> Chapter 12, plus §§ 4.2 and 8.2 for decision problems on regular and context-free languages.</p>
    </td>
    <td valign="top" align="center" width="38%">
      <a href="05-decidability/decidability-reductions.pdf"><img src="../assets/slide-preview-decidability.png" width="280" alt="A reduction maps a machine and input to a new machine that halts on a blank tape exactly when the original halts on its input."></a>
      <br><sub>Reducing halting to blank-tape halting</sub>
    </td>
  </tr>
</table>

- **Decision problems and undecidability.** [Decidability and the halting problem](05-decidability/decidability.pdf) and [proofs by reduction](05-decidability/decidability-reductions.pdf).
- **Decision procedures for language families.** [Decidability for regular and context-free languages](05-decidability/decidable-regular-context-free.pdf).
- **A classic undecidable problem.** The [Post correspondence problem](05-decidability/post-correspondence.pdf).

## Computational complexity

<table>
  <tr>
    <td valign="top" width="62%">
      <p>Time complexity measures how running time grows with input size. P contains decision problems that can be solved in polynomial time. NP contains decision problems whose proposed solutions for yes instances can be verified in polynomial time.</p>
      <p><strong>Textbook</strong> Chapter 14.</p>
    </td>
    <td valign="top" align="center" width="38%">
      <a href="06-complexity/np-complete-reductions.pdf"><img src="../assets/slide-preview-complexity.png" width="280" alt="Pairs of vertices for variables and triangles for clauses in the reduction from 3-SAT to Vertex Cover."></a>
      <br><sub>Variable and clause gadgets for Vertex Cover</sub>
    </td>
  </tr>
</table>

- **Running time and the classes P and NP.** [Time complexity](06-complexity/time-complexity.pdf).
- **Polynomial-time reductions and NP-completeness.** [NP-completeness and SAT](06-complexity/np-complete.pdf) and [reduction examples](06-complexity/np-complete-reductions.pdf).
