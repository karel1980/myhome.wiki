
Clean up local branches which have been fully merged to develop:

    git branch --merged|grep -v '\*'|grep -v master|xargs -n 1 git branch -d 
