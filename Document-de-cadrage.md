# La baisse du pouvoir d’achat chez les étudiants

**Document de cadrage - Groupe 12**

Flavien BONTEMPS & André da Conceição

Visualisation de données - Master 2, Lyon 1 - 13 décembre 2026

## 1. Problème abordé et besoin

**Les ressources et les aides des étudiants suivent-elles la hausse des prix ?** Nous comparerons l’évolution des prix et des bourses depuis 2020. Les enquêtes sur les ressources et les difficultés financières compléteront l’analyse. L’objectif est de comprendre ce qui pèse sur le budget étudiant.

## 2. Public et tâches

Les étudiants sont le public principal ; les associations étudiantes constituent un public secondaire. Trois tâches guideront l’exploration :

- **Repérer les plus fortes hausses de prix depuis 2020**, en choisissant une période et une catégorie : alimentation, loyers ou transports.

- **Comparer l’évolution des bourses et des prix**, pour un même échelon de bourse, afin de voir si l’aide augmente aussi vite que les prix.

- **Comparer la part d’étudiants déclarant des difficultés financières en 2016, 2020 et 2023**, pour voir si ces difficultés deviennent plus fréquentes.

## 3. Sources de données

- **INSEE** : évolution mensuelle des prix de janvier 2020 à novembre 2026 : alimentation et boissons non alcoolisées, loyers, transports de passagers et ensemble des prix. Ces données concernent l’ensemble des ménages, pas spécifiquement les étudiants. [1]

- **Bourses** : montants des huit échelons de bourse pour les rentrées 2020 à 2026. Une bourse ne représente qu’une partie des ressources d’un étudiant. [2]

- **OVE (Observatoire national de la vie étudiante)** : ressources mensuelles moyennes en 2020 et 2023 ; part des étudiants déclarant des difficultés financières importantes ou très importantes : 23 % en 2016, 20 % en 2020 et 26 % en 2023. Ces enquêtes interrogent des étudiants différents à chaque édition. [3]

Nous comparerons l’évolution des bourses à celle des prix, au mois de septembre de chaque année. Si une donnée manque, nous garderons uniquement les années disponibles dans les deux sources. Les enquêtes de l’OVE seront présentées séparément pour décrire les ressources et les difficultés des étudiants.

Un sondage anonyme de 12 questions pourra compléter l’analyse : budget, logement, travail et dépenses abandonnées faute d’argent. Nous viserons cinquante réponses dans plusieurs formations. Ces réponses décriront uniquement les participants. Le projet reste réalisable sans ce sondage.

## 4. Travaux connexes et inspirations

- **INSEE, simulateur d’inflation** : le choix de la période facilite la lecture de l’évolution des prix. Nous ajouterons une comparaison avec les bourses, absentes de cet outil. [1]

- **OVE, "La crise dans le rétroviseur ?"** : les résultats sont accompagnés de définitions précises, mais les graphiques ne sont pas interactifs. Nous afficherons les valeurs et les explications lorsqu’une année est sélectionnée. [3]

- **FAGE, coût de la rentrée 2026** : le détail des dépenses rend le budget concret, mais correspond à un profil étudiant précis. Nous indiquerons ce profil près des montants. Les changements de méthode limitent les comparaisons entre années. [4]

## 5. Organisation du groupe

Flavien préparera les données et développera le graphique sur les prix. André développera les graphiques sur les bourses et les difficultés financières. **Tous deux participeront à la conception, au code et à la documentation**. Chacun relira le travail de l’autre. Nous échangerons par messagerie et suivrons les tâches sur GitHub.

Sessions communes prévues hors cours, en complément du travail individuel :

| **Période** | **Travail prévu** |
| --- | --- |
| 14-17 décembre, 2 h | Données et premier graphique |
| 18 décembre, 1 h | Évaluation croisée des cadrages |
| 19-22 décembre, 2 h | Autres graphiques et interactions |
| 28-30 décembre, 2 h | Mise en page et éventuel sondage |
| 4-5 janvier, 2 h | Vérification avant le suivi du 6 janvier |
| Avant la soutenance, 2 h | Essais et préparation de la démonstration |

## 6. Esquisses initiales et choix techniques

Les esquisses présentent trois graphiques : prix, bourses et difficultés financières. Dans les deux premiers, 100 correspond au niveau de septembre 2020 ; 120 signifie une hausse de 20 %.

![Esquisses des trois graphiques : prix, bourses et difficultés financières.](https://github.com/user-attachments/assets/f74974a8-10fe-4755-a727-8444e53f22dd)

Nous utiliserons **HTML, CSS, JavaScript et D3.js** pour créer les graphiques interactifs. Les données seront stockées en CSV et le site hébergé sur **GitHub Pages**. L’utilisateur pourra choisir une période, une catégorie de dépenses ou un échelon de bourse. Les valeurs, définitions et sources seront accessibles au clavier et à la souris. Nous vérifierons les calculs et testerons les trois tâches avant la soutenance.

### Références

[1] INSEE : [prix par catégorie](https://bdm.insee.fr/series/011814667+011815633+011816722/csv?lang=fr), [évolution générale des prix](https://bdm.insee.fr/series/011814630/csv?lang=fr), [simulateur](https://www.insee.fr/fr/statistiques/2418131?tab=1).

[2] Bourses : [2020-2024](https://www.budget.gouv.fr/documentation/file-download/27632#page=125), [2025](https://www.legifrance.gouv.fr/jorf/article_jo/JORFARTI000051491043), [2026](https://www.etudiant.gouv.fr/fr/bourse-sur-criteres-sociaux-quels-montants-2986).

[3] OVE : [comparaisons entre enquêtes](https://ove.etudiant.gouv.fr/wp-content/uploads/2024/09/OVE-INFOS-48-La-crise-dans-le-retroviseur.pdf), [Repères 2020](https://ove.etudiant.gouv.fr/wp-content/uploads/2021/01/Brochure_Reperes_2020-janvier-2022.pdf), [Repères 2023](https://ove.etudiant.gouv.fr/wp-content/uploads/2024/03/OVE-BROCHURE-REPERES-CDV2023-1-1.pdf).

[4] [FAGE : Coût de la rentrée 2026](https://fage.org/dossier-de-presse/cout-de-la-rentree-2026-le-constat-est-sans-appel/).