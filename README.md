# Le Céleste — Palace 5 étoiles (CTF)

> Dans la nuit du 10 au 11 décembre, la parure de diamants d'un client a disparu du coffre-fort de la Suite Impériale. Aucune porte forcée, aucun coffre fracturé : juste un palace cinq étoiles bourré d'objets connectés.

CTF jouable dans le navigateur. Vous êtes auditeur, mandaté par la directrice du Céleste, un palace parisien **fictif**. Vous montez les étages un par un et trouvez **30 drapeaux** au format `CELESTE{...}`, puis vous désignez le coupable.

## Les étages

| Étage | Zone | Thèmes |
|---|---|---|
| 0 | Réception | Web : robots.txt, code source, cookies, IDOR, validation côté client |
| 1 | Salon Wi-Fi | Réseau : SSID caché, portail captif, usurpation MAC, identifiants par défaut |
| 3 | Couloirs | Cartes-clés : format binaire, somme de contrôle, journaux, JWT |
| 4 | Conciergerie | Injection de prompt, en-têtes de mail, script obfusqué, OSINT interne |
| 5 | Suite Impériale | Crypto et reverse : Vigenère, RSA, MD5, firmware |
| T | Rooftop | Stéganographie, Morse, QR code, enquête finale |

Difficultés : Facile (100 pts), Moyen (200 pts), Difficile (300 pts), Final (500 pts). Chaque défi a un indice.

## Jouer

- En ligne : activez GitHub Pages sur la branche `main` (Settings → Pages), puis ouvrez l'URL du dépôt.   https://vbenji23.github.io/palace-ctf/
- En local : ouvrez `index.html` dans un navigateur.

La progression est gardée dans le navigateur (localStorage). Le bouton « Réinitialiser » repart de zéro.

Outils utiles : un décodeur base64/hex (CyberChef), exiftool, zsteg ou Aperi'Solve, un lecteur de QR code, un peu de Python.

## Règles

- Tout se passe dans la page : aucun vrai système n'est visé, aucun serveur à attaquer.
- Les drapeaux sont vérifiés par empreinte SHA-256 : lire le code ne donne pas les réponses directement.
- Pas de write-up dans ce dépôt. Bonne enquête.

---

Projet d'entraînement en cybersécurité, réalisé par [vbenji23](https://github.com/vbenji23). Le Céleste, ses employés et ses clients sont inventés.
