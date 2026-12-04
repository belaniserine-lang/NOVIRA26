# NOVIRA-26 — Analyse de données patients

Travaux pratiques d'analyse de données (Python / pandas) sur 2 400 patients fictifs
atteints d'un virus respiratoire fictif, traités par AVX-7 ou par les soins standards.

## Fichiers
- `NOVIRA26.csv` : données brutes
- `NOVIRA26_cleaned.csv` : données nettoyées
- `TPNOVIRA26.ipynb` : notebook d'analyse (Google Colab)
- `README NOVIRA26.md` : consignes du TP

## Utilisation
1. Ouvrir le notebook dans Google Colab
2. Téléverser `NOVIRA26.csv` dans le panneau Files
3. Exécuter les cellules dans l'ordre

## Conclusion
Au premier regard, AVX-7 semble moins efficace : 30,9 % des patients sous AVX-7 ont été hospitalisés, contre 15,7 % avec les soins standards.

Mais cette comparaison est trompeuse. Le groupe AVX-7 contient 47,3 % de patients à haut risque, contre seulement 3,1 % dans le groupe soins standards. Les patients les plus graves ont donc reçu AVX-7 plus souvent, et ils sont naturellement plus souvent hospitalisés.

 les traitements à l'intérieur de chaque groupe de risque, le résultat s'inverse. Les patients sous AVX-7 sont moins hospitalisés dans les trois groupes :
- risque faible : 2,6 % contre 9,1 %,
- risque modéré : 16,5 % contre 29,1 %,
- risque élevé : 51,3 % contre 68,6 %.

Les quatre hôpitaux ont des taux proches (environ 20 %), donc l'hôpital ne semble pas expliquer ces différences.

**Limites :** les données sont observationnelles et les patients n'ont pas été tirés au sort pour recevoir un traitement. On ne peut donc pas prouver qu'AVX-7 fonctionne : on observe seulement qu'il est associé à moins d'hospitalisations à risque égal. Je n'ai pas fait de test statistique, et d'autres facteurs (âge, vaccination, comorbidités) peuvent jouer.

