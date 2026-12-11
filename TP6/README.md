# TP n° 6 : Gestion des utilisateurs et groupes sous Linux (RHEL 9)

**École :** École Marocaine des Sciences de l'Ingénieur (EMSI)  
**Filière :** 4IIR (4e année Ingénierie Informatique et Réseaux)  
**Module :** Administration Unix  
**Encadrant :** Mr. Noreddine Abghour  
**Réalisé par :** Badr Kaanoune (`badr@rhel9-badr`)  
**Année universitaire :** 2026/2027  
**Environnement technique :** Red Hat Enterprise Linux 9 (`RHEL 9 x86_64`)  

---

## Objectif et compétences visées
Ce travail pratique couvre l'administration complète des **comptes utilisateurs**, des **groupes** et des **privilèges d'accès** sous Red Hat Enterprise Linux 9 :
- Création, modification et suppression de comptes utilisateurs et de comptes système (`useradd`, `usermod`, `userdel`, `passwd`) ;
- Analyse et configuration des fichiers système (`/etc/passwd`, `/etc/shadow`, `/etc/group`, `/etc/default/useradd`, `/etc/skel`) ;
- Gestion de la validité, de l'expiration et du verrouillage des comptes et mots de passe (`chage`, `passwd -l` / `-u` / `-S`) ;
- Administration des groupes et des permissions sur les répertoires partagés (`groupadd`, `gpasswd`, `chown`, `chmod`) ;
- Délégation et restriction granulaire des privilèges administratifs (`wheel`, `sudo`, `visudo`).

---

## Contenu du dossier `TP6`

- `README.md` : Compte rendu complet en Markdown avec réponses détaillées et captures d'écran intégrées ;
- `Compte_Rendu_TP6_Utilisateurs_Groupes.pdf` : Version finale imprimable du rapport PDF ;
- `Compte_Rendu_TP6_Utilisateurs_Groupes.docx` : Version éditable Microsoft Word du rapport ;
- `screenshots/` : Ensemble des 20 captures d'écran des manipulations réalisées sous RHEL 9.

---

## Question 1 : Fichier de définition d'un compte utilisateur sous Linux

**Consigne :** Dans quel fichier un compte utilisateur est-il défini ?

### Réponse et explication technique
- Un compte utilisateur local est défini dans le fichier /etc/passwd (lisible par tous les utilisateurs). Chaque ligne correspond à un compte et comporte 7 champs séparés par deux-points : login:x:UID:GID:commentaire:répertoire_personnel:shell.
- Le caractère x dans le 2e champ indique que le mot de passe chiffré ainsi que les paramètres de validité et d'expiration sont stockés séparément dans le fichier sécurisé /etc/shadow (lisible uniquement par root).
- Les groupes locaux et leurs membres secondaires sont quant à eux définis dans le fichier /etc/group.

---

## Question 2 : Afficher l'aide et les options principales de la commande useradd

**Consigne :** La commande qui permet de créer un utilisateur est useradd. Afficher l'aide de cette commande afin de comprendre ses options les plus utiles.

### Commande exécutée
```bash
useradd --help
```

### Réponse et explication technique
- La commande useradd --help (ainsi que man useradd) présente l'ensemble des options disponibles pour créer et paramétrer un compte utilisateur sous RHEL 9.
- Les options les plus utiles sont : -m / -d <rép> (créer et spécifier le répertoire personnel), -s <shell> (définir l'interpréteur de commandes), -u <UID> (imposer un UID), -g <groupe> (groupe principal), -G <groupes> (groupes secondaires), -r (créer un compte système) et -e <AAAA-MM-JJ> (fixer une date d'expiration).

