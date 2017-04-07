prerequisites: `pip install bumpversion gitchangelog`

NB! You do not need `mercurial`. `bumpversion` is supposed to function without it. If it still doesn't work it might be that your PATH variable is screwed up. Check that all elements of your PATH are readable!

1. pull from repo
2. run the unittests
3. checkout master
4. create a branch from there: ﻿⁠⁠⁠⁠`git checkout -b release-vnew.version.number﻿⁠⁠⁠⁠`
5. merge develop into it `git merge develop`
6. run `release.sh` with either ﻿⁠⁠⁠⁠patch﻿⁠⁠⁠⁠, ﻿⁠⁠⁠⁠minor﻿⁠⁠⁠⁠ or ﻿⁠⁠⁠⁠major﻿⁠⁠⁠⁠ (see [semver.org](http://semver.org/) for the definition of those)
7. run `gitk --all` to see that all went well (tag number should be the new version, changelog.rst should be up to date)
8. merge back to master and develop `git merge release-vnew.version.number`
9. remove release-vnew.version.number⁠⁠⁠⁠ branch `git branch -d release-vnew.version.number⁠⁠⁠⁠`
10. push changes to github `﻿⁠⁠⁠⁠git push --follow-tags`
11. push to pypi `﻿⁠⁠⁠⁠python setup.py sdist upload -r pypi﻿⁠⁠⁠⁠`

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

