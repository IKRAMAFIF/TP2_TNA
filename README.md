# TP2_TNA

**1️⃣ « Quel est l’objectif de cette partie du TP ? »**


L’objectif est de valider le principe de la conversion de fréquence d’échantillonnage de 44.1 kHz vers 48 kHz en appliquant directement le schéma théorique du cours, sans optimisation, afin d’identifier les limites de cette approche.

**2️⃣ « Pourquoi ne peut-on pas passer directement de 44.1 kHz à 48 kHz ? »**


Parce que le rapport 48/44.1 n’est pas un entier. Il faut donc utiliser une conversion rationnelle basée sur une interpolation suivie d’une décimation.

**3️⃣ Le choix des facteurs L et M **

En écrivant le rapport Fs_out / Fs_in sous forme de fraction rationnelle. On obtient 48000 / 44100 = 160 / 147, donc L = 160 et M = 147.

**4️⃣ le principe du SRC implémenté**

Le signal est d’abord interpolé par un facteur L, ce qui augmente la fréquence d’échantillonnage. Un filtre passe-bas FIR est ensuite appliqué pour supprimer les images spectrales créées par l’interpolation. Enfin, le signal est décimé par un facteur M afin d’obtenir la fréquence cible de 48 kHz.

5️⃣ **la première figure**

Elle montre la comparaison entre le signal d’entrée et le signal interpolé. Dans le domaine temporel, on observe une augmentation de la densité d’échantillons. Dans le domaine fréquentiel, on met en évidence la présence d’images spectrales, ce qui justifie l’utilisation d’un filtre passe-bas.

**6️⃣ « Que montre la seconde figure**

Elle compare le signal d’entrée à 44.1 kHz avec le signal final à 48 kHz. Elle permet de vérifier que la forme temporelle et le contenu fréquentiel du signal sont conservés après la conversion complète.

**7️⃣ L'utilisation des filtres FIR**

Les filtres FIR garantissent une phase linéaire, ce qui est important pour les signaux audio afin d’éviter les distorsions de phase.

**8️⃣  l’ordre du filtre est aussi élevé**

Parce que la bande de transition est très étroite due au fort suréchantillonnage. Plus la transition est étroite et plus l’atténuation demandée est élevée, plus l’ordre du filtre FIR augmente.

**9️⃣ Les limites de cette version naïve**

Le coût de calcul est très élevé, la latence est importante à cause du filtre FIR long, et cette solution n’est pas adaptée à une implémentation embarquée.

**1️⃣0️⃣ « Pourquoi cette version est-elle quand même utile**

Elle permet de valider le principe du SRC et de comprendre les contraintes pratiques, ce qui sert de base pour concevoir des versions plus efficaces.

**1️⃣1️⃣ Comment pourriez-vous améliorer cette solution**

En utilisant une structure polyphase pour effectuer le filtrage à fréquence réduite, ce qui diminue fortement la complexité de calcul.

**1️⃣2️⃣ « Pourquoi le contenu fréquentiel est-il légèrement différent en sortie**

Les différences proviennent du filtrage FIR, qui atténue légèrement certaines composantes proches de la bande de transition, ce qui est normal et contrôlé.

 **1️⃣3️⃣ « Y a-t-il du repliement spectral ? »**

Non, le filtrage anti-repliement est suffisant pour empêcher l’aliasing dans la bande audio.

**1️⃣4️⃣ « Pourquoi avez-vous choisi une bande passante à 20 kHz ?**
✅ Réponse attendue

Parce que la bande audio utile se situe en dessous de 20 kHz, ce qui permet de préserver le contenu audible tout en facilitant le filtrage.

🔹 1️⃣5️⃣ « Si vous deviez l’implémenter sur cible, que feriez-vous différemment ? »
✅ Réponse attendue

J’utiliserais une structure polyphase, je réduirais l’ordre du filtre et je limiterais les calculs à la fréquence la plus basse possible.
