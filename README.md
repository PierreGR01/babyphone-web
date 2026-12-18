# BabyPhone Web

Interphone bébé à sens unique entre deux téléphones, dans le navigateur.
Un téléphone sert de **micro** (posé dans la chambre), l'autre sert d'**enceinte**
(côté parent). Aucun son n'est envoyé dans l'autre sens.

👉 **Ouvrir l'app : https://pierregr01.github.io/babyphone-web/**

Techniquement : une simple page web statique (HTML/CSS/JS), aucun serveur à
coder. La connexion audio passe en direct entre les deux téléphones via
**WebRTC**, la mise en relation ("qui appelle qui") passe par le service
public gratuit [PeerJS Cloud](https://peerjs.com/) (pas d'audio ne transite
par ce service, uniquement les infos de connexion).

## Utilisation

1. Ouvrez la page sur les deux téléphones (voir déploiement ci-dessous).
2. Sur le téléphone dans la chambre : choisissez **🎙️ Chambre du bébé**,
   autorisez le micro. Un code d'appairage à 12 caractères et un QR code
   s'affichent.
3. Sur le téléphone du parent : scannez le QR code avec l'appareil photo (il
   ouvre directement la bonne page, code pré-rempli), ou choisissez
   **🔊 Côté parent** et saisissez le code.
4. Le son se met à circuler automatiquement dès la connexion établie.

## Sécurité de l'appairage

Le code d'appairage est tiré au hasard à chaque ouverture de l'écran
« Chambre du bébé » (générateur cryptographique du navigateur). Ses 6 premiers
caractères désignent la « salle » sur PeerJS Cloud ; les 6 suivants sont un
secret qui n'est jamais transmis. Le micro n'envoie le son — et son état —
qu'à un parent qui prouve connaître ce secret en signant un défi aléatoire
(HMAC-SHA256). Trouver ou deviner l'identifiant de la salle ne suffit donc
pas pour écouter. Dans le QR code, le code est placé dans le fragment du lien
(`#code=…`), que le navigateur n'envoie à aucun serveur.

Conséquence pratique : ne partagez ni le code ni une photo du QR code, et
fermez l'écran « Chambre du bébé » quand la surveillance est terminée.

## Côté parent : bruit et vérification du système

- **Bruit détecté** : tout l'écran s'illumine en orange (intensité selon le
  volume), le libellé passe en « 🔊 Bruit dans la chambre » et le téléphone
  vibre (Android). L'heure du dernier bruit et un graphique des 5 dernières
  minutes restent affichés. Le curseur **Sensibilité** règle le seuil
  (trait blanc sur la jauge, pointillés sur le graphique).
- **Santé en continu** (pastilles) : 🎙️ micro de la chambre actif, 📶 audio
  bien reçu, 🔊 son audible ici, 🔋 batterie du téléphone de la chambre
  (Android). En cas de problème (micro coupé par l'OS, son qui n'arrive plus,
  silence numérique total, batterie < 10 %, liaison perdue) : cadre rouge
  clignotant, message, vibration et bip, rappelés chaque minute.
- **🧪 Tester discrètement** : la chambre injecte un bip directement dans le
  flux envoyé — **rien n'est joué dans la chambre** — et le parent vérifie
  qu'il le reçoit. Le parent entend le bip, ce qui valide aussi son volume.
  Le résultat (horodaté) indique le délai et le bruit ambiant capté par le
  micro.

Les deux écrans empêchent la mise en veille de l'écran (Wake Lock) tant que
la session est active.

## Déploiement (obligatoire : HTTPS)

Les navigateurs mobiles n'autorisent l'accès au micro (`getUserMedia`) que
sur une page servie en **HTTPS** (ou `localhost`). Le plus simple :

### Option rapide — Netlify Drop (aucun compte requis)

1. Allez sur https://app.netlify.com/drop
2. Glissez-déposez ce dossier (`index.html`, `style.css`, `app.js`)
3. Récupérez l'URL HTTPS générée, ouvrez-la sur les deux téléphones

