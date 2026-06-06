Démarre ma journée avec une veille personnalisée.

Étapes :
1. Lis `context/CONTEXT.md` pour connaître mes projets, objectifs et centres d'intérêt actuels
2. Lis les dernières entrées de `context/HISTORY.md` pour le contexte récent

3. Effectue une recherche d'actualités en utilisant la skill `recherche-actualites` :
   - Recherche les actualités du jour liées à mes projets et objectifs
   - Filtre pour ne garder que ce qui est pertinent par rapport à mon contexte personnel
   - Ignore le bruit et les actualités génériques

4. Présente le résultat dans ce format :

---
**Bonjour Hanna ! Voici ta veille du [date du jour] :**

**Actualités pertinentes pour toi :**
- [Actualité 1 : titre + résumé en une phrase + pourquoi c'est pertinent pour moi]
- [Actualité 2 : idem]
- (maximum 5 actualités)

**Focus suggéré pour aujourd'hui :**
Sur la base de tes objectifs actuels et des actualités du jour, je te suggère de te concentrer sur : [suggestion argumentée]

**Rappel :** [Si pertinent, rappeler un objectif ou une échéance proche depuis CONTEXT.md]
---

Si CONTEXT.md n'est pas encore rempli, signale-le : "Je ne connais pas encore tes centres d'intérêt. Lance /update pour configurer ton profil, et je pourrai te faire une veille personnalisée demain."
