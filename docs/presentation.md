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

## What is "Branch for Release"?

- **Just-in-time branching** - create release branches a few days before release <!-- element: class="fragment" -->
- **Developers continue** committing to trunk at full speed <!-- element: class="fragment" -->
- **Release branches are stable** - no continued development work <!-- element: class="fragment" -->
- **Fix bugs on trunk first**, then cherry-pick to release branch <!-- element: class="fragment" -->
- **CD teams may not need** release branches at all <!-- element: class="fragment" -->

---

<!-- _transition: fade -->

## Branch for Release: Core Concept

> "Branch: only when necessary, on incompatible policy, late, and instead of freeze"
> — Laura Wingerd & Christopher Seiwald (1998's High-Level SCM Best Practices)

- If monthly production releases, bug-fix releases needed between planned releases <!-- element: class="fragment" -->
- Release branch provides stability while development continues on trunk <!-- element: class="fragment" -->
- The "incompatible policy" is that release branches "should not receive continued development work" <!-- element: class="fragment" -->

---

<!-- _transition: slide -->

## Branch for Release Visualization

![Branch for Release Visualization](presentation-1.svg)

^Trunk, release branches, planned/unplanned releases, and cherry-pick bug fixes

---

<!-- _transition: fade -->

## Who Commits Where?

<div class="columns">
<div>

### Developers
- Commit to trunk at full speed <!-- element: class="fragment" -->
- No slowdown during release <!-- element: class="fragment" -->
- Fix bugs on trunk first <!-- element: class="fragment" -->

</div>
<div>

### Release Manager
- Creates release branches <!-- element: class="fragment" -->
- Cherry-picks bug fixes <!-- element: class="fragment" -->
- Coordinates releases <!-- element: class="fragment" -->

</div>
</div>

---

<!-- _transition: slide -->

## Late Creation of Release Branches

- Some teams release from a tag on trunk without creating a branch <!-- element: class="fragment" -->
- Only create branch from release tag when a bug needs fixing <!-- element: class="fragment" -->
- Branches can be created **retroactively** if needed <!-- element: class="fragment" -->
- This supports point releases and bug fixes after "release from a tag" <!-- element: class="fragment" -->

---

<!-- _class: important -->
<!-- _transition: zoom -->

## Fix Production Bugs on Trunk

### The Best Practice:
1. **Reproduce the bug on trunk** <!-- element: class="fragment" -->
2. **Fix it there with a test** <!-- element: class="fragment" -->
3. **Verify with CI server** <!-- element: class="fragment" -->
4. **Cherry-pick to release branch** <!-- element: class="fragment" -->
5. **Verify with CI on release branch** <!-- element: class="fragment" -->

---

<!-- _transition: slide -->

## Cherry-Pick Direction is Critical

### Cherry-picks from trunk to branch ONLY

<div class="columns">
<div>

- **Never fix bugs on release branch first** <!-- element: class="fragment" -->
- Risk of forgetting to apply fix to trunk <!-- element: class="fragment" -->
- Could cause regression in production later <!-- element: class="fragment" -->

</div>
<div>

![Cherry-pick visualization](presentation-2.svg)

</div>
</div>

---

<!-- _transition: fade -->

## Google's Approach to Cherry-Picks

> "A release branch is typically a snapshot from trunk with an optional number of cherry-picks that are developed on trunk and then pulled into the branch."
> — Rachel Potvin, Google (2015)

- Google practices Trunk-Based Development <!-- element: class="fragment" -->
- Developers work from HEAD (most recent version) <!-- element: class="fragment" -->
- Branching for development is "exceedingly rare" <!-- element: class="fragment" -->
- Release branches use cherry-picks from trunk <!-- element: class="fragment" -->

---

<!-- _transition: slide -->

## Merge Meister Role

<div class="columns">
<div>

- Single developer or pair responsible for cherry-pick merges <!-- element: class="fragment" -->
- Part-time activity with clear rules <!-- element: class="fragment" -->
- May require business representative sign-off <!-- element: class="fragment" -->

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

<!-- _transition: fade -->

## CD Teams and Release Branches

> High throughput, Continuous Delivery teams can ignore release branches

<div class="columns">
<div>

### Roll-forward strategy:
- Fix the bug in trunk <!-- element: class="fragment" -->
- Release to production from trunk <!-- element: class="fragment" -->
- No need for release branches <!-- element: class="fragment" -->

</div>
<div>

### Benefits:
- Simpler workflow <!-- element: class="fragment" -->
- Faster remediation <!-- element: class="fragment" -->
- Less code duplication <!-- element: class="fragment" -->

</div>
</div>

---

<!-- _class: important -->
<!-- _transition: zoom -->

## Key Takeaways

- Create release branches **just in time** (a few days before release) <!-- element: class="fragment" -->
- Fix bugs on **trunk first**, then cherry-pick to release branch <!-- element: class="fragment" -->
- **Never** fix on release branch first and cherry-pick back to trunk <!-- element: class="fragment" -->
- Release branches are **not for new development** <!-- element: class="fragment" -->
- Release branches can be created **retroactively** if needed <!-- element: class="fragment" -->
- CD teams may not need release branches at all <!-- element: class="fragment" -->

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

![SVG diagram](presentation-4.svg) <!-- element: class="fragment" -->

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

![SVG diagram](presentation-5.svg) <!-- element: class="fragment" -->

---

<!-- _transition: fade -->

## Step 3: Create Release Branch

```sh
# Create a release branch just before release
git checkout -b release/1.0 main
git log --oneline --graph
```

Press <kbd>ctrl+e</kbd> to create the release branch and view the commit history.

![SVG diagram](presentation-6.svg) <!-- element: class="fragment" -->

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

![SVG diagram](presentation-7.svg) <!-- element: class="fragment" -->

---

<!-- _transition: fade -->

## Step 5: Fix a Bug on Main

```sh
# Discover and fix a critical bug in the authentication module
git checkout main
echo 'function login(user, pass) { return user === "admin" && pass.length > 0; }' > auth.js
git add .
git commit -m "Fix critical auth bug: validate password length"
```

Press <kbd>ctrl+e</kbd> to fix the bug on main first.

![SVG diagram](presentation-8.svg) <!-- element: class="fragment" -->

---

<!-- _transition: zoom -->

## Step 6: Cherry-pick to Release Branch

```sh
# Cherry-pick the bug fix to release branch
git checkout release/1.0
git cherry-pick main
```

Press <kbd>ctrl+e</kbd> to cherry-pick the bug fix from main to the release branch.

![Cherry-pick visualization](presentation-8.svg) <!-- element: class="fragment" -->

---

<!-- _transition: slide -->

## Step 7: Tag the Release

```sh
# Tag the release
git tag v1.0.1
git log --oneline --graph --all
```

Press <kbd>ctrl+e</kbd> to tag the release and view the complete history.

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

---

<!-- _class: intro -->
<!-- _transition: zoom -->

## Questions & Discussion

**What challenges do you foresee in implementing "Branch for Release" in your environment?**

**How would you handle the Merge Meister role in your team?**

**What tools or processes would you need to change to support this approach?**
