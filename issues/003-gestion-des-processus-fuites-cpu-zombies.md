---
id: "ISSUE-003"
title: "Gestion des Processus (fuites, CPU, zombies)"
module: "M03-processes"
type: "performance"
severity: "high"
status: "open"
assignee: "laurent LARKAN (@laurenttech)"
---

# ISSUE-003 — Gestion des Processus (fuites, CPU, zombies)

## 1. Problemes constates & Symptomes (Observation / Instrumentation)

> Regle d'or : ne jamais deviner, toujours mesurer. Collez les messages d'erreur exacts et les sorties brutes des premieres commandes de diagnostic (`systemctl status`, `journalctl`, `ps`, `ls -la`, `ss`, etc.).

- **Contexte** : (A completer)
- **Symptome observe** : (A completer)
ps aux : inventaire des processus
ps -fp 80865,80873 : identification des deux processus
ps -o pid,stat,%cpu,%mem,etime,cmd -p 80865,80873 : controle des ressources
ps --ppid 80865 -o pid,stat,%cpu,cmd : identification du processus enfant.
cat /opt/tp-linux/6f52a3/m03/runaway_6f52a3.sh : examen du script.
tail /opt/tp-linux/6f52a3/m03/runaway.log   ->   répétition des msg [runaway] busy tick a intervalles de 2 secondes.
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
Kill -TERM 80865 : arret propre du processus suspect.
création de postmortem.txt avec sudo nano
PID arreté : 80865
signal utilisé : SIGTERM
commande utilisé : sudo nano /opt/tp-linux/6f52a3/m03/postmortem.txt
```bash
# Commandes / extraits de configuration appliques
```

- **Justification technique** : (A completer)

## 5. Verification & Tests de non-recurrence

> Prouvez par des commandes concretes que le probleme est resolu et survit a un rechargement ou redemarrage.
ps -p 80865 : aucun processus affiché après l'arret.
ps -p 80873 : PID 80873 toujours présent
conclusion : le processus légitime n'a pas été interrompu.
le processus suspect a été arreté avec SIGTERM
le processus légitime est toujours actif.
Commande : cat postmortem.txt 	resultat : le pid 80865 et le signal sigterm sont bien enregistrés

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
