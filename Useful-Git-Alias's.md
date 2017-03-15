# Most useful Git Alias's

e.=explorer .
gl=git log --oneline --all --graph --decorate  $*
ls=ls --show-control-chars -F --color $*
pwd=cd
clear=cls
history=cat %CMDER_ROOT%\config\.history
unalias=alias /d $1
gs=git status  
gm=git merge  
git-feature=git checkout develop $t git pull $t git checkout -b feature/$1  
git-bug=git checkout develop $t git pull $t git checkout -b bug/$1  
gd=git checkout develop  
obg=C: $t cd C:\Work Space\Dev\Obrien.ProjectConnect 
prune=git fetch --all --prune  
undo=git checkout .  
git-hotfix=git checkout master $t git pull $t git checkout -b hotfix/$1  