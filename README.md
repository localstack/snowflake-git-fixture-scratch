# snowflake-git-fixture-scratch

Test-only Git fixture for snowflake-rs Snowflake Cloud captures of
`ALTER STREAMLIT ... PULL` (SQL) and the REST Streamlit `:pull` action.
Contains no real code: one synthetic Streamlit app.

## Refs

| Ref | Commit | `streamlit_app.py` prints |
| --- | --- | --- |
| `main` | A (stable, never moved) | `fixture v1` |
| tag `fixture-v1` | A | `fixture v1` |
| tag `fixture-v2` | B (child of A) | `fixture v2` |
| branch `pull-target` | A or B | **advanced deliberately** |

`pull-target` is the only moving ref. A maintainer (a human, never a test or
pipeline worker) moves it between A and B so that one Snowflake Git
repository object can observe a changed head on the same branch.

## Advance / reset (maintainers only)

```sh
# advance pull-target A -> B (fast-forward)
git push origin fixture-v2^{commit}:refs/heads/pull-target
# reset pull-target back to A
git push --force origin fixture-v1^{commit}:refs/heads/pull-target
```

Do not move `main` or the tags.
