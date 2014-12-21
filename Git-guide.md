# Git Hooks
## commit-msg
### ## Put following contents to the %project_dir%/.git/hooks/commit-msg
    `#!/bin/bash`
    `ticket=`git rev-parse --abbrev-ref HEAD | sed -e 's|_.*||'``
    `comment=`cat ``
    `search=`grep "$ticket" ``
    `if [ -n "$ticket" ] && [ -z "$search" ]`
    `then`
    `echo "[$ticket]: $comment" > `
    `fi`