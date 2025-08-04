# Branch for Release in Trunk-Based Development

---

## What is "Branch for Release"?

- **Just-in-time branching** - create release branches a few days before release
- **Developers continue** committing to trunk at full speed
- **Release branches are stable** - no continued development work
- **Fix bugs on trunk first**, then cherry-pick to release branch
- **CD teams may not need** release branches at all

---

## Branch for Release: Core Concept

> "Branch: only when necessary, on incompatible policy, late, and instead of freeze"
> — Laura Wingerd & Christopher Seiwald (1998's High-Level SCM Best Practices)

- If monthly production releases, bug-fix releases needed between planned releases
- Release branch provides stability while development continues on trunk
- The "incompatible policy" is that release branches "should not receive continued development work"

---

## Branch for Release Visualization

```
main ──────●──────●──────●──────●──────●──────
           │              │             │
           └─ release/1.2 ●─── tag v1.2  │
              │                          │
              └── hotfix ←───cherry-pick──┘
                  (fix in main first)
```

^ Trunk, release branches, planned/unplanned releases, and cherry-pick bug fixes

---

## Who Commits Where?

- **Developers commit at highest throughput to trunk**
- **No slowdown or freeze** around branch-cut or release
- **Developers as a group do not commit to release branch**
- Branch cut itself is a lightweight commit
- CI pipeline guards both trunk and active release branches

---

## Late Creation of Release Branches

- Some teams release from a tag on trunk without creating a branch
- Only create branch from release tag when a bug needs fixing
- Branches can be created **retroactively** if needed
- This supports point releases and bug fixes after "release from a tag"

---

## Fix Production Bugs on Trunk

### The Best Practice:
1. **Reproduce the bug on trunk**
2. **Fix it there with a test**
3. **Verify with CI server**
4. **Cherry-pick to release branch**
5. **Verify with CI on release branch**

---

## Cherry-Pick Direction is Critical

### Cherry-picks from trunk to branch ONLY

- **Never fix bugs on release branch first**
- Risk of forgetting to apply fix to trunk
- Could cause regression in production later
- Only reverse direction if absolutely cannot reproduce on trunk

```
main ──────●──────●──────●──────●──────●──────
           │              │             │
           └─ release/1.2 ●─── tag v1.2  │
              │                          │
              └── hotfix ←───cherry-pick──┘
                  (fix in main first)
```

---

## Google's Approach to Cherry-Picks

> "A release branch is typically a snapshot from trunk with an optional number of cherry-picks that are developed on trunk and then pulled into the branch."
> — Rachel Potvin, Google (2015)

- Google practices Trunk-Based Development
- Developers work from HEAD (most recent version)
- Branching for development is "exceedingly rare"
- Release branches use cherry-picks from trunk

---

## Merge Meister Role

- Single developer or pair responsible for cherry-pick merges
- Part-time activity with clear rules
- May require business representative sign-off
- Some teams use wiki or ticket system to audit changes
- Role may rotate among team members

---

## Patch Releases

- For bugs that need remediation in production
- Cherry-pick bug fix from trunk to release branch
- Create point release from same branch
- Consider using tag instead of branch when possible
- Can retroactively create branch from tag if needed

---

## Release Branch Deletion

- Delete release branches after release activity ceases
- Not immediately, but when release is no longer in production
- Usually when succeeding release branches have gone live
- Release branches are NOT merged back into trunk
- In Git, create tag before deleting to prevent garbage collection

---

## CD Teams and Release Branches

> High throughput, Continuous Delivery teams can ignore release branches

- If a problem occurs in production, use roll-forward strategy
- Fix the bug in trunk
- Release to production from trunk
- No need for release branches with this approach

---

## Key Takeaways

- Create release branches **just in time** (a few days before release)
- Fix bugs on **trunk first**, then cherry-pick to release branch
- **Never** fix on release branch first and cherry-pick back to trunk
- Release branches are **not for new development**
- Release branches can be created **retroactively** if needed
- CD teams may not need release branches at all

---

## Questions & Discussion

**What challenges do you foresee in implementing "Branch for Release" in your environment?**

**How would you handle the Merge Meister role in your team?**

**What tools or processes would you need to change to support this approach?**
