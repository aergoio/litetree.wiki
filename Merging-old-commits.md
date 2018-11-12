If we do _not_ need to keep the database state from some (probably old) commits then we can merge these commits into a single one. In this way we release database space to be used by future commits, decreasing the final database size.

Notice though that we are not able to create new branches starting from these merged commits because we discarded the branch state at those commits.


In the example bellow we have 5 commits on a single branch:

    (1)-(2)-(3)-(4)-(5)

If we merge commits 1 through 3 with this command:

    PRAGMA merge_commits master.1-3

The resulting data will be stored at the last commit (3) and commits 1 and 2 become inaccessible:

    (3)-(4)-(5)

We can also merge internal commits. If we instead merge commits 2 through 4 using this command:

    PRAGMA merge_commits master.2-4

The remaining result will be:

    (1)-(4)-(5)


## Sub-branches

When we have sub-branches as in the example bellow:

                   (5)
                  /
    (1)-(2)-(3)-(4)-(5)

We can merge commits that are not parent of child branches.

In the above example we cannot merge commit 4 into commit 5, but we can merge previous commits to commit 4.

If we merge commits 1 through 4 the result will be:

       (5)
      /
    (4)-(5)

And if we merge just commits 3 and 4 the result will be:

               (5)
              /
    (1)-(2)-(4)-(5)


## Usage

We can run the command on overlapping ranges.

#### Example:

After running this one: 

    PRAGMA merge_commits master.1-3

We can later run any of these:

    PRAGMA merge_commits master.1-5

    PRAGMA merge_commits master.2-5

    PRAGMA merge_commits master.3-5
