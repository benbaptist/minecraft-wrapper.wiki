Note: the following page is a draft. 

To prevent conflicts, issues, and other annoyances, I'd like to make a page discussing practices and guidelines for new commits (both pull requests and official contributors). 

# Prepare your git #
Assuming this has no negative effects on git, add the following files to your .gitignore
```
docs/Wrapper.py.md5
docs/version.json
Wrapper.py
```
The idea is that I don't want other people pushing their own builds - it'll get confusing pretty quickly once we have multiple people working simultaneously and pushing code. If their build is out of date and needs their codebase to be merged, it'll require a re-build anyways and it'll just be confusing to work with incrementing build IDs when everyone is out of sync.

Please push all code to the development branch. Don't make any patches to the stable branch, as your bug might already be fixed in development and we don't want touch the master branch for any purposes other than pushing new stable releases. 