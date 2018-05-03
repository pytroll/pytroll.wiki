**WARNING: These instructions have been replaced by the `RELEASING.md` instructions in each repository. This page is only here for historical reference.**


***



prerequisites: `pip install bumpversion gitchangelog`

NB! You do not need `mercurial`. `bumpversion` is supposed to function without it. If it still doesn't work it might be that your PATH variable is screwed up. Check that all elements of your PATH are readable!

1. pull from repo
2. run the unittests
3. checkout master
4. create a branch from there: ﻿⁠⁠⁠⁠`git checkout -b new_release`
5. merge develop into it `git merge develop`
6. run `release.sh` with either ﻿⁠⁠⁠⁠patch﻿⁠⁠⁠⁠, ﻿⁠⁠⁠⁠minor﻿⁠⁠⁠⁠ or ﻿⁠⁠⁠⁠major﻿⁠⁠⁠⁠ (see [semver.org](http://semver.org/) for the definition of those)
7. run `gitk --all` to see that all went well (tag number should be the new version, changelog.rst should be up to date)
8. merge back to master and develop `git merge new_release`
9. remove new_release⁠⁠⁠⁠ branch `git branch -d new_release⁠⁠⁠⁠`
10. push changes to github `﻿⁠⁠⁠⁠git push --follow-tags`
11. To be able to push to pypi (after July 2017) make sure to have the latest versions of pip and setuptools and twine `pip install -U pip setuptools twine --user`
12. Build distribution `python setup.py sdist`
13. push to pypi `twine upload dist/<dist-filename>`. Be sure to remove any possible link to the old pypi in [`~/.pypirc`](https://docs.python.org/3/distutils/packageindex.html#pypirc) by removing the line with `repository = `. Twine will choose the best repository URL for you. You may have to also remove the lines for your username and password.



the `release.sh` script:

    #!/bin/bash
    if [[ $# -eq 0 ]] ; then
        echo 'You need to provide the level of bumping.'
        exit 0
    fi
    bumpversion $1
    TAG=$(git describe --tags)
    echo $TAG
    gitchangelog > changelog.rst
    git tag -d $TAG
    git add changelog.rst
    git commit -m "update changelog"
    git tag -a $TAG -m "$TAG"
    gitchangelog > changelog.rst
    git tag -d $TAG
    git add changelog.rst
    git commit --amend --no-edit
    git tag -a $TAG -m "$TAG"

