# Contribution Guide

This guide defines how to contribute in a startup-friendly but maintainable way.

## 1. General Rules

1. Everything must be written in English (code comments, docs, MR descriptions, and commit messages).
2. Keep contributions small and reviewable.
3. Use OOP design and SOLID principles where applicable.
4. Do not merge business logic changes without tests.

## 2. Code Style and Documentation

- Add comments for difficult or non-obvious logic.
- Do not add comments that only restate obvious code.
- All classes and functions must be documented.
- Use TSDoc/Javadoc-style comments depending on language.
- Class and file names must clearly describe what they are.

## 3. Angular Conventions

- Keep feature-based folder architecture.
- Split big components into smaller components, even if not reused yet.
- Do not put everything in one component file.
- Components should use at least 2 files: `.ts` and `.html`.
- Keep difficult (possibly reusable) business logic in services, not in components.

Naming examples:

- Service: `auth.service.ts`
- Component: `header.component.ts`
- Type/model: `user.type.ts`

## 4. Backend Conventions

Use Controller -> Service -> Repository architecture.

- Controller handles HTTP and validation.
- Service contains business logic.
- Repository handles data access.

## 5. Testing Before Merge

Required before merge:

- Unit tests for services and utility/business logic classes.
- Tests for edge cases in changed logic.

Recommended:

- Integration tests for critical flows.

## 6. Git and GitLab Workflow

Before starting implementation, a contributor must first check whether an issue already exists.

- If no issue exists yet, create one first.
- The issue must clearly describe the planned change (scope, motivation, and expected outcome).
- The merge request must link to that issue.

### 6.1 Create Branch

```bash
git checkout main
git pull origin main
git checkout -b feature/<short-description>
```

### 6.2 Commit Rules

- Keep commits focused and readable.
- Use imperative present tense in commit messages.
- Example format:

```text
add user type
```

```text
implemtent auth service
```

### 6.3 Rebase Policy

- Rebase is allowed and recommended before the first push to keep history clean and reduce unnecessary merge commits.

```bash
git checkout main
git pull origin main
git checkout feature/<short-description>
git rebase main
```

### 6.4 Open Merge Request

```bash
git push -u origin feature/<short-description>
```

Alternatively, you can create branch from an issue in GitLab and push to that branch.

MR must include:

1. Clear title and summary.
2. What changed and why.
3. Test evidence.
4. Linked issue/ticket.

### 6.5 Conflict Resolution

If you do not want to rebase, you can update your branch using merge and resolve conflicts the same way.

```bash
git fetch origin
git checkout feature/<short-description>
git merge origin/main
```

Then:

1. Check conflicted files with `git status`.
2. Resolve markers (`<<<<<<<`, `=======`, `>>>>>>>`) manually.
3. Stage resolved files: `git add <file>`.
4. Create merge commit: `git commit`.
5. Push branch: `git push`.

After conflicts are resolved, run tests again.

### 6.6 Squash & Delete Branch Policy

- Squashing before merge is possible, but recommended only when commits are small/noisy and not useful as separate history.
- Delte feature branch after merge to keep repository clean, but only if it is not needed for future work.

## 7. Quick Checklist

- [ ] Issue exists and planned change is described.
- [ ] Everything is written in English.
- [ ] Difficult logic has comments.
- [ ] Classes and functions are documented.
- [ ] Naming is clear and descriptive.
- [ ] Angular structure and file conventions are respected.
- [ ] Controller -> Service -> Repository is respected.
- [ ] Tests for changed logic are added and passing.
