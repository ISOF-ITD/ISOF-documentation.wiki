# Sparse checkout

Hämtar viss mapp från Github repository.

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

# Exempel uppdatering
```
[perla331@uuc-isof001-t frageladanFull]$ git pull origin master
remote: Counting objects: 14, done.
remote: Compressing objects: 100% (5/5), done.
remote: Total 14 (delta 7), reused 14 (delta 7), pack-reused 0
Unpacking objects: 100% (14/14), done.
From https://github.com/ISOF-ITD/RadgivningsGUI
 * branch            master     -> FETCH_HEAD
Updating d20e8aa..4ca47b8
Fast-forward
 less/style-basic.less                |   72 +++++++++++++++++++++++++++++++++-
 scripts/components/FragaSvarItem.js  |    7 +--
 scripts/components/FragaSvarList.js  |    1 -
 scripts/components/FrageLadanForm.js |    8 ++--
 www/css/style-basic.css              |    2 +-
 www/js/app.js                        |   24 ++++++-----
 6 files changed, 92 insertions(+), 22 deletions(-)
```
