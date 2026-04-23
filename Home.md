Welcome to the CS690-FinalProject wiki!

# Clara’s Reading Companion – Project Overview

## Scenario: A Day in the Life of Clara
Clara is an avid reader who spends her day thinking about books—what she has read, what she owns, and what she wants to read next. Throughout her day, she encounters several problems:

- She is unsure if she is on pace to meet her yearly reading goal.
- She receives many book recommendations but loses track of them.
- She accidentally buys duplicate books because she forgets what she owns.
- She struggles to remember key points from books she finished weeks ago.
- She wants a single tool to organize her reading life.

This project aims to build a C# console application that solves these problems. Click [Here](https://github.com/Kalee-Coe/CS690-FinalProject/wiki/Scenario:-A-Day-in-the-Life-of-Clara) for the full view of the scenario. 

---

## Business Requirement

Clara needs a simple, easy‑to‑use digital tool that centralizes her reading life by allowing her to track owned books, books she wants to read, books she has finished, her notes, ratings, and her progress toward her yearly reading goal.

---

## Use Cases

### Use Case 1: Add a Book to My Library
Clara wants to add books she owns to her personal library and avoid duplicates.

**Linked Requirements:**  
- Functional: ([FR‑1 Add Book to Library](https://github.com/Kalee-Coe/CS690-MainProject/issues/1))
- Functional: ([FR‑2 Prevent Duplicate Library Entries](https://github.com/Kalee-Coe/CS690-MainProject/issues/2))

---

### Use Case 2: Add a Book to My To‑Read List
Clara wants to save recommendations so she doesn’t lose track of them.

**Linked Requirements:**  
- Functional: ([FR‑3 Add Book to To‑Read List](https://github.com/Kalee-Coe/CS690-MainProject/issues/3))
- Functional: ([FR‑4 Prevent Duplicate To‑Read Entries](https://github.com/Kalee-Coe/CS690-MainProject/issues/4))

---

### Use Case 3: Mark a Book as Finished
Clara wants to mark books as completed, add notes, and store a rating.

**Linked Requirements:**  
- Functional: ([FR‑5 Mark Book as Finished](https://github.com/Kalee-Coe/CS690-MainProject/issues/5))  
- Functional: ([FR‑6 Add Notes and Rating](https://github.com/Kalee-Coe/CS690-MainProject/issues/6))

---

### Use Case 4: View Reading Progress
Clara wants to see how many books she has finished and whether she is on pace for her yearly goal.

**Linked Requirements:**  
- Functional: ([FR‑7 Calculate Reading Progress](https://github.com/Kalee-Coe/CS690-MainProject/issues/7))
- Functional: ([FR‑8 Display Progress Summary](https://github.com/Kalee-Coe/CS690-MainProject/issues/8))

---

### Use Case 5: View Notes for Finished Books
Clara wants to revisit her thoughts on books she has completed.

**Linked Requirements:**   
- Functional: ([FR‑9 View Notes for Finished Books](https://github.com/Kalee-Coe/CS690-MainProject/issues/9))
- Functional: ([FR‑10 Select a Finished Book to View Notes](https://github.com/Kalee-Coe/CS690-MainProject/issues/10))

---

### Non-Functional Requirements
- Non‑Functional: ([NFR‑1 Simple and Clear Menu Navigation](https://github.com/Kalee-Coe/CS690-MainProject/issues/11))

---

### Constraints
- The UI will be console-based.
- You have to use dotnet latest version (10 currently)

---

### Prioritization

**High Priority: [FR‑1](https://github.com/Kalee-Coe/CS690-MainProject/issues/1), [FR‑2](https://github.com/Kalee-Coe/CS690-MainProject/issues/2), [FR‑3](https://github.com/Kalee-Coe/CS690-MainProject/issues/3), [FR‑4](https://github.com/Kalee-Coe/CS690-MainProject/issues/4)**

These requirements must be completed first because they establish Clara’s core reading collections. Without the ability to add books to her Library or To‑Read list, and prevent duplicates, the system cannot function meaningfully. These features form the foundation for all other operations, since every later requirement depends on having a reliable, searchable collection of books.

**Medium Priority: [FR‑5](https://github.com/Kalee-Coe/CS690-MainProject/issues/5), [FR‑6](https://github.com/Kalee-Coe/CS690-MainProject/issues/6), [FR‑7](https://github.com/Kalee-Coe/CS690-MainProject/issues/7), [FR‑8](https://github.com/Kalee-Coe/CS690-MainProject/issues/8), [NFR-1](https://github.com/Kalee-Coe/CS690-MainProject/issues/11)**

These requirements build on the established collections and enhance Clara’s ability to interact with her reading data. Marking books as finished, adding notes and ratings, and viewing reading progress all depend on the high‑priority features being in place. The non‑functional requirement (Simple and Clear Menu Navigation) also fits here because it improves usability but does not block core functionality. Together, these features allow Clara to meaningfully review and understand her reading habits.

**Low Priority: [FR‑9](https://github.com/Kalee-Coe/CS690-MainProject/issues/9), [FR-10](https://github.com/Kalee-Coe/CS690-MainProject/issues/10)**

These requirements provide additional refinement and convenience. Viewing notes for finished books and selecting a specific book to review are valuable features, but they rely entirely on earlier functionality. They enhance the user experience but are not essential for the system’s initial operation. Because they focus on deeper interaction rather than foundational behavior, they are assigned lower priority.

---

### Prototype

Click [Here](https://github.com/Kalee-Coe/CS690-FinalProject/wiki/Prototype) to view the prototype made using  [Excalidraw](https://excalidraw.com/)
