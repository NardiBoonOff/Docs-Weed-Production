# Les tournées

Vendre au coin de la rue, c’est pour les débutants. Les vrais travaillent sur **rendez-vous**. Un client, un lieu, une heure, un prix convenu d’avance. Et **toi, à l’heure**. Un retard, ça se paie, et ça se paie cher.

## Prendre des commandes

Ouvre **`/nvente`** ou **`/ntab` → Marché** et accepte une offre. Tes commandes confirmées apparaissent dans **Ma tournée**.

Chaque ligne te donne :

* le **client** et le **lieu** ;
* la **fenêtre horaire** (un créneau dure environ **12 minutes**) ;
* le **lot** et le **prix convenu**.

Le chrono passe du **temps avant l’ouverture** au **temps restant pour livrer**. Il se base sur l’horloge du serveur et **continue même hors ligne**, y compris à minuit.

{% hint style="warning" %}
**Garde tes sachets dans l’inventaire jusqu’à la remise.** Les unités promises sont décomptées des offres disponibles. Un transfert vers autre chose peut empêcher la livraison.
{% endhint %}

## Livrer

1. Les **numéros sur la carte** montrent l’ordre des arrêts.
2. Le **GPS** trace **une étape à la fois** et la garde jusqu’à ce que la remise soit validée.
3. Rendez-vous ouverts d’abord, puis les futurs. Si aucun n’est ouvert, le prochain à ouvrir passe en premier.
4. Une fois sur place, **à pied**, face au client, appuie sur **E** pendant son créneau.

Le client peut **bouger** : il marche autour du point, fait une **pause** quand tu es à environ 2 m. Suis le **repère mobile** au-dessus de lui sur la carte. L’itinéraire reste une recommandation : tu peux livrer un autre client disponible si ça t’arrange.

* **Suspendre le GPS** masque le guidage jusqu’à reprise.
* **Annuler** retire uniquement la ligne choisie.
* Si un client est annulé ou expire alors que d’autres t’attendent, le GPS s’arrête : **Marché → Reprendre le GPS** pour relancer.

### Les limites

* Maximum **5 commandes** actives à la fois.
* **Une seule commande active par adresse**.
* Un **délai** s’applique après une remise ou une annulation avant d’accepter de nouvelles commandes. Tes autres commandes restent livrables pendant ce délai.

## Les rappels

Tu reçois des notifications avant l’ouverture et avant la fin du créneau (par défaut à **120 s** puis **30 s**), à l’ouverture et à l’expiration. Un petit **chrono à l’écran** te montre ton prochain client, avec les dernières secondes en couleur (à partir de **90 s**).

## La ponctualité, c’est le nerf

| Situation                                         | Ce qui se passe                                                                                          |
| ------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| **À l’heure**                                     | Prix convenu **+ pourboire** (entre **5 et 12 %** du total, **+4 points** pour un fidèle) et réputation. |
| **En retard** (dès l’heure limite, pendant 120 s) | **Pas de pourboire**, prix **réduit de 15 %**, et **−4 points** de réputation.                           |
| **Expiré ou annulé pendant le retard**            | **−8 points** de réputation, une seule fois. Ton stock est conservé.                                     |
| **Annulé avant l’échéance**                       | Aucune pénalité.                                                                                         |

**Exemple.** Créneau de 18 h 30 à 18 h 42, commande de **400 €** avec **40 €** de pourboire. À **18 h 41**, tu touches **440 €**. À **18 h 42**, c’est **340 €**. À **18 h 44**, la commande est expirée.

{% hint style="info" %}
Le serveur compte l’heure **à la réception de ton action**, pas quand tu as commencé à marcher. Pars tôt.
{% endhint %}

Seules les **livraisons ponctuelles** rapportent de la réputation. Les **alertes police** restent possibles pour une remise réussie, même tardive.

## Les commandes spéciales

* **Express** : commandes de **cinq minutes** avec **20 % de prime**.
* **Événements** : la **Nuit Silky** (vendredi et samedi de 20 h à 2 h) et le **brunch du dimanche** (de 10 h à 14 h) ont leurs primes. Elles se cumulent avec les pourboires à l’heure.
* **Attention** : un retard, ou une **renégociation du créneau**, fait perdre la prime spéciale.

Suite : [clients fidèles et VIP](08-clients-fideles-et-vip.md).
