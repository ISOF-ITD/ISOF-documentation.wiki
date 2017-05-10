# Sparse checkout

Hämtar vissa mapp från Github repository.

## Initialisera repository

```
mkdir sagenkarta
cd sagenkarta
git init
git config core.sparseCheckout true
git remote add -f origin https://github.com/ISOF-ITD/Sagenkarta-GUI.git
echo "www" > .git/info/sparse-checkout
git checkout [branchname] # ex: master
```

## Uppdatering

`git pull origin master`

## Hämta "fresh" från Github

Löser "branch" problem men skriver över alla lokala ändringar.

```
git checkout master
git reset --hard origin/master
```