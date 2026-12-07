# PumpCare AI — Maintenance prédictive OCP

## Présentation

Projet de fin d'année portant sur le développement d'un système intelligent d'aide au diagnostic des pannes des motopompes des laveries de phosphate de l'OCP.

Le projet combine le Machine Learning, l'intelligence artificielle explicable et les pratiques MLOps.

## Objectifs

- Analyser et préparer les données industrielles.
- Diagnostiquer les différents types de pannes.
- Entraîner et comparer sept modèles de Machine Learning.
- Traiter le déséquilibre des classes.
- Expliquer les prédictions avec SHAP.
- Assurer la reproductibilité et le versionnement des expérimentations.
- Développer une application interactive avec Streamlit.

## Dataset

AI4I 2020 Predictive Maintenance Dataset.

- Source : UCI Machine Learning Repository.
- Auteur : Stephan Matzka.
- Observations initiales : 10 000.
- Colonnes initiales : 14.
- Données synthétiques.
- Licence : CC BY 4.0.

https://doi.org/10.24432/C5HS5C

## Technologies

Python, Pandas, NumPy, Scikit-learn, XGBoost, LightGBM, SHAP, Git, DVC, MLflow, Prefect, Streamlit, Docker et GitHub Actions.

## Feuille de route

- [ ] Partie 1 — Initialisation et exploration des données
- [ ] Partie 2 — Préparation des données
- [ ] Partie 3 — Modèles de référence
- [ ] Partie 4 — Modèles avancés
- [ ] Partie 5 — Optimisation et rééquilibrage
- [ ] Partie 6 — Évaluation et sélection
- [ ] Partie 7 — Explicabilité SHAP
- [ ] Partie 8 — Industrialisation MLOps
- [ ] Partie 9 — Application Streamlit
- [ ] Partie 10 — Déploiement et finalisation

## Limites

Le projet repose sur un dataset synthétique. La solution constitue une preuve de concept nécessitant une validation sur des données industrielles réelles avant toute utilisation opérationnelle.