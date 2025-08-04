---
marp: true
author: Phung Nguyen
date: 04 Aug 2025
theme: default
paginate: true
transition: fade
style: |
  .columns {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 1rem;
  }
  img[alt~="center"] {
    display: block;
    margin: 0 auto;
  }
  section.intro {
    background-color: #0D47A1;
    color: white;
  }
  section.important {
    background-color: #fdf2f2;
    color: #9b1c1c;
  }
---

<!-- _class: intro -->
<!-- _transition: zoom -->

# Branch for Release in Trunk-Based Development

---

<!-- _transition: slide -->

## Table of Contents

- What is "Branch for Release"?
- Who Commits Where?
- Late Creation of Release Branches
- Fixing Production Bugs on Trunk
- Cherry-Pick Direction is Critical
- Merge Meister Role
- Patch Releases
- Release Branch Deletion
- Key Takeaways
- Practical Example Walkthrough
- Q&A

---

<!-- _transition: slide -->

## What is "Branch for Release"?

- **Just-in-time branching** - create release branches a few days before release <!-- element: class="fragment" -->
- Developers continue committing to trunk at full speed <!-- element: class="fragment" -->
- **Release branches are stable** - no continued development work <!-- element: class="fragment" -->
- Fix bugs on trunk first, then cherry-pick to release branch <!-- element: class="fragment" -->

---

<!-- _transition: fade -->

## Who Commits Where?

<div class="columns">
<div>

### Developers

- Trunk only receives stable code <!-- element: class="fragment" -->
- Commit to trunk at full speed <!-- element: class="fragment" -->
- No slowdown during release <!-- element: class="fragment" -->
- Fix bugs on trunk first <!-- element: class="fragment" -->

</div>
<div>

### Release Manager (Merge Meister)

- Creates release branches <!-- element: class="fragment" -->
- Cherry-picks bug fixes <!-- element: class="fragment" -->
- Coordinates releases <!-- element: class="fragment" -->

</div>
</div>

---

<!-- _transition: slide -->

## Late Creation of Release Branches

- Can just release a tag on trunk without creating a branch <!-- element: class="fragment" -->
- Only create branch from release tag when a bug needs fixing <!-- element: class="fragment" -->
- Branches can be created **retroactively** if needed <!-- element: class="fragment" -->
- This supports point releases and bug fixes after "release from a tag" <!-- element: class="fragment" -->

---

<!-- _class: important -->
<!-- _transition: zoom -->

## Fixing Production Bugs on Trunk

### The Best Practice:

1. **Reproduce the bug on trunk** <!-- element: class="fragment" -->
2. **Fix it there with a test** <!-- element: class="fragment" -->
3. **Verify with tests or QA (no regression)** <!-- element: class="fragment" -->
4. **Cherry-pick to release branch** <!-- element: class="fragment" -->
5. **Verify with CI on release branch (regression before final deployment)** <!-- element: class="fragment" -->

---

<!-- _transition: slide -->

## Cherry-Pick Direction

### Cherry-picks from trunk to branch ONLY

<div class="columns">
<div>

- **Never fix bugs on release branch first** <!-- element: class="fragment" -->
- Risk of forgetting to apply fix to trunk <!-- element: class="fragment" -->
- Could cause regression in production later <!-- element: class="fragment" -->

---

<!-- _transition: slide -->

## Merge Meister Role

<div class="columns">
<div>

- Single developer or pair responsible for cherry-pick merges <!-- element: class="fragment" -->
- Part-time activity with clear rules <!-- element: class="fragment" -->
- Business representative sign-off <!-- element: class="fragment" -->

</div>
<div>

- Some teams use wiki or ticket system to audit changes <!-- element: class="fragment" -->
- Role may rotate among team members <!-- element: class="fragment" -->
- Coordinates with development and QA <!-- element: class="fragment" -->

</div>
</div>

---

<!-- _transition: fade -->

## Patch Releases

- For bugs that need remediation in production <!-- element: class="fragment" -->
- Cherry-pick bug fix from trunk to release branch <!-- element: class="fragment" -->
- Create point release from same branch <!-- element: class="fragment" -->
- Consider using tag instead of branch when possible <!-- element: class="fragment" -->
- Can retroactively create branch from tag if needed <!-- element: class="fragment" -->

