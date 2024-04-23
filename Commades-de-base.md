## Fork un répertoire:
![fork](https://github.com/DavidMoser777/Labo/assets/93717280/71f2f530-702f-4a83-adf7-2825251eee79)


## Cloner le répertoire:
`git clone https://github.com/DavidMoser777/Labo.git`

`Cloning into 'Labo'...`
`remote: Enumerating objects: 3, done.`
`remote: Counting objects: 100% (3/3), done.`
`remote: Compressing objects: 100% (2/2), done.`
`remote: Total 3 (delta 0), reused 0 (delta 0), pack-reused 0`
`Receiving objects: 100% (3/3), done.`

## Savoir d’où vient le répertoire: 
`git remote -v`

## Ajouter upstream (source du répertoire):
`git remote add upstream https://github.com/CPNV-ES-MON1/Labo.git`

## pull upstream:
`git pull upstream main`

## Savoir l'état du répertoire:
`git status`


## Créer du contenu:
`git add .`

`git commit -m "raison du commit"`

`git status`

## Déposer sur le répertoire:
`git push`