(Note: this page is a draft.)

### Scope ###
To prevent conflicts, issues, and other annoyances, This page discusses practices and guidelines for new commits (both pull requests and official contributors).  Feel free to provide feedback.

### WHICH REPO? ###

Normally, we make all pull requests to the development branch. Don't make any patches to the stable master branch unless it is a serious bug fix. If there is enough interest, we may open another branch or two for "experimental" versions.

__For the master branch__:
the
Only bug fixes are going into the master branch.  If the same code is bugged in the development branch, create a separate PR for it in accordance with the development branch guidelines.  Only submit the specific files you are changing when using `git add`; i.e - 
```
git add src/api/player.py
git add src/proxy.py
git commit -m "just changing something in player.py and proxy.py!"
git push origin master
```

__For the development branch__:

Make your desired changes and ___don't run the build script___.

The idea is that we don't want everyone pushing their own builds - it'll get confusing pretty quickly once we have multiple people working simultaneously and pushing code. This is to prevent creating duplicate build numbers and limit inconsistency between everyone's versions.

### Other guidelines... ###

 - PEP-8 code please!  The only exception is the plugin API where mixedCase is the historic norm.

 - Make sure your code will run on both Python 2.7 and 3.5 (and above) as a minimum.

 - Ensure you 'git pull' regularly and especially _right before_ you start creating new code.

 - Avoid holding onto code fixes for a long time.