### Option GitHub Pages

```bash
git init
git add index.html style.css app.js README.md
git commit -m "BabyPhone web app"
gh repo create babyphone-web --public --source=. --push
```

Puis activez GitHub Pages sur la branche `main` dans les paramètres du dépôt.

### Test local sur le même Wi-Fi (sans déployer)

Un certificat auto-signé suffit pour tester sur le réseau local (les deux
téléphones devront accepter l'avertissement "connexion non sécurisée") :

```bash
npx local-web-server --https --http2.cert cert.pem --http2.key key.pem
```

ou avec [mkcert](https://github.com/FiloSottile/mkcert) pour un certificat
de confiance locale, puis n'importe quel serveur statique (`npx serve -S`).

## Dépannage

- **"Connexion…" reste bloqué côté parent, sans message d'erreur** : les deux
  téléphones sont probablement sur des réseaux différents (un en 4G, l'autre
  en Wi-Fi) et l'échange direct WebRTC échoue faute de serveur TURN adapté.
  L'app inclut un TURN public gratuit de secours, mais pour un usage fiable
  au quotidien il vaut mieux mettre les deux téléphones sur le même Wi-Fi ou
  déployer son propre TURN.
- **Le micro échoue avec "Permission dismissed" / "bloqué par le téléphone"** :
  aucune popup d'autorisation n'a pu s'afficher — ce n'est pas un simple refus
  dans la page, c'est bloqué au niveau du téléphone. Vérifier :
  - **Android (Chrome)** : Réglages → Applications → Chrome → Autorisations
    → Microphone → Autoriser. Puis, dans Chrome, taper l'icône 🔒/ⓘ à gauche
    de l'adresse → Autorisations du site → Microphone → Autoriser, et recharger.
  - **iPhone (Safari)** : Réglages → Safari → Microphone → régler sur
    "Demander" (pas "Refuser"). Puis sur la page, taper l'icône "aA" dans la
    barre d'adresse → Réglages du site web → Microphone → Autoriser, et
    recharger. Si l'autorisation avait déjà été refusée une fois, Safari ne
    redemande plus tant qu'elle n'est pas remise à "Demander" ici.
  - Vérifier aussi qu'aucune autre appli n'utilise déjà le micro en tâche de
    fond (coupe les appels/enregistreurs vocaux en cours).

## Serveur TURN

La connexion audio direct (STUN) échoue silencieusement dès que les deux
téléphones ne peuvent pas se joindre en pair-à-pair (réseaux différents,
NAT restrictif, isolation Wi-Fi). L'app récupère donc des identifiants TURN
dynamiquement via un compte gratuit [Metered.ca](https://www.metered.ca/)
(20 Go/mois, voir `TURN_CREDENTIALS_URL` dans `app.js`), avec repli sur STUN
seul si le service est indisponible. La clé API qui apparaît dans le code
source est normale pour ce type de service côté client : elle n'autorise
que l'usage du quota TURN, pas d'accès au compte.

Si le quota gratuit est dépassé un mois, le TURN cesse de fonctionner et
seules les connexions sur un même réseau sans isolation continueront de
marcher — surveiller l'usage sur le tableau de bord Metered.ca.

## Limites connues
- **Arrière-plan** : si le navigateur passe en arrière-plan ou l'écran se
  verrouille malgré le Wake Lock (selon l'OS), la capture micro ou la
  lecture audio peuvent être interrompues. Gardez l'onglet au premier plan.
- **iOS Safari** : peut couper l'audio si l'appli passe en arrière-plan ;
  Android est plus permissif.
- Le service de mise en relation (PeerJS Cloud) est un tiers public et
  partagé. Pour un usage entièrement privé/auto-hébergé, on peut remplacer
  `new Peer(...)` par une connexion à un
  [PeerServer](https://github.com/peers/peerjs-server) auto-hébergé.
