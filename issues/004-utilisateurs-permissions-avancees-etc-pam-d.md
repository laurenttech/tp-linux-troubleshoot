---
id: "ISSUE-004"
title: "Utilisateurs, Permissions avancees Utilisateurs, Permissions avancees Titre court et precis /etc/pam.d/ de l'incident ou du sous-probleme /etc/pam.d/"
module: "M04-users-pam"
type: "security-pam"
severity: "high"
status: "open"
assignee: "laurent LARKAN (@laurenttech)"
---

# ISSUE-004 — Utilisateurs, Permissions avancees Titre court et precis /etc/pam.d/

## 1. Problemes constates & Symptomes (Observation / Instrumentation)

> Regle d'or : ne jamais deviner, toujours mesurer. Collez les messages d'erreur exacts et les sorties brutes des premieres commandes de diagnostic (`systemctl status`, `journalctl`, `ps`, `ls -la`, `ss`, etc.).

- **Contexte** : (A completer)
- **Symptome observe** : (A completer)
ls -l /opt/tp-linux/6f52a3/m04/ 	resultat shred_drop prossède des permissions trop ouverte (777)
ls -l /opt/tp-linux/6f52a3/m04/bin/ /opt/tp-linux/6f52a3/m04/secrets/   

laurent@virtual-machine-e3644128 /e/pam.d> sudo cat tp-gate-6f52a3
resultat présence de auth requisite pam_deny.so
```bash
# Commande(s) d'observation et sortie brute
```

## 2. Hypotheses & Journal d'investigation (Impasses incluses !)

> Listez chronologiquement chaque hypothese testee (`H1`, `H2`, ...), y compris les commandes qui ont echoue ou mene a une fausse piste. Expliquez pourquoi chaque piste a ete ecartee ou retenue.



### H1 — (Intitule de la premiere hypothese)
le passage en 3770, les utilisateurs ne sont pas dans le groupe propriétaire n'ont plus accés au dossier
- **Commande(s) testee(s)** :

```bash
# Commande(s) executee(s), y compris erreurs ou impasses
```

- **Resultat & Conclusion** : (Ecartee / Confirmee — pourquoi ?)

### H2 — (Intitule de la deuxieme hypothese)
dans le fichier tp-gate-6f52a3 j'ai retirer la ligne auth requisite pam_deny.so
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
sudo chmod 0750 /opt/tp-linux/6f52a3/m04/bin/helper_tool 
sudo chmod 3770 /opt/tp-linux/6f52a3/m04/shared_drop

fichier modifié : /etc/pam.d/tp-gate-6f52a3
ligne supprimée : auth requisite pam_deny.so
ligne conservée : auth sufficient pam_unix.so
common-auth n'a pas été modifié
commande utilisé : sudo nano tp-gate-6f52a3

sudo chmod 0640 /opt/tp-linux/6f52a3/m04/secrets/vault.key

```bash
# Commandes / extraits de configuration appliques
```

- **Justification technique** : (A completer)

## 5. Verification & Tests de non-recurrence

> Prouvez par des commandes concretes que le probleme est resolu et survit a un rechargement ou redemarrage.
ls -l /opt/tp-linux/6f52a3/m04/bin/ /opt/tp-linux/6f52a3/m04/bin/helper_tool
resultat -rwxr-x---, soit 0750
ls -ld /opt/tp-linux/6f52a3/m04/shared_drop/
resultat : drwxrws--T, permission 3770
ls -l /opt/tp-linux/6f52a3/m04/secrets/vault.key
resultat : permissions 0640, conforme a l'objectif.
sudo cat tp-gate-6f52a3		resultat : la regle bloquante a disparu, common-auth n'a pas été modifié.



```bash
# Commandes de verification post-resolution et sorties
```

## 6. Divulgation IA & References (Pandoc)

### Usage de l'IA sur ce ticket

> Indiquez soit `Aucun LLM utilise sur ce ticket`, soit le modele utilise, le blocage exact soumis, les pistes proposees (meme erronees) et comment vous les avez validees sur votre VM.

- **Modele utilise** : (Aucun LLM utilise sur ce ticket / Nom du modele)
- **Blocage soumis** : (A completer si applicable)
- **Pistes proposees & validation sur VM** : (A completer si applicable)

### References bibliographiques (`references.bib`)

> Citez toute documentation utilisee avec la syntaxe Pandoc `[@cle_citation]` et declarez chaque cle dans `references.bib` a la racine du depot.

- Exemple : Documentation consulte pour la gestion des services [@man_systemd_service].
