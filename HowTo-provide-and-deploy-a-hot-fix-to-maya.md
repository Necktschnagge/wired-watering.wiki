### Steps for a hot fix:

0. Merge (fast forward) maya-productive into maya-fallback if maya-productive is running properly to keep the old version!
1. Create your branch `fix-maya-...` on top of branch maya-productive!
2. Provide your changes using your own branch!
3. Create a Pull request `fix-maya-...` --> `maya-productive`
4. Merge Pull request created in (3) if all requirements are met.
5. Immediately create a Pull request `maya-productive` --> `main` to apply your hot-fix to the working standard.

### Expected handling of `main` and `maya-productive`

Note: `maya-productive` should never be commits ahead of `main`. The only case where this is allowed are required hot fixes. In this case `maya-productive` will possibly diverge from main, so any hot-fix has to become applied to `main` as soon as possible. Therefore we have (5).

Under normal circumstances, `main` may be ahead of `maya-productive` whenever new features or fixes had been merged. It may be wise to delay merging `main` into `maya-productive` because of possible outtages on update failure. Generally `maya-productive`should become updated from `main` as soon as a successful trouble shooting for update-deployment issues is no longer prevented by physical distances or anything similar.