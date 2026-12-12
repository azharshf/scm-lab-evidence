# Session 2 Reflection

## Q1. How do Issues and pull requests together support change control?

An Issue records why a change is needed and what "done" means through its acceptance criteria, while a pull request holds the actual change and the review of it. In my repository, issue #1 described the need for a traceability template, my commit message referenced #1, and pull request #2 contained "Closes #1". Because of this link, GitHub closed the issue automatically when the pull request was merged, so anyone can follow the chain from the reason, to the code, to the review, to the merge commit 979c00f.

## Q2. Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?

The conflict happened because branch-a and branch-b both started from the same base commit and both changed the same line of session2/conflict-demo.md, one to "staging" and the other to "production". After branch-a was merged into main, Git could not decide which value was correct for branch-b, so it stopped and asked me to choose. A team can reduce such conflicts by pulling often, keeping branches small and short-lived, merging frequently, and agreeing who owns which files or settings.

## Q3. What would be lost if people merged straight into main without a pull request?

Without a pull request there is no review step, so mistakes go straight into main where everyone depends on them. The discussion and review comments that explain why a change was accepted would also be lost. Most importantly for maintenance, there would be no link between the change and its Issue, so later it would be hard to trace why a line was changed or which request it belonged to.
