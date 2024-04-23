## Fork un répertoire:
![fork](https://github.com/DavidMoser777/Labo/assets/93717280/71f2f530-702f-4a83-adf7-2825251eee79)


## Cloner le répertoire:
`git clone https://github.com/DavidMoser777/Labo.git`

```bash
Cloning into 'Labo'...
remote: Enumerating objects: 3, done.
remote: Counting objects: 100% (3/3), done.
remote: Compressing objects: 100% (2/2), done.
remote: Total 3 (delta 0), reused 0 (delta 0), pack-reused 0
Receiving objects: 100% (3/3), done.
```
## Savoir d’où vient le répertoire: 
`git remote -v`

```bash
origin  https://github.com/DavidMoser777/Labo.git (fetch)
origin  https://github.com/DavidMoser777/Labo.git (push)
```

## Ajouter upstream (source du répertoire):
`git remote add upstream https://github.com/CPNV-ES-MON1/Labo.git`


## pull upstream:
`git pull upstream main`

```bash
remote: Enumerating objects: 4, done.
remote: Counting objects: 100% (4/4), done.
remote: Compressing objects: 100% (3/3), done.
remote: Total 3 (delta 0), reused 0 (delta 0), pack-reused 0
Unpacking objects: 100% (3/3), 1.06 KiB | 108.00 KiB/s, done.
From https://github.com/CPNV-ES-MON1/Labo
 * branch            main       -> FETCH_HEAD
 * [new branch]      main       -> upstream/main
Updating 117f0c1..75d9e99
Fast-forward
 home.html | 12 ++++++++++++
 1 file changed, 12 insertions(+)
 create mode 100644 home.html
```

## Savoir l'état du répertoire:
`git status`

```bash
On branch main
Your branch is ahead of 'origin/main' by 1 commit.
  (use "git push" to publish your local commits)

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        help.html

nothing added to commit but untracked files present (use "git add" to track)
```

## Créer du contenu:
`git add .`

`git commit -m "feat: add help page"`

```bash
[main 242c077] feat: add help page
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 help.html
```

`git status`
```bash
On branch main
Your branch is ahead of 'origin/main' by 1 commit.
  (use "git push" to publish your local commits)

Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        new file:   help.html
```

## Déposer sur le répertoire:
`git push`

```bash
Enumerating objects: 4, done.
Counting objects: 100% (4/4), done.
Delta compression using up to 12 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 309 bytes | 309.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To https://github.com/DavidMoser777/Labo.git
   117f0c1..242c077  main -> main
```