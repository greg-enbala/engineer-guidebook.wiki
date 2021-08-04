<img width="600px" src="https://raw.githubusercontent.com/greg-enbala/engineer-guidebook/main/images/synth.jpg" />

In general, we use a [centralized, distributed git
workflow](https://git-scm.com/book/en/v2/Distributed-Git-Distributed-Workflows#ch05-distributed-git). We have a single repository; e.g. [Enbala/vpp](https://github.com/Enbala/vpp) and developers create feature branches with their work and then pull requests to integrate that work into the primary branch for that [version](/process/versioning.md#concurrent-versions) of project; e.g. `2.2.x`, `4.0.x`, `main`.

## Feature flow

Generally, new features will be targeted for the next version of the software
and, as such, will likely target the `main` branch. However, in some cases, we
will be wrapping up medium-term features in a version branch while long-term
experimental features are actively being developed in `main`.

**If the ticket doesn't specify, you should ask which branch/version of the
product a feature should target.**

It is far easier to merge changes from an "older version" of the software to a
"newer version" than it is to backport changes from a "newer version" to an
"older version."

### Example steps

```shell
# prune references to deleted remote branches
git fetch -p

git checkout main

# bring the latest changes in, but only if we haven't accidentally committed to main
git merge --ff-only origin/main

# create our feature branch
git checkout -b feature/main/ticket-123_my-fancy-new-feature

## Do work

git commit

git push origin feature/main/ticket-123_my-fancy-new-feature

# Open pull request
```

## Bugfix flow

Bug fixes can be targeted at any active version of the product, often several.

You will need to know:

 1. The **_earliest_** version to target
 2. **_All_** versions to target

### Example steps

In this example, we will assume that the bug needs to be fixed in `2.3.x` and
`main`.

```shell
# prune references to deleted remote branches
git fetch -p

git checkout v2.3.x

# bring latest changes in, but only if we haven't accidentally committed to v2.3.x
git merge --ff-only origin/v2.3.x

# create our bugfix branch
git checkout -b bugfix/v2.3.x/ticket-124_my-fancy-bug-fix

## Do work

git commit

git push origin bugfix/v2.3.x/ticket-124_my-fancy-bug-fix

# Open pull request
```

After the example pull request is merged, you'll need to follow the [Merge
Up](#merging-up) process for porting the changes from `v2.3.x` to `main`.

## Merging up

When we have changes in an _older_ version that we want to bring into a _newer_
version, that's a merge-up. Here's how you should do it:

1.  Create a new feature branch from an LTS branch, targeting a new version
    (`main`). I like to use the form:
    `<kind_of_work>/<target>/<short_description>` for my branch names, so in
    this case: `maint/main/memoryleak-hotfix-merge-up`

```
git checkout -b maint/main/memoryleak-hotfix-merge-up origin/v2.1.x
```

2.  Merge new version into feature branch. Fix merge conflicts. This may be
    done repeatedly.

```
git checkout maint/main/memoryleak-hotfix-merge-up
git fetch origin
git merge --no-ff origin/main
```

The below diagram illustrates what the commits and branches might look like
after those steps.

```
--*--*--*--*--*--*--*---    main
               \     \  ↗
                *2----*2   maint/main/memoryleak-hotfix-merge-up
               /1
--*-------*---*---*------   v2.1.x
   \     /
    *---*   hotfix
```


## Extra Credit: Oops, Accidentally Added a Thing to Older Version

Sometimes we end up with things in "older version" branches that shouldn't be
there: we mistakenly targeted and merged a feature into that branch, we needed
to retroactively create a version branch from main and there was unpolished
work in it, etc. This situation occurs more often than one may think.

This presents one, safe way of handling this situation, but it is by no means
the _only_ way.

### Steps

1. Identify the SHAs of the commits to be removed from the older version.
2. Determine which other versions the feature needs to be in or out of.
3. Revert the change
4. Do a modified merge up, which reverts the revert

**Aside**: You might ask why we are reverting the revert or why we need to do a
merge-up at all since those changes already exist in the later versions. This
has entirely to do with commit references. In fact, we can probably expect that
the merge up will contain no actual content differences. If we revert a commit
of a newer version in an older version, that commit is effectively removed from
the older version; however, the next time one merges up from the old version to
the new version, git will recognize that the revert will need to come along too, at
which point the merge up will attempt to revert functionality you actually
_want_ in the newer version.