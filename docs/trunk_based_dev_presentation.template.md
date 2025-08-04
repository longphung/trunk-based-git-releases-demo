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

# Branch for Release in Trunk-Based Development

---


## What is "Branch for Release"?

- **Just-in-time branching** - create release branches a few days before release <!-- element: class="fragment" -->
- **Developers continue** committing to trunk at full speed <!-- element: class="fragment" -->
- **Release branches are stable** - no continued development work <!-- element: class="fragment" -->
- **Fix bugs on trunk first**, then cherry-pick to release branch <!-- element: class="fragment" -->
- Can retroactively create branches from tags when bugs need fixing <!-- element: class="fragment" -->
- Delete release branches after they're no longer needed in production <!-- element: class="fragment" -->

---

## Development Workflow

- Use feature flags to keep incomplete features off in production <!-- element: class="fragment" -->
- Keep main branch stable and releasable by integrating and testing frequently <!-- element: class="fragment" -->
- Automate tests and CI/CD to catch issues early <!-- element: class="fragment" -->

---

## Best Practices & Workflow

<div class="columns">
<div>

### Bug Fixing Process
1. **Reproduce & fix on trunk first** <!-- element: class="fragment" -->
2. **Cherry-pick to release branch** <!-- element: class="fragment" -->
3. **Never fix on release branch first** <!-- element: class="fragment" -->
4. Tag the release branch for deployment <!-- element: class="fragment" -->

</div>
<div>

### Team Organization
- **Release Manager/Merge Meister** coordinates cherry-picks <!-- element: class="fragment" -->
- Role can rotate among team members <!-- element: class="fragment" -->
- Use wiki/tickets to track cherry-picks <!-- element: class="fragment" -->
- This strategy can support business release signoffs.

</div>
</div>

---


## Example: Branch for Release in Trunk-Based Development

Let's walk through a realistic branch for release workflow:

```sh
# Initialize a new repository
mkdir demo-app && cd demo-app
git init
git checkout -b main
```

---


## Step 1: Initial Development on Main

```sh
# Create initial project structure
echo '# Demo Application' > README.md
echo 'console.log("App started");' > app.js
echo 'function getUser() { return { name: "User" }; }' > user.js
git add .
git commit -m "Initial project setup"
```

---

### Step 1: Repository Initialized

```mermaid
gitGraph
    commit id: "Repository initialized"
```

---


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

---

### Step 2: Features Added to Main

```mermaid
gitGraph
    commit id: "Repository initialized"
    commit id: "Add authentication feature"
    commit id: "Enhance user profiles with roles"
```

---


## Step 3: Create tag on main for release

```sh
# Assuming the latest commit is ready for release
git tag v1.0.0
```

---

### Step 3: First Release Tagged

```mermaid
gitGraph
    commit id: "Repository initialized"
    commit id: "Add authentication feature"
    commit id: "Enhance user profiles with roles" tag: "v1.0.0"
```

---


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

---

### Step 4: New Feature After Release

```mermaid
gitGraph
    commit id: "Repository initialized"
    commit id: "Add authentication feature"
    commit id: "Enhance user profiles with roles" tag: "v1.0.0"
    commit id: "Add notification system"
```

---


## Step 5: Fix a Bug on for release v1.0.0 on Main

```sh
# Discover and fix a critical bug in the authentication module
git checkout main
echo 'function login(user, pass) { return user === "admin" && pass.length > 0; }' > auth.js
git add .
git commit -m "Fix critical auth bug: validate password length"
```

---

### Step 5: Bug Fix on Main

```mermaid
gitGraph
    commit id: "Repository initialized"
    commit id: "Add authentication feature"
    commit id: "Enhance user profiles with roles" tag: "v1.0.0"
    commit id: "Add notification system"
    commit id: "Fix critical auth bug: validate password length"
```

---

## Step 6: Continue development on main

```sh
# Continue development on main
echo 'function logout() { console.log("User logged out"); }' >> auth.js
git add auth.js
git commit -am "Add logout functionality"
```

---

### Step 6: Further Development on Main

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


## Step 7: Cherry-pick Fix to Release Branch and Tag the Release

We don't want to include the notification system in the current release. So we convert the tag 'v1.0.0' into a branch
and cherry-pick the bug fix.

```sh
# Cherry-pick the bug fix to release branch
git switch -c release/v1.0 main 
git cherry-pick main
```

---

### Step 7: Cherry-pick to Release Branch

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


## Step 8: Continue on Main with New Features

```sh
# Continue development on main
git checkout main
echo 'function logout() { console.log("User logged out"); }' >> auth.js
git commit -am "Add logout functionality"

# Show difference between main and release branch
git diff release/1.0..main --name-status
```

---

### Step 8: Ongoing Development on Main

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

### Step 9: Creating Next Release Branch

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

## Step 10: Delete the old release branch

```sh
# Delete the old release branch after it is no longer needed
git branch -d release/v1.0
```

---

### Step 10: Cleanup After Old Release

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

## The cycle continues...

---

### Ongoing Release Cycle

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

## Key Takeaways

- This strategy is suitable for products supporting multiple releases, long-term support (LTS) versions, or long release cycles <!-- element: class="fragment" -->
- Create release branches **just in time** (a few days before release) <!-- element: class="fragment" -->
- Release branches can be created **retroactively** if needed to cherry-pick bug fixes from the trunk. <!-- element: class="fragment" -->
