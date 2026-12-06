# CSE113: Mock Final

SUNY Korea · Department of Computer Science · Fall 2026  
Instructor: Prof. Zhoulai Fu

## Part 1: Short Answers (60 points)

Each question is worth 3 points. No partial credit is awarded. No justification is required. Follow the answer instructions for each question.

---

### Truth Tables and Satisfying Assignments

A truth assignment satisfies a formula if substituting the assigned truth values for the variables makes the formula evaluate to true. For each question, provide a single integer.

1. How many truth assignments satisfy $(p \land q) \leftrightarrow \neg r$?

2. How many truth assignments satisfy $(\neg q \leftrightarrow (r \land p)) \land \neg(q \to r)$?

---

### Logical Equivalence

For each question, answer **T** for true or **F** for false.

3. Determine whether $(p \lor q) \to r$ and $(p \to r) \lor (q \to r)$ are logically equivalent.

4. Determine whether $(p \to r) \land (q \to r)$ and $(p \lor q) \to r$ are logically equivalent.

---

### Argument Validity

For each question, determine whether the argument is valid. Answer **T** for true or **F** for false.

5. Premises: $p \to q$, $\neg q$. Conclusion: $\neg p$.

6. Premises: $p \to q$, $q$. Conclusion: $p$.

7. Premises: $p \to q$, $r \to q$, $p \lor r$. Conclusion: $q$.

---

### Negation

For each question, determine whether $G$ is a correct negation of $F$. Answer **T** for true or **F** for false.

8. $F: \forall x\,(P(x) \lor Q(x))$  
   $G: \exists x\,(\neg P(x) \land \neg Q(x))$

9. $F: \forall x\,\exists y\,R(x,y)$  
   $G: \forall x\,\forall y\,\neg R(x,y)$

---

### Recursive Sequences

For each question, provide a single letter as your answer.

10. Given the recurrence $a_n = 3a_{n-1} - 3$, $a_0 = 4$ for $n \ge 1$, which formula gives $a_n$ for all $n \ge 0$?

    - (A) $a_n = 4 \cdot 3^n$
    - (B) $a_n = 4 \cdot 3^{n+1} - \dfrac{3(3^{n+1}-1)}{2}$
    - (C) $a_n = 4$
    - (D) $a_n = 4 \cdot 3^n - \dfrac{3(3^n-1)}{2}$

11. Given the recurrence $a_n = 4a_{n-1} + 3$, $a_0 = 0$ for $n \ge 1$, which formula gives $a_n$ for all $n \ge 0$?

    - (A) $a_n = 4^{n+1} - 1$
    - (B) $a_n = 4^n - 1$
    - (C) $a_n = 3^n$
    - (D) $a_n = 0$

---

### Membership and Subsets

For each statement, answer **T** for true or **F** for false.

12. $\lbrace\lbrace 1,\varnothing\rbrace\rbrace \subseteq \lbrace 2,\varnothing,\lbrace 1,\varnothing\rbrace\rbrace$

13. $\lbrace\lbrace 1\rbrace,\lbrace 2\rbrace\rbrace \subseteq \lbrace 1,2,\lbrace 1\rbrace\rbrace$

---

### Power Sets and Cardinality

$|S|$ denotes the number of elements in $S$, and $\mathcal P(S)$ denotes the set of all subsets of $S$. For each question, provide a single integer.

14. Given $P = \lbrace 1,2,3,4,5,6,7\rbrace$ and $Q = \lbrace 5,6,7\rbrace$, compute $|\mathcal P(P-Q)|$.

15. Given $X = \lbrace a,b\rbrace$, $Y = \lbrace 1,2,3,4,5\rbrace$, and $Z = \lbrace 3,4\rbrace$, compute $|X \times (Y-Z)|$.

---

### Set Identities

$A^c$ denotes the complement of $A$. Answer **T** for true or **F** for false.

16. Let $A$, $B$, and $C$ be arbitrary sets. Determine whether the following set identity holds:

    $((A \cup B) \cap (A \cup C^c))^c = A^c \cap (B^c \cup C)$.

---

### Injective, Surjective, Bijective

For each function, choose one answer:

- (A) $f$ is bijective.
- (B) $f$ is injective but not surjective.
- (C) $f$ is not injective but surjective.
- (D) $f$ is neither injective nor surjective.

17. Let $f: \mathbb Z \times \mathbb Z \to \mathbb Z$ be defined by $f(x,y)=2x+5y-3$. Which of the above is true?

18. Let $f: \mathbb Z \to \mathbb Z$ be defined by $f(n)=6-n$. Which of the above is true?

---

### Relations on a Finite Set

19. Let $A=\lbrace 1,2,3,4\rbrace$ and let $R$ be a relation on $A$, where

    $R=\lbrace (1,1),(1,2),(1,3),(1,4),(2,2),(2,3),(3,3),(3,4),(4,1),(4,4)\rbrace$.

    Which of the following is true?

    - (A) $R$ is an equivalence relation.
    - (B) $R$ is reflexive and symmetric but not transitive.
    - (C) $R$ is reflexive and transitive but not symmetric.
    - (D) $R$ is symmetric and transitive but not reflexive.
    - (E) $R$ is reflexive but neither symmetric nor transitive.
    - (F) $R$ has none of these three properties.

---

### Relations on the Integers

20. Define a relation $R$ on $\mathbb Z \times \mathbb Z$ by $(a_1,b_1)\mathrel R(a_2,b_2)$ if and only if $3 \mid (a_1+b_1-a_2-b_2)$. Which of the following is true?

    - (A) $R$ is an equivalence relation.
    - (B) $R$ is reflexive and symmetric but not transitive.
    - (C) $R$ is reflexive and transitive but not symmetric.
    - (D) $R$ is symmetric and transitive but not reflexive.
    - (E) $R$ is reflexive but neither symmetric nor transitive.
    - (F) $R$ has none of these three properties.

---

## Part 2: Proof (40 points)

Present clear, fully justified answers. Each question is worth 10 points.

21. Let $m$ and $n$ be integers. Prove that if $m$ is even and $n$ is odd, then $m^2+3n$ is odd.

---

22. Prove by mathematical induction that for every integer $n \ge 1$,

    $\sum_{i=1}^{n}(2i-1)^2 = \frac{n(2n-1)(2n+1)}{3}$.

---

23. Let $A$ be a set of six integers chosen from $\lbrace 1,2,\ldots,10\rbrace$. Prove that $A$ contains two distinct elements whose sum is $11$.

---

24. Let $A$ be the set of all bit strings of length $4$ (for example, $0110 \in A$). Let $R$ be the relation defined on $A$ as follows: for bit strings $s$ and $t$ in $A$, we have $s\mathrel R t$ if and only if $s$ and $t$ contain the same number of 1s.

    1. **[4 points]** Is $R$ an equivalence relation? Prove your answer.
    2. **[3 points]** If $R$ is an equivalence relation, what are the distinct equivalence classes of $R$? List the elements of each class.
    3. **[3 points]** Let $S$ be the relation on $A$ defined by $s\mathrel S t$ if and only if $s$ and $t$ differ in exactly one bit position. Is $S$ an equivalence relation? Prove your answer.