### Capture d'écran
![Affichage de l'aide complète de la commande useradd sur RHEL 9](./screenshots/q02_useradd_help.png)

---

## Questions 3, 4 & 5 : Créer l'utilisateur tp (/home/tp), vérifier sa création et analyser /etc/passwd, /etc/shadow et /etc/group

**Consigne :** Créer un nouvel utilisateur tp avec le répertoire /home/tp (Q3), vérifier qu'il a bien été créé (Q4), puis observer les modifications apportées aux fichiers /etc/passwd, /etc/shadow et /etc/group (Q5).

### Commandes exécutées
```bash
sudo useradd -m -d /home/tp tp
ls -ld /home/tp
tail -n 2 /etc/passwd
sudo tail -n 2 /etc/shadow
tail -n 2 /etc/group
```

### Réponse et explication technique
- Question 3 & 4 : La commande sudo useradd -m -d /home/tp tp crée le compte tp ainsi que son répertoire personnel /home/tp (permissions drwx------, propriétaire tp:tp).
- Question 5 — Modifications dans /etc/passwd : ajout de la ligne tp:x:1001:1001::/home/tp:/bin/bash (attribution du premier UID utilisateur disponible ≥ 1000, ici 1001).
- Question 5 — Modifications dans /etc/shadow : ajout de la ligne tp:!!:20798:0:99999:7::: ; le symbole !! indique que le compte est verrouillé tant qu'aucun mot de passe n'a été défini.
- Question 5 — Modifications dans /etc/group : création automatique d'un groupe privé homonyme tp:x:1001: portant le même GID (1001) que l'UID de l'utilisateur.

### Capture d'écran
![Création de tp (/home/tp) et inspection des ajouts dans /etc/passwd, /etc/shadow et /etc/group](./screenshots/q03_q05_create_verif_tp.png)

---

## Questions 6, 7 & 8 : Identifier l'interpréteur de commandes de tp, le changer en sh et filtrer avec grep

**Consigne :** Quel est l'interpréteur de commandes de l'utilisateur tp (Q6) ? Changer le shell de l'utilisateur tp en sh (Q7). À l'aide de grep, afficher la ligne dans /etc/passwd contenant les détails du compte tp (Q8).

### Commandes exécutées
```bash
sudo usermod -s /bin/sh tp
grep "^tp:" /etc/passwd
```

### Réponse et explication technique
- Question 6 : D'après le 7e champ de sa ligne initiale dans /etc/passwd (tp:x:1001:1001::/home/tp:/bin/bash), l'interpréteur de commandes par défaut de tp était /bin/bash.
- Question 7 : La commande sudo usermod -s /bin/sh tp modifie le shell de connexion du compte tp vers /bin/sh.
- Question 8 : L'expression régulière grep "^tp:" /etc/passwd isole uniquement la ligne commençant exactement par tp: et confirme la mise à jour : tp:x:1001:1001::/home/tp:/bin/sh.

### Capture d'écran
![Modification du shell de tp en /bin/sh et vérification via grep](./screenshots/q06_q08_shell_tp_grep.png)

---

## Questions 9, 10 & 11 : Identifier les groupes de tp et lui appliquer le mot de passe Emsi_1234

**Consigne :** À partir du résultat de la question 8, à quel groupe appartient tp (Q9) ? Comment savoir à quels autres groupes il appartient (Q10) ? Appliquer au compte tp le mot de passe « Emsi_1234 » (Q11).

### Commandes exécutées
```bash
groups tp
id tp
sudo passwd tp
sudo grep "^tp:" /etc/shadow
```

### Réponse et explication technique
- Question 9 : Dans tp:x:1001:1001::/home/tp:/bin/sh, le 4e champ (GID 1001) indique que tp appartient au groupe principal privé tp.
- Question 10 : Les commandes groups tp et id tp affichent l'ensemble des groupes (principal et secondaires) dont l'utilisateur est membre (ici uniquement uid=1001(tp) gid=1001(tp) groups=1001(tp)).
- Question 11 : La commande sudo passwd tp définit le mot de passe Emsi_1234. Dans /etc/shadow, le marqueur de verrouillage !! est remplacé par l'empreinte chiffrée SHA-512 ($6$rounds=100000$...), activant le compte.

### Capture d'écran
![Vérification des groupes de tp et activation du mot de passe Emsi_1234](./screenshots/q09_q11_groups_passwd_tp.png)

---

## Question 12 : Créer l'utilisateur système tpsys et analyser ses particularités

**Consigne :** Créer un utilisateur système tpsys. Quelles seront les particularités de cet utilisateur, par rapport aux utilisateurs classiques ?

### Commandes exécutées
```bash
sudo useradd -r tpsys
grep "^tpsys:" /etc/passwd
sudo grep "^tpsys:" /etc/shadow
ls -ld /home/tpsys
```

### Réponse et explication technique
- La commande sudo useradd -r tpsys crée un compte système destiné à l'exécution de services ou démons plutôt qu'à une session utilisateur interactive.
- Particularité 1 — UID/GID inférieur à 1000 : tpsys reçoit UID=984 et GID=981 (plage réservée aux comptes système sur RHEL 9, contre ≥ 1000 pour un compte classique).
- Particularité 2 — Absence de répertoire personnel : aucun dossier /home/tpsys n'est créé sur le disque (ls -ld /home/tpsys retourne No such file or directory).
- Particularité 3 — Aucun vieillissement de mot de passe : dans /etc/shadow, les champs min:max:warn restent vides (tpsys:!!:20798::::::).

### Capture d'écran
![Création du compte système tpsys (UID=984, sans répertoire /home/tpsys)](./screenshots/q12_useradd_system_tpsys.png)

---

## Question 13 : Lister tous les utilisateurs locaux du système

**Consigne :** Lister tous les utilisateurs.

### Commande exécutée
```bash
cut -d: -f1 /etc/passwd
```

### Réponse et explication technique
- La commande cut -d: -f1 /etc/passwd extrait le premier champ (le nom de connexion) de chaque ligne du fichier /etc/passwd.
- Elle permet d'afficher proprement l'intégralité des comptes locaux du système RHEL 9, des comptes système (root, bin, daemon, sshd, apache...) jusqu'aux comptes créés durant le TP (badr, tp, tpsys).

### Capture d'écran
![Extraction de la liste complète des comptes utilisateurs via /etc/passwd](./screenshots/q13_list_all_users.png)

---

## Questions 14 & 15 : Interpréter /etc/default/useradd et définir sh comme shell par défaut

**Consigne :** Parcourir le fichier /etc/default/useradd et interpréter les valeurs par défaut utilisées lorsque la commande useradd est appelée (Q14). Modifier ce fichier afin de définir sh comme shell par défaut pour les nouveaux utilisateurs (Q15).

### Commandes exécutées
```bash
cat /etc/default/useradd
sudo sed -i 's|^SHELL=.*|SHELL=/bin/sh|' /etc/default/useradd
cat /etc/default/useradd
```

### Réponse et explication technique
- Question 14 — Interprétation des directives de /etc/default/useradd : GROUP=100 (GID du groupe users si les groupes privés sont désactivés), HOME=/home (dossier parent des répertoires personnels), INACTIVE=-1 (pas de blocage automatique après expiration du mot de passe), EXPIRE= (aucune date d'expiration par défaut), SHELL=/bin/bash (interpréteur par défaut), SKEL=/etc/skel (répertoire squelette) et CREATE_MAIL_SPOOL=yes (création de la boîte mail locale).
- Question 15 : La directive SHELL=/bin/bash est modifiée en SHELL=/bin/sh dans /etc/default/useradd afin que tout nouvel utilisateur créé sans option -s reçoive automatiquement /bin/sh.

### Capture d'écran
![Lecture de /etc/default/useradd et modification de SHELL=/bin/sh](./screenshots/q14_q15_default_useradd_shell.png)

---

## Questions 16, 17 & 18 : Basculer temporairement sur le compte tp, vérifier l'identité et revenir au compte initial

**Consigne :** Changer temporairement l'identité et connectez-vous en tant que tp (Q16). Afficher l'identité de l'utilisateur courant (Q17). Revenir à votre compte initial (Q18).

### Commandes exécutées
```bash
su - tp
whoami
id
pwd
exit
whoami
```

### Réponse et explication technique
- Question 16 : La commande su - tp (avec le tiret - pour charger l'environnement complet de connexion) ouvre une session sous l'identité de tp après saisie du mot de passe Emsi_1234.
- Question 17 : Les commandes whoami, id et pwd confirment que l'utilisateur courant est tp (uid=1001(tp) gid=1001(tp)) dans son répertoire personnel /home/tp.
- Question 18 : La commande exit ferme le sous-shell de tp (logout) et ramène immédiatement sur la session initiale badr.

### Capture d'écran
![Changement d'identité avec su - tp, vérification (whoami/id) et retour via exit](./screenshots/q16_q18_su_tp_whoami_exit.png)

---

## Questions 19, 20 & 21 : Consulter la validité de tp (chage) et créer un compte temporaire tmpuser

**Consigne :** Lister les informations liées aux dates et durée de validité du compte tp et interpréter le résultat (Q19). Une fois le compte expiré, que se passe-t-il ? Créer un compte temporaire tmpuser (Q20). Quel est l'UID de l'utilisateur créé (Q21) ?

### Commandes exécutées
```bash
sudo chage -l tp
sudo useradd -e 2026-12-31 tmpuser
sudo chage -l tmpuser
id tmpuser
grep "^tmpuser:" /etc/passwd
```

### Réponse et explication technique
- Question 19 : sudo chage -l tp indique que le mot de passe a été modifié le 11 décembre 2026, que le mot de passe et le compte n'expirent jamais (never), avec une durée maximale de 99999 jours et un avertissement de 7 jours.
- Question 20 : Lorsque la date d'expiration d'un compte temporaire est dépassée, le module PAM bloque toute ouverture de session tout en conservant le compte et ses fichiers sur le système. Le compte temporaire est créé via sudo useradd -e 2026-12-31 tmpuser (Account expires : Dec 31, 2026).
- Question 21 : D'après id tmpuser et /etc/passwd, l'UID attribué à tmpuser est 1002 (et son shell est /bin/sh conformément à la modification de la Q15).

### Capture d'écran
![Consultation de chage -l tp et création du compte temporaire tmpuser (UID=1002)](./screenshots/q19_q21_chage_tmpuser.png)

---

## Questions 22 & 23 : Comparer id et groups, puis comparer /etc/skel avec le répertoire personnel

**Consigne :** Quelles informations obtenez-vous sur tp avec id et quelle est la différence avec groups (Q22) ? Quels fichiers sont présents dans /etc/skel et comment se comparent-ils avec votre répertoire utilisateur (Q23) ?

### Commandes exécutées
```bash
id tp
groups tp
ls -la /etc/skel
ls -la ~
```

### Réponse et explication technique
- Question 22 : id tp affiche les identifiants numériques et textuels complets (uid=1001(tp) gid=1001(tp) groups=1001(tp)), alors que groups tp affiche uniquement les noms textuels des groupes (tp : tp).
- Question 23 : Le répertoire squelette /etc/skel contient les fichiers cachés modèles d'environnement (.bash_logout, .bash_profile, .bashrc et le dossier .mozilla).
- Comparaison avec /home/badr (~) : le répertoire personnel de l'utilisateur contient ces mêmes fichiers squelettes copiés à la création, complétés par les répertoires et fichiers personnels générés à l'usage (Desktop, Documents, Downloads, .bash_history, .config, .cache, etc.).

### Captures d'écran
![Comparaison id/groups sur tp et inspection du contenu de /etc/skel](./screenshots/q22_q23_id_groups_skel.png)

![Contenu détaillé du répertoire utilisateur /home/badr (ls -la ~)](./screenshots/q23_home_dir_comparison.png)

---

## Question 24 : Ajouter bienvenue.txt dans /etc/skel et tester lors de la création d'un nouvel utilisateur

**Consigne :** Ajouter dans /etc/skel un fichier bienvenue.txt dans lequel vous écrirez quelques lignes. Créer un nouvel utilisateur : quel est le contenu de son répertoire utilisateur juste après sa création ?

### Commandes exécutées
```bash
printf 'Bienvenue sur le serveur RHEL 9 !\nCompte genere automatiquement depuis /etc/skel.\n' | sudo tee /etc/skel/bienvenue.txt
sudo useradd tp_test
sudo ls -la /home/tp_test
```

### Réponse et explication technique
- Après création de /etc/skel/bienvenue.txt, la création du nouveau compte tp_test via sudo useradd tp_test recopie automatiquement l'intégralité du squelette /etc/skel dans /home/tp_test.
- L'inspection avec sudo ls -la /home/tp_test confirme que le fichier bienvenue.txt est présent dès la création du compte et appartient automatiquement à tp_test:tp_test.

### Capture d'écran
![Ajout de bienvenue.txt dans /etc/skel et copie automatique dans /home/tp_test](./screenshots/q24_skel_bienvenue_tp_test.png)

---

## Questions 25, 26 & 27 : Créer le groupe IIR, y ajouter tp et identifier le groupe propriétaire par défaut d'un fichier

**Consigne :** Créer un nouveau groupe IIR (Q25). Modifier l'utilisateur tp pour qu'il appartienne au groupe IIR et donner deux commandes possibles (Q26). Quel est le groupe propriétaire par défaut à la création d'un fichier (Q27) ?

### Commandes exécutées
```bash
sudo groupadd IIR
grep "^IIR:" /etc/group
sudo usermod -aG IIR tp
id tp
groups tp
```

### Réponse et explication technique
- Question 25 : La commande sudo groupadd IIR crée le groupe IIR avec le GID 1004 dans /etc/group.
- Question 26 — Deux commandes possibles : (1) sudo usermod -aG IIR tp (ajoute IIR aux groupes secondaires de tp sans écraser les existants) et (2) sudo gpasswd -a tp IIR (ajoute directement le membre tp au groupe IIR).
- Question 27 : Par défaut sous Linux, tout fichier nouvellement créé reçoit comme groupe propriétaire le groupe principal (primary group, 4e champ de /etc/passwd) de l'utilisateur qui le crée (ici le groupe privé tp), sauf si le répertoire parent porte le bit spécial SGID (chmod g+s), auquel cas le fichier hérite du groupe propriétaire du répertoire.

### Capture d'écran
![Création du groupe IIR (GID=1004) et ajout de tp comme membre secondaire](./screenshots/q25_q26_groupadd_IIR_tp.png)

---

## Questions 28 & 29 : Créer /opt/donnees sous root et tester l'écriture en tant que tp

**Consigne :** Créer un répertoire /opt/donnees appartenant à l'utilisateur root (Q28). Se connecter en tant que tp et créer un fichier dans /opt/donnees. Que se passe-t-il (Q29) ?

### Commandes exécutées
```bash
sudo mkdir -p /opt/donnees
ls -ld /opt/donnees
su - tp
touch /opt/donnees/test.txt
exit
```

### Réponse et explication technique
- Question 28 : Le répertoire /opt/donnees est créé avec root:root comme propriétaire et les permissions par défaut drwxr-xr-x (755).
- Question 29 : Lorsqu'on se connecte en tant que tp et que l'on exécute touch /opt/donnees/test.txt, le système renvoie Permission denied.
- Explication : créer un fichier dans un répertoire requiert le droit d'écriture (w) sur ce répertoire. Or, tp appartient à la catégorie autres (r-x) qui ne dispose que de la lecture et de la traversée.

### Capture d'écran
![Création de /opt/donnees (root:root) et refus d'écriture pour tp (Permission denied)](./screenshots/q28_q29_opt_donnees_denied.png)

---

## Questions 30, 31 & 32 : Vérifier et attribuer les permissions sur /opt/donnees, puis créer un fichier en tant que tp

**Consigne :** Comment sait-on quelles permissions sont associées à un fichier donné (Q30) ? Quelles permissions doit-on assigner au répertoire /opt/donnees pour que tp puisse y écrire et le reste du monde uniquement lire (Q31) ? Se connecter en tant que tp et créer un fichier dans /opt/donnees (Q32).

### Commandes exécutées
```bash
sudo chown root:IIR /opt/donnees
sudo chmod 775 /opt/donnees
ls -ld /opt/donnees
su - tp
touch /opt/donnees/test.txt
ls -l /opt/donnees
exit
```

### Réponse et explication technique
- Question 30 : On inspecte les permissions avec ls -l <fichier> (ou ls -ld <répertoire> pour un dossier, et stat <chemin> pour les droits symboliques et octaux).
- Question 31 : On attribue le groupe IIR (dont tp est membre) au répertoire via sudo chown root:IIR /opt/donnees et on applique le mode 775 (drwxrwxr-x) via sudo chmod 775 /opt/donnees : droits complets (rwx) pour root et le groupe IIR, et lecture/traversée uniquement (r-x) pour les autres utilisateurs.
- Question 32 : Une fois connecté en tant que tp, la commande touch /opt/donnees/test.txt réussit sans erreur et crée le fichier avec pour propriétaire tp:tp.

### Capture d'écran
![Attribution de root:IIR (775) sur /opt/donnees et création réussie de test.txt par tp](./screenshots/q30_q32_opt_donnees_chmod775.png)

---

## Questions 33, 34 & 35 : Supprimer le compte tp, puis créer et activer l'utilisateur tp1 (UID 2003, groupe users, exp. 2026-12-31)

**Consigne :** Supprimer le compte de tp : que se passe-t-il pour son dossier personnel (Q33) ? Créer un utilisateur tp1, membre du groupe par défaut (users), ayant l'UID 2003 et qui expire le 31 décembre de l'année en cours (Q34). Activer le compte tp1 en lui définissant un mot de passe (Q35).

### Commandes exécutées
```bash
sudo userdel tp
ls -ld /home/tp
sudo useradd -g users -u 2003 -e 2026-12-31 tp1
id tp1
sudo chage -l tp1
sudo passwd tp1
```

### Réponse et explication technique
- Question 33 : La commande sudo userdel tp (exécutée sans l'option -r) supprime l'entrée du compte dans /etc/passwd, /etc/shadow et /etc/group, mais conserve le répertoire personnel /home/tp sur le disque. Comme l'UID 1001 n'a plus de correspondance nominative, ls -ld /home/tp affiche les identifiants numériques bruts 1001:1001.
- Question 34 : sudo useradd -g users -u 2003 -e 2026-12-31 tp1 crée tp1 avec l'UID 2003, le groupe principal users (GID 100) et une expiration fixée au 31 décembre 2026.
- Question 35 : La commande sudo passwd tp1 définit son mot de passe et déverrouille le compte.

### Capture d'écran
![Suppression de tp (conservation de /home/tp sous 1001:1001) et création/activation de tp1](./screenshots/q33_q35_userdel_tp_create_tp1.png)

---

## Questions 36, 37 & 38 : Imposer le changement de mot de passe de tp1 sous 2 jours, verrouiller puis déverrouiller le compte

**Consigne :** Obliger l'utilisateur tp1 à changer son mot de passe dès sa première connexion, dans un délai de 2 jours, puis tester (Q36). Verrouiller le compte de tp1 (Q37). Déverrouiller le compte de tp1 (Q38).

### Commandes exécutées
```bash
sudo chage -d 0 -M 2 tp1
sudo chage -l tp1
su - tp1
sudo passwd -l tp1
sudo passwd -S tp1
sudo grep "^tp1:" /etc/shadow
sudo passwd -u tp1
sudo passwd -S tp1
```

### Réponse et explication technique
- Question 36 : sudo chage -d 0 -M 2 tp1 force le renouvellement immédiat du mot de passe à la prochaine connexion (-d 0 → password must be changed) et limite sa durée de validité à 2 jours (-M 2). Lors du test avec su - tp1, le système exige effectivement la saisie d'un nouveau mot de passe avant d'ouvrir la session.
- Question 37 : sudo passwd -l tp1 verrouille le compte en ajoutant un préfixe ! devant l'empreinte chiffrée dans /etc/shadow (statut LK — Password locked).
- Question 38 : sudo passwd -u tp1 retire ce verrou et rétablit l'accès normal au compte (statut PS — Password set).

### Capture d'écran
![Changement obligatoire de mot de passe (chage -d 0 -M 2), verrouillage et déverrouillage de tp1](./screenshots/q36_q38_chage_lock_unlock_tp1.png)

---

## Questions 39, 40 & 41 : Tester sudo avec tp1 avant et après ajout au groupe administrateur wheel

**Consigne :** Se connecter avec tp1 et exécuter sudo cat /etc/shadow : que se passe-t-il (Q39) ? Ajouter tp1 au groupe wheel et vérifier son appartenance (Q40). Se reconnecter avec tp1 et relancer sudo cat /etc/shadow (Q41).

### Commandes exécutées
```bash
su - tp1
sudo cat /etc/shadow
exit
sudo usermod -aG wheel tp1
groups tp1
id tp1
su - tp1
sudo cat /etc/shadow | tail -n 5
exit
```

### Réponse et explication technique
- Question 39 : Avant son ajout à wheel, l'exécution de sudo cat /etc/shadow par tp1 est rejetée avec le message tp1 is not in the sudoers file, car aucun droit d'élévation de privilèges ne lui est accordé par défaut.
- Question 40 : sudo usermod -aG wheel tp1 rattache tp1 au groupe administrateur wheel (GID 10), ce que confirment groups tp1 et id tp1.
- Question 41 : Une fois membre de wheel, tp1 bénéficie de la règle %wheel ALL=(ALL) ALL de /etc/sudoers : sudo cat /etc/shadow s'exécute alors avec succès et affiche le contenu du fichier.

### Capture d'écran
![Refus initial de sudo, ajout de tp1 au groupe wheel et accès autorisé à /etc/shadow](./screenshots/q39_q41_sudo_wheel_tp1.png)

---

## Questions 42, 43 & 44 : Restreindre sudo uniquement à reboot via visudo, tester puis révoquer les privilèges

**Consigne :** Ouvrir /etc/sudoers avec visudo et autoriser uniquement tp1 à exécuter reboot avec sudo en indiquant la ligne ajoutée (Q42). Tester sudo reboot avec tp1 (Q43). Supprimer les privilèges sudo de tp1 et vérifier qu'il ne peut plus exécuter de commandes administratives (Q44).

### Commandes exécutées
```bash
sudo gpasswd -d tp1 wheel
sudo visudo
# Ligne ajoutée dans /etc/sudoers :
# tp1 ALL=(root) /usr/sbin/reboot
su - tp1
sudo reboot
# Après suppression de la ligne dans visudo :
su - tp1
sudo reboot
```

### Réponse et explication technique
- Question 42 : Après avoir retiré tp1 du groupe wheel (sudo gpasswd -d tp1 wheel) afin de supprimer ses droits administratifs globaux, l'ouverture sécurisée de /etc/sudoers via visudo permet d'ajouter la règle ciblée : tp1 ALL=(root) /usr/sbin/reboot.
- Question 43 : Lors du test sous l'identité tp1, l'exécution de sudo reboot déclenche immédiatement le redémarrage de la machine virtuelle RHEL 9 tandis que toute autre commande privilégiée est refusée : le comportement est parfaitement conforme à la restriction configurée.
- Question 44 : Après suppression de la ligne tp1 ALL=(root) /usr/sbin/reboot dans /etc/sudoers via visudo, une nouvelle tentative de sudo reboot par tp1 échoue avec le message tp1 is not in the sudoers file, confirmant la révocation totale de ses privilèges administratifs.

### Captures d'écran
![Règle fine ajoutée dans /etc/sudoers via visudo : tp1 ALL=(root) /usr/sbin/reboot](./screenshots/q42_visudo_tp1_reboot.png)

![Vérification après révocation dans visudo : sudo reboot refusé pour tp1](./screenshots/q44_revoke_sudo_tp1.png)

---

## Tableau récapitulatif des commandes du TP n° 6

| Questions | Objectif | Commande / Fichier clé | Résultat obtenu |
| :--- | :--- | :--- | :--- |
| **Q1** | Identifier le fichier de définition des comptes | `Fichier /etc/passwd` | 7 champs (login, UID, GID, home, shell) |
| **Q2** | Afficher l'aide de useradd | `useradd --help` | Options -m, -d, -s, -u, -g, -G, -r, -e |
| **Q3 – Q5** | Créer tp et vérifier les 3 fichiers système | `sudo useradd -m -d /home/tp tp` | UID/GID 1001, verrou !!, groupe privé tp |
| **Q6 – Q8** | Changer le shell de tp en /bin/sh et filtrer | `sudo usermod -s /bin/sh tp ; grep "^tp:" /etc/passwd` | Shell passé de /bin/bash à /bin/sh |
| **Q9 – Q11** | Vérifier les groupes et définir le mot de passe | `groups tp ; id tp ; sudo passwd tp` | Groupe tp (1001) ; mot de passe actif |
| **Q12** | Créer l'utilisateur système tpsys | `sudo useradd -r tpsys` | UID=984 (<1000), pas de /home/tpsys |
| **Q13** | Lister tous les utilisateurs locaux | `cut -d: -f1 /etc/passwd` | Liste complète de root à tpsys affichée |
| **Q14 & Q15** | Configurer /etc/default/useradd (SHELL=/bin/sh) | `sudo sed -i 's|^SHELL=.*|SHELL=/bin/sh|' ...` | Shell par défaut passé à /bin/sh |
| **Q16 – Q18** | Basculer sur tp puis revenir à badr | `su - tp ; whoami ; id ; exit` | Session tp vérifiée puis retour à badr |
| **Q19 – Q21** | Analyser la validité et créer tmpuser | `sudo chage -l tp ; sudo useradd -e 2026-12-31 tmpuser` | tmpuser créé (UID=1002, exp. 2026-12-31) |
| **Q22 & Q23** | Comparer id/groups et /etc/skel vs ~ | `id tp ; groups tp ; ls -la /etc/skel ~` | IDs numériques vs noms ; fichiers squelettes |
| **Q24** | Tester le squelette /etc/skel/bienvenue.txt | `sudo tee /etc/skel/bienvenue.txt ; useradd tp_test` | bienvenue.txt copié dans /home/tp_test |
| **Q25 – Q27** | Créer le groupe IIR et y ajouter tp | `sudo groupadd IIR ; sudo usermod -aG IIR tp` | tp membre de tp (1001) et IIR (1004) |
| **Q28 & Q29** | Créer /opt/donnees et tester avec tp | `sudo mkdir -p /opt/donnees ; touch .../test.txt` | Refus Permission denied pour tp |
| **Q30 – Q32** | Autoriser tp en écriture sur /opt/donnees | `chown root:IIR /opt/donnees ; chmod 775 ...` | Droits drwxrwxr-x ; création de test.txt OK |
| **Q33 – Q35** | Supprimer tp et créer/activer tp1 | `userdel tp ; useradd -g users -u 2003 -e 2026-12-31 tp1` | /home/tp conservé ; tp1 actif (UID 2003) |
| **Q36 – Q38** | Politique mot de passe, verrouillage/déverrouillage | `chage -d 0 -M 2 tp1 ; passwd -l / -u tp1` | Renouvellement testé ; statuts LK puis PS |
| **Q39 – Q41** | Déléguer les droits sudo via le groupe wheel | `sudo usermod -aG wheel tp1` | Refusé avant wheel ; autorisé après ajout |
| **Q42 – Q44** | Restreindre sudo à reboot puis révoquer | `visudo : tp1 ALL=(root) /usr/sbin/reboot` | Reboot autorisé seul, puis droits révoqués |
