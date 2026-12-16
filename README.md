# Projet CORBLIN Aurélien DevWebFramework 2026
Projet qui va servire à valider la fin de ma formation.
## Prerequis
- Un éditeur de texte comme VSCode
- Git
- Docker Desktop
- Node.js (version LTS), pour les outils de qualite de code
## Installation
git clone https://github.com/Ilaria-Digital-School/Projet.DeveloppeurWebFramework.Corblin.Aurelien.2026.git
cd Projet.DeveloppeurWebFramework.Corblin.Aurelien.2026
npm install
## Lancer le site
docker compose up -d
Le site est accessible sur http://localhost:8080
Pour arreter : docker compose down
## Qualite du code
- Analyser le code : npm run lint
## Organisation du travail
- Une branche par tâche (chore/..., docs/...), fusionnee par Pull Request
- Commits au format Conventional Commits (chore:, feat:, fix:, docs:)