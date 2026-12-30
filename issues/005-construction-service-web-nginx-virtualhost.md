---
id: "ISSUE-005"
title: "Construction : Service Web Nginx Construction : Service Web Nginx Titre court et precis VirtualHost de l'incident ou du sous-probleme VirtualHost"
module: "M05-web-nginx"
type: "build-deployment"
severity: "high"
status: "open"
assignee: "laurent LARKAN (@laurenttech)"
---

# ISSUE-005 — Construction : Service Web Nginx Titre court et precis VirtualHost

## 1. Problemes constates & Symptomes (Observation / Instrumentation)

> Regle d'or : ne jamais deviner, toujours mesurer. Collez les messages d'erreur exacts et les sorties brutes des premieres commandes de diagnostic (`systemctl status`, `journalctl`, `ps`, `ls -la`, `ss`, etc.).

- **Contexte** : (A completer)
- **Symptome observe** : (A completer)
commande utilisé : systemctl status nginx 	résultat : Unit nginx.service could not be found.
commande effectué : dpkg -l nginx               résultat : dpkg-query: aucun paquet ne correspond à nginx
commande utilisé : ls -la /var/www/		resultat : le tp-6f52a3 semble avoir des permissions trop ouvertes 777
commande utilisé : ls -la /var/www/tp-6f52a3/   Résultat : tp-6f52a3 : 777 et index.html : 666
commande : ls -l /etc/nginx/sites-enabled/	resultat : seul le lien default est présent.
commande : ls -l /etc/nginx/sites-available/	resultat : -rw-r--r-- 1 root root 2412 nov.  30  2023 default
```bash
# Commande(s) d'observation et sortie brute
```

## 2. Hypotheses & Journal d'investigation (Impasses incluses !)

> Listez chronologiquement chaque hypothese testee (`H1`, `H2`, ...), y compris les commandes qui ont echoue ou mene a une fausse piste. Expliquez pourquoi chaque piste a ete ecartee ou retenue.

### H1 — (Intitule de la premiere hypothese)

- **Commande(s) testee(s)** :

```bash
# Commande(s) executee(s), y compris erreurs ou impasses
```

- **Resultat & Conclusion** : (Ecartee / Confirmee — pourquoi ?)

### H2 — (Intitule de la deuxieme hypothese)

- **Commande(s) testee(s)** :

```bash
# Commande(s) executee(s)
```

- **Resultat & Conclusion** : (Ecartee / Confirmee — pourquoi ?)

## 3. Cause racine identifiee (Root Cause Analysis)

> Expliquez techniquement et precisement pourquoi la panne se produisait (ou les contraintes architecturales pour un module de construction).

(A completer)

## 4. Solution appliquee & Justification

> Indiquez les commandes exactes, extraits de configuration ou diffs appliques, et justifiez la proprete et la perennite du choix (respect des bonnes pratiques Linux, pas de `chmod 777`).

```bash
# Commandes / extraits de configuration appliques
```
sudo apt install nginx       résultat : installation ok

sudo chmod 0644 /var/www/tp-6f52a3/index.html 
sudo ln -s /etc/nginx/sites-available//tp-6f52a3.conf  /etc/nginx/sites-enabled/
- **Justification technique** : (A completer)

## 5. Verification & Tests de non-recurrence

> Prouvez par des commandes concretes que le probleme est resolu et survit a un rechargement ou redemarrage.
laurent@virtual-machine-e3644128 ~/tp-linux-troubleshoot (main)> sudo nginx -t
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
curl -I http://localhost:8598/		resultat : HTTP/1.1 200 OK	serveur : nginx/1.24.0 (ubuntu)
```bash
# Commandes de verification post-resolution et sorties
```
commande : systemctl status nginx	resultat : active (running) et enable
commande : ls -ld /var/www/tp-6f52a3/   resultat : drwxr-xr-x 2 root root 4096 déc.  30 07:15 /var/www/tp-6f52a3//
commande : ls -l /var/www/tp-6f52a3/index.html 		resultat : -rw-r--r-- 1 root root 201 déc.  30 07:15 /var/www/tp-6f52a3/index.html



## 6. Divulgation IA & References (Pandoc)

### Usage de l'IA sur ce ticket

> Indiquez soit `Aucun LLM utilise sur ce ticket`, soit le modele utilise, le blocage exact soumis, les pistes proposees (meme erronees) et comment vous les avez validees sur votre VM.

- **Modele utilise** : (Aucun LLM utilise sur ce ticket / Nom du modele)
- **Blocage soumis** : (A completer si applicable)
- **Pistes proposees & validation sur VM** : (A completer si applicable)

### References bibliographiques (`references.bib`)

> Citez toute documentation utilisee avec la syntaxe Pandoc `[@cle_citation]` et declarez chaque cle dans `references.bib` a la racine du depot.

- Exemple : Documentation consulte pour la gestion des services [@man_systemd_service].
