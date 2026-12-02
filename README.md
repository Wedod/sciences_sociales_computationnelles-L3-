# Les Révolutions en perspective transatlantique : étude des traditions historiographiques française et américaine (Décembre 2025)

Projet de sciences sociales computationnelles et de bibliométrie, analysant la manière dont la littérature scientifique française et américaine aborde les Révolutions française (1789) et américaine (1776) depuis les années 1960 à partir des données de la base **OpenAlex**.

---

## Problématique et objectifs

Bien que les Révolutions américaine et française soient fréquemment mises en regard, leur historiographie s'est développée selon des traditions intellectuelles distinctes de chaque côté de l'Atlantique. Ce projet vise à objectiver ces écarts à grande échelle grâce aux métadonnées scientifiques (pays des auteurs, affiliations institutionnelles, thématiques, co-publications) :
- Les chercheurs français et américains mobilisent-ils les mêmes concepts et disciplines ?
- Chaque pays privilégie-t-il l'étude de sa propre révolution ?
- Quel est l'impact des collaborations internationales sur l'agenda de recherche ?

## Méthodologie

1. **Constitution et nettoyage du corpus (OpenAlex) :** Extraction et fusion de deux jeux de données ciblant les publications mentionnant *"french revolution"* ou *"american revolution"* (titre/résumé) avec au moins un auteur affilié en France ou aux États-Unis (gestion des hétérogénéités de formatage CSV, harmonisation et dédoublonnage).
2. **Analyse thématique et disciplinaire :** Exploration via nuages de mots (*wordclouds*) et comparaison des thèmes dominants selon la nationalité des auteurs.
3. **Analyse institutionnelle :** Filtrage des affiliations pour isoler les universités françaises et américaines (exclusion des hôpitaux, maisons d'édition, etc.) et identifier leurs spécialisations thématiques.
4. **Analyse des réseaux de collaboration :** Extraction des paires de pays co-auteurs impliquant la France ou les États-Unis et étude des convergences thématiques transnationales.

## Principaux résultats

- **Asymétrie nationale et biais de couverture :** Chaque pays publie majoritairement sur sa propre révolution (12 977 articles d'auteurs américains sur la Révolution américaine contre 4 955 sur la Révolution française ; 1 343 articles d'auteurs français sur la Révolution française contre 284 sur l'américaine), avec une forte surreprésentation globale des institutions américaines dans OpenAlex.
- **Deux traditions historiographiques marquées :**
  - **Approche française :** centrée sur l'histoire sociale, culturelle et politique (*Historical Studies and Socio-cultural Analysis*, *European Political History Analysis*, *French Historical and Cultural Studies*).
  - **Approche américaine :** fortement orientée vers le droit, les institutions et l'histoire constitutionnelle (*American Constitutional Law and Politics*), ainsi que les dynamiques coloniales et atlantiques.
- **Effet homogénéisant des collaborations FR–US :** Les co-publications franco-américaines dépassent les cadres nationaux pour se concentrer sur des approches transversales (*Historical Economic and Social Studies*, *Colonialism, slavery, and trade*).

## Auteurs / Autrices

- Titien Bernard
- Wedrik-Odal Caux
- Louison Dumont
- Manon Lasfargue
- Philomène Mojon-Doyard
