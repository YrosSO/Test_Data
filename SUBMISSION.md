# Soumission / Submission

**Candidat / Candidate** : Ben

---

## E2 - En 2 phrases, qu'est-ce que `formatPriceMZN` doit produire ?

*(Lis le code source et les tests pour repondre - ne cherche pas sur internet.)*
*(Read the source code and tests to answer - don't search online.)*

`formatPriceMZN` doit transformer un nombre en montant entier en meticais mozambicains, avec un arrondi a l'entier le plus proche symetrique pour les valeurs negatives. Le resultat doit utiliser des espaces insecables comme separateurs de milliers, finir par ` MZN`, et refuser les valeurs non finies comme `NaN` ou `Infinity`.

---

## E4 - Stretch goal

- [ ] J'ai ecrit `ANALYSIS.md` / I wrote `ANALYSIS.md`
- [ ] J'ai fait un patch <= 30 lignes sur `search.ts` / I made a patch <= 30 lines on `search.ts`
- [ ] Sinon, voici ce que j'aurais fait / Otherwise, here's what I would have done:

Je regarderais d'abord les logs `DEBUG` persistants dans `search.ts`, puis les points de complexite du filtrage et du tri. Je ferais un patch minimal, probablement supprimer le bruit de logs ou clarifier une seule etape de filtrage, en gardant le diff sous 30 lignes.
