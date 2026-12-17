# La culture

Là, on parle sérieusement. Une plante bien soignée, c’est de l’argent qui pousse. Une plante négligée, c’est une plante fanée, et un gamin qui pleure dans son conteneur.

## Les gestes de base

Approche-toi du pot, **à pied**.

| Touche             | Ce que ça fait                                                                                                                                                  |
| ------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **E**              | Lance l’action affichée sur la fiche du pot. Sur un pot vide, plante la graine standard (avec un tirage de mutation).                                           |
| **H**              | Ouvre le menu du pot. **← / →** pour choisir, **E** pour valider, **H** pour fermer. Sur un pot vide : **Graines et matériel** pour choisir une graine précise. |
| **G**              | Installe une LED, ou recharge sa batterie.                                                                                                                      |
| **X**              | Reprend un pot vide et retire son équipement.                                                                                                                   |
| **Retour arrière** | Interrompt le geste en cours. S’éloigner l’annule aussi.                                                                                                        |

Ton objet n’est débité qu’**à la fin du geste**, si le serveur confirme que l’action est encore valable.

## Le cycle de pousse

En version de base, un cycle dure **six minutes**. Il y a **six stades**, qui changent toutes les **72 secondes**. Les durées peuvent varier selon la variété.

* **La lampe** apporte un bonus de qualité selon son temps d’activité. Une charge dure **quatre minutes**.
* **Les retards** font baisser la note de qualité.
* **Note de 85 ou plus** : tu gagnes **une unité** en plus à la récolte.
* **Récolte** : **25 XP** à chaque fois. Tous les **100 XP**, ta qualité de départ et ta chance de mutation gagnent **un point**, jusqu’à **sept points**.

### Le flétrissement

Une plante se fane si elle reste **deux minutes sans eau**, ou si tu dépasses la **fenêtre de récolte de trois minutes**. La première échéance qui tombe gagne. Le cycle continue **même quand tu es déconnecté**. Un pot fané se nettoie avec **E**.

## L’eau

* **Les pots intégrés** (ceux de tes conteneurs) affichent **Auto ∞**. À **30 % d’humidité**, la pompe se déclenche toute seule, sans réserve ni recharge.
* **Les pots libres** demandent du travail. Tu remplis, tu arroses à la main quand l’humidité descend à **55 % ou moins**, et il y a un mini-jeu (voir [l’atelier](04-latelier.md)). Ces pots te restent **personnels**.

## Les variétés

| Variété            | Style           | Prix de base par sachet |
| ------------------ | --------------- | ----------------------- |
| **Silky Mint**     | menthe          | 90                      |
| **Velours Violet** | velvet          | 135                     |
| **Aurore Boréale** | à graine dédiée | 115                     |

Le prix final dépend de la qualité, du marché et de ta réputation : je t’explique tout dans [vendre aux passants](../le-business/06-vendre-aux-passants.md).

* Le **Velours Violet** apparaît par **mutation** à maturité, avec **12 %** de chances au départ, et rapporte **une unité en plus**.
* L’**Aurore Boréale** se plante avec sa propre graine, choisie par **H → Graines et matériel**.
* Un lot garde **son nom, son style et sa note** jusqu’au conditionnement.

## Le matériel

| Équipement                  | Ce qu’il fait                                                                                                                                        |
| --------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Tente**                   | **+3** en qualité. Prévois **1,65 m** entre les centres des pots, de la place devant les portes et **1,60 m** de hauteur libre.                      |
| **Réservoir** (pots libres) | Livré vide, en mode automatique. Tu peux y mettre **jusqu’à trois charges d’eau**. Chaque charge arrose à **30 % d’humidité** pendant la croissance. |
| **Tempo**                   | Réduit de **20 %** la durée de croissance restante.                                                                                                  |
| **Azur**                    | Multiplie par **1,5** l’autonomie en eau.                                                                                                            |
| **Prisme**                  | Ajoute **10 points** de qualité, plafonné à 100.                                                                                                     |

{% hint style="info" %}
**Un seul fertilisant par cycle**, appliqué **avant 30 % de progression** affichée. Réfléchis avant de gaspiller le meilleur.
{% endhint %}

### La tente, les petits secrets

* Ferme-la avec **H**, rouvre-la avec **E**. Fermée, elle bloque les manipulations mais **le réservoir continue de fonctionner**.
* Les charges restantes **persistent après la récolte**.
* Si tu es absent, le serveur **rattrape les arrosages manqués**, dans la limite de ce que contient ton réservoir. Une charge ajoutée **trop tard** ne couvre pas ce qui s’est passé avant.
* Pour récupérer ton pot : **vide-le**, ouvre la tente, puis démonte le réservoir et la tente avec **H**. L’eau qui reste est **perdue**.

## Les limites

Par licence : **cinq pots** et **quatre postes** libres, avec **150 emplacements** cumulés au total.

{% hint style="warning" %}
Tes lampes ne tiennent pas toutes seules. **Surveille leur charge**, ou tu perdras du bonus de qualité sans t’en rendre compte.
{% endhint %}

Suite : [l’atelier](04-latelier.md).