---

<!-- _transition: slide -->

## Release Branch Deletion

- Delete release branches after release activity ceases <!-- element: class="fragment" -->
- Not immediately, but when release is no longer in production <!-- element: class="fragment" -->
- Usually when succeeding release branches have gone live <!-- element: class="fragment" -->
- Release branches are NOT merged back into trunk <!-- element: class="fragment" -->
- In Git, create tag before deleting to prevent garbage collection <!-- element: class="fragment" -->


---

<!-- _transition: slide -->

## Example: Branch for Release in Trunk-Based Development

Let's walk through a realistic branch for release workflow:

```sh
# Initialize a new repository
mkdir demo-app && cd demo-app
git init
git checkout -b main
```

Press <kbd>ctrl+e</kbd> to run this step and set up our repository.

![SVG diagram](presentation-3.svg) <!-- element: class="fragment" -->

---

<!-- _transition: fade -->

## Step 1: Initial Development on Main

```sh
# Create initial project structure
echo '# Demo Application' > README.md
echo 'console.log("App started");' > app.js
echo 'function getUser() { return { name: "User" }; }' > user.js
git add .
git commit -m "Initial project setup"
```

Press <kbd>ctrl+e</kbd> to execute and set up our project files.

```mermaid
gitGraph
    commit id: "Repository initialized"
```

---

<!-- _transition: slide -->

## Step 2: Feature Development on Main

```sh
# Add Feature A - New authentication module
echo 'function login(user, pass) { return user === "admin"; }' > auth.js
echo 'const auth = require("./auth.js");' >> app.js
git add .
git commit -m "Add authentication feature"

# Add Feature B - User profile enhancements
echo 'function getUser() { return { name: "User", role: "Member" }; }' > user.js
git add .
git commit -m "Enhance user profiles with roles"
```

```mermaid
gitGraph
    commit id: "Repository initialized"
    commit id: "Add authentication feature"
    commit id: "Enhance user profiles with roles"
```

---

<!-- _transition: fade -->

## Step 3: Create tag on main for release

```sh
# Assuming the latest commit is ready for release
git tag v1.0.0
```

Press <kbd>ctrl+e</kbd> to create the release branch and view the commit history.

```mermaid
gitGraph
    commit id: "Repository initialized"
    commit id: "Add authentication feature"
    commit id: "Enhance user profiles with roles" tag: "v1.0.0"
```

---

<!-- _transition: slide -->

## Step 4: Continue Development on Main

```sh
# Switch back to main and continue development
git checkout main

# Add Feature C - Notification system
echo 'function sendNotification(user, message) { console.log(`Notifying ${user}: ${message}`); }' > notifications.js
echo 'const notifications = require("./notifications.js");' >> app.js
git add .
git commit -m "Add notification system"
```

```mermaid
gitGraph
    commit id: "Repository initialized"
    commit id: "Add authentication feature"
    commit id: "Enhance user profiles with roles" tag: "v1.0.0"
    commit id: "Add notification system"
```

---

<!-- _transition: fade -->

## Step 5: Fix a Bug on for release v1.0.0 on Main

```sh
# Discover and fix a critical bug in the authentication module
git checkout main
echo 'function login(user, pass) { return user === "admin" && pass.length > 0; }' > auth.js
git add .
git commit -m "Fix critical auth bug: validate password length"
```

Press <kbd>ctrl+e</kbd> to fix the bug on main first.

```mermaid
gitGraph
    commit id: "Repository initialized"
    commit id: "Add authentication feature"
    commit id: "Enhance user profiles with roles" tag: "v1.0.0"
    commit id: "Add notification system"
    commit id: "Fix critical auth bug: validate password length"
```

## Step 6: Continue development on main

```sh
# Continue development on main
echo 'function logout() { console.log("User logged out"); }' >> auth.js
git add auth.js
git commit -am "Add logout functionality"
```

