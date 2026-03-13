## 1. Categories
The branch you create should always match the Trello todo. There are a few predefined categories a branch could fall under:

- `feature/`
- `bug/`
- `art/`
- `release/`

After the category, you should add `_` followed by the user story number and the issue name (kabab-case).

**Example branch names:**

- `feature/15_player-movement`
- `bug/22_fix-pathfinding`
- `art/18_enemy-sprites`

---

## 2. Versioning
We follow a 3-part versioning system: `{0}.{1}.{2}`

- **{0}** – Public release  
- **{1}** – Weekly sprint release  
- **{2}** – Bugfix release outside of regular sprint  

**Example:**

- `1.5.0` → public release with weekly features  
- `0.6.1` → bugfix only

---

## 3. Branch Flow
```
feature/bug/art → develop → release → main
```
**Steps:**

1. Create a branch for your task (feature/bug/art) using the naming convention.  
2. Implement your changes.  
3. Push branch to GitHub.  
4. Create a **Merge Request (MR)** to `develop`.

---

## 4. Merge Requests & Code Review

- Every MR must be **reviewed by a different developer**.  
- MR template:
```
[link to the Trello card]

What's New:
[what you did]

How to Test:
[how to test your changes]
```

- Only after approval, merge into `develop`.  
- **Release branches** are created weekly from `develop`. All changes in that sprint go into the release.

### Code Review

- The code reviewer checks all changed files to ensure that all the [Code Conventions](https://github.com/Wes34840/Exams_Group1/wiki/Code-Conventions) and Git Flow conventions are correctly implemented. If not, they comment on the merge request to have it fixed.  
- When something is wrong in a file, they leave a comment on the file via “Files changed.”  
- When the review is finished, it’s sent back, and the assignee must fix the issues and request a new review afterward.
---

## 5. Commits

- Each commit must include a **description of what you did**.

Example:
```
Fixed missing categories, and spelling mistakes
```
---

## 6. Trello Integration

- Each MR starts with a link to the Trello card.  
- Trello card tracks progress of user stories/tasks.  
- MR description must include:  
  1. What you did  
  2. How to test  
  3. Link to Trello task

---

## 7. Bi-Weekly Release Process

1. At the end of the sprint, create a **release branch** from `develop`:
```
release/{weekly-version}
```
2. QA test the release branch.  
3. Merge release branch into `main`.  
4. Tag the release version in Git.  
5. Write down bugs in `develop` if hotfixes were applied.