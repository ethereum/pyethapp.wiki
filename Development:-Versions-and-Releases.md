`pip install bumpversion` if not yet

in repo root:
`bumpversion patch` (or 'major' or 'minor')

this will update setup.py and setup.cfg and commit. check with `git logs`

`git push`
`git push --tags`

and since we have no travis automation yet:
`make release` which will relsease a new package.