```mermaid
gitGraph
    commit id: "Repository initialized"
    commit id: "Add authentication feature"
    commit id: "Enhance user profiles with roles" tag: "v1.0.0"
    commit id: "Add notification system"
    commit id: "Fix critical auth bug: validate password length"
    commit id: "Add logout functionality"
```

---

<!-- _transition: zoom -->

## Step 7: Cherry-pick Fix to Release Branch and Tag the Release

We don't want to include the notification system in the current release. So we convert the tag 'v1.0.0' into a branch
and cherry-pick the bug fix.

```sh
# Cherry-pick the bug fix to release branch
git switch -c release/v1.0 main 
git cherry-pick main
```

Press <kbd>ctrl+e</kbd> to cherry-pick the bug fix from main to the release branch.

---

```mermaid
gitGraph
    commit id: "Repository initialized"
    commit id: "Add authentication feature"
    commit id: "Enhance user profiles with roles" tag: "v1.0.0"
    branch release/v1.0
    checkout main
    commit id: "Add notification..."
%%    merge release/v1.0 id: "Enhance user profiles with roles" tag: "v1.0.0"
    commit id: "Fix critical bug"
    checkout release/v1.0
    cherry-pick id: "Fix critical bug" tag: "v1.0.1"
    checkout main
    commit id: "New feature"
```
---

<!-- _transition: fade -->

## Step 8: Continue on Main with New Features

```sh
# Continue development on main
git checkout main
echo 'function logout() { console.log("User logged out"); }' >> auth.js
git commit -am "Add logout functionality"

# Show difference between main and release branch
git diff release/1.0..main --name-status
```

```mermaid
gitGraph
  commit id: "Repository initialized"
  commit id: "Add authentication feature"
  commit id: "Enhance user profiles with roles" tag: "v1.0.0"
  branch release/v1.0
  checkout main
  commit id: "Add notification..."
%%    merge release/v1.0 id: "Enhance user profiles with roles" tag: "v1.0.0"
  commit id: "Fix critical bug"
  checkout release/v1.0
  cherry-pick id: "Fix critical bug" tag: "v1.0.1"
  checkout main
  commit id: "New feature"
```

---

## Step 9: Handling Future Releases

```sh
# Create a new release branch for the next version
git switch -c release/v1.1 main
git tag v1.1.0
```

---
### Initializing the next release branch

```mermaid
gitGraph
  commit id: "Repository initialized"
  commit id: "Add authentication feature"
  commit id: "Enhance user profiles with roles" tag: "v1.0.0"
  branch release/v1.0
  checkout main
  commit id: "Add notification..."
  commit id: "Fix critical bug"
  checkout release/v1.0
  cherry-pick id: "Fix critical bug" tag: "v1.0.1"
  checkout main
  commit id: "New feature" tag: "v1.1.0"
```
---

### Delete the old release branch

```sh
# Delete the old release branch after it is no longer needed
git branch -d release/v1.0
```


```mermaid
gitGraph
  commit id: "Repository initialized"
  commit id: "Add authentication feature"
  commit id: "Enhance user profiles with roles" tag: "v1.0.0"
  commit id: "Add notification..."
  commit id: "Fix critical bug"
  commit id: "New feature" tag: "v1.1.0"
```

---

# The cycle continues...

```mermaid
gitGraph
    commit id: "Add notification..."
    commit id: "Fix critical bug"
    commit id: "New feature" tag: "v1.1.0"
    branch release/v1.1
    checkout main
    commit id: "Fix 1st critical bug"
    checkout release/v1.1
    cherry-pick id: "Fix 1st critical bug" tag: "v1.1.1"
    checkout main
    commit
    commit
    commit id: "Fix 2nd critical bug"
    checkout release/v1.1
    cherry-pick id: "Fix 2nd critical bug" tag: "v1.1.2"
    checkout main
    commit
    commit
```

---

<!-- _class: important -->
<!-- _transition: zoom -->

## Key Takeaways

- This strategy is suitable for products supporting multiple releases, long-term support (LTS) versions, or long release cycles <!-- element: class="fragment" -->
- Create release branches **just in time** (a few days before release) <!-- element: class="fragment" -->
- Release branches can be created **retroactively** if needed to cherry-pick bug fixes from the trunk. <!-- element: class="fragment" -->
