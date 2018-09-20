# Récupérer la DB de prod en local

Exécuter la commande suivante dans le terminal:
**Ubuntu:** `bash db/scripts/pull_db.sh`

**macOS:** `??? db/scripts/pull_db.sh`

**Effet:** Le script force un db:drop de la DB locale, récupère le dump (sauvegarde de la DB sur Heroku) de la prod, puis db:create et seed la nouvelle DB avec les entrées du dump.