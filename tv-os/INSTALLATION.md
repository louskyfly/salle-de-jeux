# Vista — installation native sur la Samsung chez ta mère

Objectif : allumer la télé, Vista s'ouvre tout seul, sans pub.
Une étape à la fois. Ne mets aucun mot de passe dans le chat : les mots de
passe se tapent uniquement sur la télé ou sur ton PC, dans les fenêtres
Samsung officielles.

Version préparée : Vista v12, grande heure, dock icônes officielles, centre de contrôle iPad.

Test immédiat, sans rien installer : ouvre le navigateur de la télé et va sur
https://louskyfly.github.io/salle-de-jeux/tv-os/
Navigation aux flèches de la télécommande, OK pour ouvrir, Retour pour revenir.

## Étape 1 — Trouver le modèle exact

Sur la télé : Réglages → Assistance → À propos de ce téléviseur
(selon l'année : Réglages → Tous les réglages → Assistance → À propos).
Note le modèle exact, par exemple QE55… ou UE50…, et l'année si elle est
affichée. Envoie-moi juste le modèle, rien d'autre.

## Étape 2 — Préparer le PC

Le PC et la télé doivent être sur le même wifi, chez ta mère.
Sur le PC Windows : Réglages → Réseau et Internet → Wi-Fi → Propriétés,
note l'adresse IPv4, par exemple 192.168.1.42. C'est l'adresse du PC,
pas celle de la télé.

## Étape 3 — Activer le mode développeur sur la télé

1. Sur la télé, ouvre **Apps** (Smart Hub → Apps).
2. Tape **1 2 3 4 5** avec les chiffres de la télécommande.
   Pas de chiffres ? Utilise la télécommande de l'app SmartThings sur ton
   téléphone.
3. Dans la fenêtre Developer Mode : mets **Developer mode** sur **On**.
4. Dans **Host PC IP**, tape l'adresse IPv4 du PC notée à l'étape 2.
5. OK, puis redémarre la télé en maintenant le bouton Power de la
   télécommande jusqu'à ce qu'elle s'éteigne et se rallume.
   Un appui court la met juste en veille, ça ne suffit pas.
6. Rouvre Apps : « Develop Mode » doit être affiché en haut.

## Étape 4 — Installer Tizen Studio sur le PC

1. Télécharge Tizen Studio, gratuit, sur le site officiel Samsung Developers.
2. Installe-le, puis dans le Package Manager installe :
   **TV Extensions** et **Samsung Certificate Extension**.
3. C'est long, laisse tourner. Rien à payer, aucune carte bancaire.

## Étape 5 — Créer le certificat Samsung

La télé n'accepte que les apps signées avec un certificat Samsung qui
contient l'identifiant de ta télé.

1. Dans Tizen Studio, ouvre **Certificate Manager**.
2. Crée un profil **Samsung** (pas Tizen générique).
3. Connecte-toi avec un compte Samsung dans la fenêtre officielle.
   Mot de passe tapé là-bas uniquement, jamais dans le chat.
4. Ajoute l'identifiant de la télé (DUID) quand il est demandé.
   Pour le trouver : télé allumée, même wifi, dans Tizen Studio connecte
   l'appareil, ou demande-moi et je te guide écran par écran.

## Étape 6 — Fabriquer et installer l'app

Le paquet est prêt dans le dossier `tizen/` : `config.xml`, `index.html`,
`icon.png`. C'est une coquille native qui charge l'interface hébergée,
donc les mises à jour arrivent sans réinstaller.

Dans un terminal du PC, dans le dossier du projet :

```
sdb connect <adresse-IP-de-la-télé>:26101
tizen package -t wgt -s <nom-de-ton-profil-certificat> -- ./tizen
tizen install-permit -s <adresse-IP-de-la-télé>:26101
tizen install -n Vista.wgt -s <adresse-IP-de-la-télé>:26101
```

Si le fichier .wgt généré a un autre nom, renomme-le sans espaces avant
d'installer. L'app **Vista** apparaît ensuite dans Apps sur la télé.

## Étape 7 — Démarrage automatique à l'allumage

1. Ouvre Vista une fois depuis Apps, laisse l'accueil s'afficher.
2. Réglages de la télé, selon l'année :
   - récentes : Tous les réglages → Général et confidentialité →
     Options de l'écran de démarrage ;
   - 2025 : Fonctions avancées → Options de l'écran de démarrage ;
   - 2019-2021 : Général → Fonctions Smart.
3. Active **Autorun Last App** (lancer automatiquement la dernière app).
4. Désactive **Start with Smart Hub Home** et **Autorun Samsung TV Plus**
   si ces options existent, sinon Samsung repasse devant.
5. Éteins et rallume la télé : Vista doit s'ouvrir tout seul.

Limite honnête : selon le modèle, Samsung peut ne pas relancer toutes les
apps automatiquement. Si ça ne tient pas, plan B : Vista en premier dans
la barre d'apps, un seul appui sur OK après l'allumage.

## Étape 8 — Refermer proprement

Quand tout marche, tu peux éteindre le mode développeur :
Apps → 1 2 3 4 5 → Developer mode Off → redémarrage.
L'app installée reste. Pour une mise à jour de l'interface, rien à faire :
elle se charge depuis le web à chaque ouverture.

## En cas de blocage

Dis-moi exactement l'écran affiché et le message d'erreur, sans mot de
passe. On avance un écran à la fois.
