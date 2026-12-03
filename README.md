# Gestion du prix Goncourt

Application console réalisée pour une évaluation métier Python. Elle suit les livres candidats, les tours de sélection et les résultats d’un jury fictif.

## Fonctionnalités

- Consulter les livres de la sélection en cours.
- Accéder aux menus membre du jury et président. Le président peut avancer à la sélection suivante, consulter les votes et afficher le livre en tête.
- Simuler les votes à partir des données et des méthodes de démonstration. La simulation ne doit pas être présentée comme une saisie individuelle des votes prête pour un usage réel.

## Technologies et structure

Python 3, PyMySQL et MySQL. Les entités sont dans `goncourt/models/`, les accès SQL dans `goncourt/daos/` et les parcours console dans `goncourt/menu.py`. Les diagrammes PlantUML et le modèle conceptuel sont dans [`doc/uml/`](doc/uml/).

## Installation et lancement

```bash
git clone https://github.com/john7440/Evaluation-Metier-Python.git
cd Evaluation-Metier-Python
python -m venv .venv
```

Activer l’environnement avec `./.venv/Scripts/Activate.ps1` sous PowerShell ou `source .venv/bin/activate` sous Linux/macOS, puis exécuter `python -m pip install PyMySQL`.

Créer une base locale **vide** nommée `goncourt` et y importer [`bdd/goncourt.sql`](bdd/goncourt.sql). Depuis un terminal Bash, par exemple :

```bash
mysql -u utilisateur_local -p goncourt < bdd/goncourt.sql
```

Remplacer `utilisateur_local` par le compte MySQL de développement et adapter la connexion dans `goncourt/daos/dao.py`, sans commiter de secrets.

```bash
python -m goncourt.main
```

Le script SQL contient des `DROP TABLE` et le menu propose une réinitialisation de test. Utiliser uniquement une base d’exercice.
