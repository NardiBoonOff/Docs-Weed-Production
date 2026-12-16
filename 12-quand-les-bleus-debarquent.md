# Quand les bleus débarquent

Un jour ou l’autre, ça arrive. La sirène, les gyrophares, la porte qu’on tape. **Les perquisitions**. Moi, j’ai connu des chefs qui dormaient sur leur marchandise. Ils dorment plus. Alors voilà comment ça se passe, **pour eux** et **pour toi**.

![Le statut de perquisition sur la tablette](.gitbook/assets/acces05.png)

## Si tu es de l’autre côté (agent autorisé)

1. Tape **`/nraid`** près de la porte, **à pied**. Par défaut, il faut être **police** ou **sheriff** (dès le grade 0) et **en service** quand le serveur gère cette information.
2. Pendant **10 secondes de préparation**, le serveur vérifie ta présence et l’**effectif minimum** devant l’entrée, dans la même instance. Si la condition échoue, l’intervention est **annulée**.
3. Les **portes s’ouvrent pour 180 secondes**.
4. À l’intérieur, près d’un plant, tape **`/nsaisie`**. Le jeu affiche l’identifiant du pot. Confirme avec **`/nsaisie confirmer`** suivi de cet identifiant (par exemple `c1_1`).
5. La confirmation **vide ce seul pot**, sans donner de produit. L’**équipement est conservé**.
6. À la fin, les portes **reviennent à leur état d’avant** et un **délai de 900 secondes** commence avant la prochaine perquisition.

{% hint style="info" %}
La permission **`nardib.weed.raid`** permet aussi de lancer une perquisition sans métier ni service. C’est une affaire de direction : si tu en as besoin, demande à l’équipe du serveur.
{% endhint %}

## Si c’est ton conteneur qui est visé

Voilà ce que tu dois savoir :

- Dès la **préparation**, **tout est suspendu** : actions sur tes postes, **repli**, **partages**. Tu ne peux plus bouger ta marchandise.
- Les portes s’ouvrent **toutes seules** pendant la perquisition.
- La **sortie de secours** reste disponible. Utilise-la.
- Si tu es **connecté**, tu reçois une **alerte**, quand le serveur l’a activée.
- Les **100 derniers événements** sont enregistrés avec la date, la licence, le conteneur et, le cas échéant, le pot saisi.
- La saisie ne vide **qu’un pot à la fois** et **conserve ton équipement**.

{% hint style="warning" %}
**Mon conseil de patron.** Ne garde jamais plus que nécessaire dans tes pots. Ne reste pas planté dans ton conteneur quand tu entends la sirène.
{% endhint %}

Dernière étape : [l’aide-mémoire](13-laide-memoire.md).
