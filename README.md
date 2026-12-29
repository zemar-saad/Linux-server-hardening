# Durcissement d’un serveur Linux | Oracle Cloud

## 1. Présentation du projet

Un serveur exposé sur Internet constitue une cible potentielle pour de nombreuses menaces : tentatives de connexion non autorisées, exploitation de services vulnérables, compromission de comptes et élévation de privilèges.

Ce projet porte sur le déploiement et le durcissement d’un serveur Ubuntu hébergé sur Oracle Cloud Infrastructure (OCI), en appliquant les bonnes pratiques de sécurité des systèmes Linux.

L’objectif est de réduire la surface d’attaque du serveur, de sécuriser les accès administratifs et d’améliorer la visibilité sur les événements de sécurité.

La démarche repose sur une comparaison de l’état de sécurité du système avant et après durcissement, à l’aide de l’outil d’audit Lynis.

### Enjeux pour une entreprise

- Réduire les risques de compromission des serveurs exposés sur Internet.
- Protéger les accès administratifs et les ressources sensibles.
- Limiter les conséquences d’une éventuelle intrusion.
- Faciliter la détection et l’investigation des activités suspectes.
- Améliorer le niveau de sécurité global des infrastructures.

---

## 2. Environnement technique

| Composant | Technologie |
|---|---|
| Infrastructure Cloud | Oracle Cloud Infrastructure (OCI) |
| Système d’exploitation | Ubuntu Server LTS |
| Administration distante | OpenSSH |
| Pare-feu Cloud | OCI Security Lists / NSG |
| Pare-feu système | UFW |
| Protection contre les tentatives répétées | Fail2ban |
| Gestion des privilèges | sudo, permissions Linux |
| Journalisation | journald, rsyslog |
| Audit système | auditd |
| Audit de sécurité | Lynis |
| Scripting | Bash |

---

## 3. Architecture de sécurité

```mermaid
flowchart TD
    A[Internet] --> B[Oracle Cloud - Security Lists / NSG]
    B --> C[Pare-feu UFW]
    C --> D[Ubuntu Server]

    D --> E[OpenSSH]
    D --> F[Gestion des utilisateurs et privilèges]
    D --> G[Services système]

    E --> H[Fail2ban]
    E --> I[journald / rsyslog]
    F --> I
    G --> I
    D --> J[auditd]
    D --> K[Lynis]
```

L’architecture repose sur le principe de **défense en profondeur** : plusieurs couches de sécurité complémentaires permettent de limiter les risques, même lorsqu’un mécanisme de protection est insuffisant.

Le filtrage réseau intervient à la fois au niveau de l’infrastructure Cloud et du système d’exploitation.

---

## 4. Méthodologie

La démarche de durcissement s’articule autour de cinq étapes :

1. Déploiement et inventaire initial du serveur.
2. Audit de sécurité et identification des faiblesses.
3. Application des mesures de durcissement.
4. Validation fonctionnelle et tests de sécurité.
5. Nouvel audit et comparaison avec l’état initial.

```mermaid
flowchart LR
    A[Inventaire initial] --> B[Audit Lynis]
    B --> C[Durcissement]
    C --> D[Tests de sécurité]
    D --> E[Audit final]
    E --> F[Analyse comparative]
```

Cette approche permet de justifier les mesures de sécurité, de vérifier leur efficacité et de limiter les risques de régression.

---

## 5. Audit initial et cartographie de la surface d’attaque

Avant toute modification, un inventaire du système permet d’identifier les ressources exposées et les configurations présentant un risque potentiel.

Les principaux éléments analysés sont :

- Les comptes utilisateurs et leurs privilèges.
- Les services actifs et les ports en écoute.
- Les connexions réseau.
- La configuration du service SSH.
- Les permissions des fichiers sensibles.
- L’état des mises à jour.
- Les mécanismes de journalisation.
- Les règles de filtrage réseau.

### Commandes d’inventaire

```bash
# Informations système
hostnamectl
uname -r

# Ports et services en écoute
sudo ss -tulpn

# Services actifs
systemctl list-units --type=service --state=running

# Services activés au démarrage
systemctl list-unit-files --state=enabled

# Comptes utilisateurs
getent passwd

# Utilisateurs disposant de privilèges sudo
getent group sudo

# Historique des connexions
last

# État du pare-feu
sudo ufw status verbose
```

### Audit de sécurité avec Lynis

Lynis permet d’évaluer la configuration du système et d’identifier des recommandations de durcissement.

```bash
sudo apt install lynis
sudo lynis audit system
```

L’analyse couvre notamment les mécanismes d’authentification, les services, les permissions, le réseau, la journalisation et la configuration du noyau.

---

## 6. Mesures de durcissement

### 6.1. Mise à jour du système

La gestion des correctifs de sécurité constitue une première mesure de protection contre l’exploitation de vulnérabilités connues.

```bash
sudo apt update
sudo apt upgrade
sudo apt install unattended-upgrades
sudo dpkg-reconfigure unattended-upgrades
```

Les mises à jour automatiques de sécurité permettent de réduire la fenêtre d’exposition aux vulnérabilités connues.

### 6.2. Sécurisation des accès SSH

SSH constitue le principal point d’entrée administratif du serveur.

Les mesures de sécurité portent sur :

- L’authentification par clé publique.
- La désactivation de l’authentification par mot de passe.
- L’interdiction des connexions directes avec le compte root.
- La limitation des tentatives d’authentification.
- La restriction des utilisateurs autorisés à se connecter.
- La désactivation des fonctionnalités de redirection inutilisées.

Exemple de configuration SSH :

```text
PermitRootLogin no
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitEmptyPasswords no
MaxAuthTries 3
LoginGraceTime 30
X11Forwarding no
AllowTcpForwarding no
AllowAgentForwarding no
AllowUsers ubuntu
```

La configuration est validée avant son application :

```bash
sudo sshd -t
sudo sshd -T
sudo systemctl reload ssh
```

Une session administrative existante est conservée pendant la validation afin d’éviter toute perte d’accès au serveur.

### 6.3. Filtrage réseau

Le filtrage réseau repose sur deux niveaux complémentaires.

#### Au niveau Oracle Cloud

- Restriction des connexions entrantes aux services nécessaires.
- Limitation de l’accès SSH aux adresses IP administratives autorisées.
- Suppression des règles d’exposition inutiles.

#### Au niveau Ubuntu

UFW permet de contrôler les connexions entrantes et sortantes selon une politique adaptée au rôle du serveur.

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing

sudo ufw allow from <IP_ADMIN> to any port 22 proto tcp

sudo ufw enable
sudo ufw status verbose
```

Les règles nécessaires à l’administration sont vérifiées avant l’activation du pare-feu.

Le filtrage entrant repose sur le principe du refus par défaut : seuls les flux explicitement autorisés peuvent atteindre les services du serveur.

### 6.4. Protection contre les tentatives de connexion répétées

Fail2ban analyse les événements d’authentification et bloque temporairement les adresses IP présentant un comportement suspect.

```bash
sudo apt install fail2ban
sudo systemctl enable --now fail2ban
```

Exemple de configuration dans `/etc/fail2ban/jail.d/sshd.local` :

```ini
[sshd]
enabled = true
backend = systemd
port = ssh
maxretry = 5
findtime = 600
bantime = 3600
```

Vérification du mécanisme de protection :

```bash
sudo systemctl restart fail2ban
sudo fail2ban-client status sshd
```

Fail2ban constitue une protection complémentaire au filtrage réseau et aux mécanismes d’authentification SSH.

### 6.5. Gestion des utilisateurs et des privilèges

Le principe du moindre privilège consiste à attribuer uniquement les droits nécessaires à chaque utilisateur.

Les mesures de sécurité comprennent :

- L’identification des comptes privilégiés.
- La vérification des comptes inutilisés.
- La restriction des droits administratifs.
- L’utilisation de sudo pour les opérations privilégiées.
- La vérification des permissions des fichiers sensibles.
- Le contrôle des fichiers disposant de permissions SUID et SGID.

```bash
getent group sudo
sudo visudo -c

# Recherche des fichiers SUID et SGID
sudo find / -xdev -type f -perm /6000 2>/dev/null

# Vérification des permissions sensibles
sudo stat /etc/passwd /etc/shadow /etc/sudoers
```

Les permissions particulières et les comptes système sont analysés avant toute modification afin de préserver le fonctionnement des services légitimes.

### 6.6. Réduction de la surface d’attaque

Chaque service actif représente une surface d’exposition supplémentaire.

Le durcissement comprend :

- L’identification des services non nécessaires.
- La désactivation des services inutilisés.
- La suppression des paquets superflus après vérification de leurs dépendances.
- Le contrôle des ports ouverts.
- La vérification des services activés au démarrage.

```bash
sudo ss -tulpn
systemctl list-unit-files --state=enabled
```

Cette démarche permet de limiter les points d’entrée potentiels et de simplifier la supervision du système.

### 6.7. Durcissement des paramètres réseau du noyau

Certains paramètres du noyau Linux permettent de renforcer le comportement de la pile réseau.

Exemple de configuration dans `/etc/sysctl.d/99-hardening.conf` :

```ini
net.ipv4.ip_forward = 0

net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.default.accept_redirects = 0

net.ipv4.conf.all.send_redirects = 0
net.ipv4.conf.default.send_redirects = 0

net.ipv4.conf.all.accept_source_route = 0
net.ipv4.conf.default.accept_source_route = 0

net.ipv6.conf.all.accept_redirects = 0
net.ipv6.conf.default.accept_redirects = 0

net.ipv4.tcp_syncookies = 1

kernel.randomize_va_space = 2
```

Application des paramètres :

```bash
sudo sysctl --system
```

Ces paramètres sont adaptés au rôle du serveur et aux contraintes de son environnement réseau.

### 6.8. Journalisation et traçabilité

La sécurisation d’un système ne repose pas uniquement sur la prévention. Elle nécessite également une capacité à identifier et à analyser les activités suspectes.

Les mécanismes de journalisation permettent de surveiller :

- Les échecs et réussites d’authentification.
- Les connexions SSH.
- L’utilisation des privilèges administratifs.
- Les événements système.
- Les connexions bloquées par le pare-feu.

```bash
sudo journalctl -u ssh
sudo journalctl -u fail2ban
sudo journalctl _COMM=sudo
sudo journalctl -k
```

Activation de la journalisation du pare-feu :

```bash
sudo ufw logging on
```

La synchronisation horaire est également vérifiée afin de garantir la cohérence chronologique des événements lors d’une investigation.

```bash
timedatectl status
```

### 6.9. Audit des modifications sensibles avec auditd

Auditd permet de renforcer la traçabilité des opérations effectuées sur le système.

```bash
sudo apt install auditd
sudo systemctl enable --now auditd
```

Exemple de règles persistantes dans `/etc/audit/rules.d/hardening.rules` :

```text
-w /etc/passwd -p wa -k identity
-w /etc/shadow -p wa -k identity
-w /etc/group -p wa -k identity
-w /etc/sudoers -p wa -k privilege
-w /etc/sudoers.d/ -p wa -k privilege
-w /etc/ssh/sshd_config -p wa -k ssh_config
-w /etc/ssh/sshd_config.d/ -p wa -k ssh_config
```

Chargement et consultation des règles :

```bash
sudo augenrules --load
sudo auditctl -l
```

Recherche des événements associés :

```bash
sudo ausearch -k identity -i
sudo ausearch -k privilege -i
sudo ausearch -k ssh_config -i
```

Ces événements constituent des sources d’information utiles pour les investigations de sécurité et leur éventuelle intégration dans un SIEM.

---

## 7. Validation des mesures de sécurité

Le durcissement doit préserver les fonctionnalités légitimes du serveur tout en réduisant son exposition aux menaces.

Les scénarios de validation suivants permettent d’évaluer les mécanismes de protection.

| Scénario de test | Comportement attendu |
|---|---|
| Connexion SSH avec une clé autorisée | Accès autorisé |
| Connexion SSH par mot de passe | Accès refusé |
| Connexion SSH directe avec root | Accès refusé |
| Connexion depuis une IP non autorisée | Connexion bloquée |
| Échecs d’authentification SSH répétés depuis une IP autorisée | Blocage temporaire par Fail2ban |
| Connexion vers un port non autorisé | Connexion bloquée |
| Opération administrative non autorisée | Accès refusé |
| Modification d’un fichier surveillé | Événement enregistré par auditd |
| Utilisation de sudo | Opération journalisée |
| Redémarrage du serveur | Persistance des configurations |

Les scénarios de test s’inscrivent dans un environnement contrôlé, sur une infrastructure autorisée.

---

## 8. Audit comparatif avant et après durcissement

L’utilisation de Lynis permet de structurer l’évaluation de la sécurité du serveur à partir d’indicateurs mesurables.

La comparaison repose sur :

- L’indice de durcissement Lynis (Hardening Index).
- Le nombre d’avertissements.
- Les recommandations de sécurité.
- Les services actifs.
- Les ports exposés.
- Les configurations d’authentification.
- Les mécanismes de journalisation et d’audit.

### Conservation des rapports d’audit

Les rapports initiaux et finaux sont conservés séparément afin de permettre une comparaison des configurations.

```bash
# Audit initial
sudo lynis audit system

# Conservation du rapport initial
sudo cp /var/log/lynis-report.dat /var/log/lynis-before.dat
sudo cp /var/log/lynis.log /var/log/lynis-before.log
```

Après application des mesures de durcissement :

```bash
# Audit final
sudo lynis audit system

# Conservation du rapport final
sudo cp /var/log/lynis-report.dat /var/log/lynis-after.dat
sudo cp /var/log/lynis.log /var/log/lynis-after.log
```

### Comparaison des indices de durcissement

```bash
sudo grep '^hardening_index=' /var/log/lynis-before.dat
sudo grep '^hardening_index=' /var/log/lynis-after.dat
```

### Analyse des écarts

```bash
sudo diff -u /var/log/lynis-before.dat /var/log/lynis-after.dat
```

Les rapports générés par Lynis permettent de documenter les écarts de configuration et d’identifier les axes d’amélioration.

L’indice Lynis constitue un indicateur d’amélioration de la configuration du système, mais ne garantit pas à lui seul l’absence de vulnérabilités.

L’évaluation repose donc également sur les tests fonctionnels, l’analyse des configurations et la vérification des mécanismes de protection.

---

## 9. Couverture des risques

| Menace | Mesures de protection |
|---|---|
| Brute force SSH | Authentification par clé, Fail2ban |
| Accès distant non autorisé | Filtrage OCI et UFW |
| Compromission du compte root via SSH | Désactivation de la connexion directe |
| Exploitation de vulnérabilités connues | Gestion des correctifs |
| Exploitation de services inutilisés | Réduction de la surface d’attaque |
| Abus de privilèges | Moindre privilège, contrôle sudo |
| Modification de fichiers sensibles | Surveillance auditd |
| Activités suspectes non détectées | Journalisation et audit système |

---

## 10. Lien avec la cybersécurité défensive et le SOC

Ce projet s’inscrit dans une démarche de cybersécurité défensive associant prévention, détection et investigation.

Le durcissement réduit les possibilités de compromission, tandis que les mécanismes de journalisation fournissent des informations exploitables par un analyste SOC.

### Sources de données exploitables

| Source | Événements de sécurité |
|---|---|
| OpenSSH | Connexions réussies et échouées |
| UFW | Connexions réseau bloquées |
| Fail2ban | Détection et blocage des IP suspectes |
| auditd | Modifications des fichiers sensibles |
| sudo | Utilisation des privilèges administratifs |
| journald / rsyslog | Événements système et authentification |

### Exemples de cas de détection

- Multiples échecs d’authentification SSH.
- Tentatives de connexion avec le compte root.
- Utilisation inhabituelle de privilèges administratifs.
- Modification de la configuration SSH.
- Modification des comptes et groupes utilisateurs.
- Activités réseau bloquées par le pare-feu.

### Correspondance avec MITRE ATT&CK

| Technique | Identifiant | Contrôles associés |
|---|---|---|
| Brute Force | T1110 | SSH, Fail2ban, journaux d’authentification |
| Remote Services: SSH | T1021.004 | Filtrage réseau, contrôle des accès SSH |
| Valid Accounts | T1078 | Gestion des comptes, journalisation |
| Sudo and Sudo Caching | T1548.003 | Contrôle sudo, audit des privilèges |
| Account Manipulation | T1098 | Surveillance des fichiers d’identité avec auditd |

Ces événements peuvent être centralisés dans un SIEM tel que Wazuh, Elastic Security ou Splunk afin de mettre en place des règles de détection et de corrélation.

---

## 11. Compétences mobilisées

### Administration systèmes et Cloud

- Déploiement et administration d’un serveur Linux.
- Configuration d’une infrastructure Oracle Cloud.
- Gestion des services et des utilisateurs.
- Administration distante sécurisée.

### Sécurité des systèmes et des réseaux

- Linux Hardening.
- Sécurisation des accès SSH.
- Filtrage réseau multicouche.
- Gestion des privilèges et des permissions.
- Réduction de la surface d’attaque.
- Gestion des correctifs de sécurité.
- Application des principes de défense en profondeur et de moindre privilège.

### Audit et cybersécurité défensive

- Audit de configuration avec Lynis.
- Analyse des journaux Linux.
- Surveillance des événements sensibles avec auditd.
- Validation des contrôles de sécurité.
- Analyse comparative du niveau de durcissement.
- Identification de sources de données exploitables par un SOC.

---

## 12. Limites et perspectives

Le durcissement constitue un processus continu qui doit évoluer avec les menaces, les vulnérabilités et les besoins opérationnels.

Plusieurs axes permettent d’étendre cette démarche :

- Centralisation des journaux dans un SIEM.
- Déploiement d’un mécanisme de surveillance de l’intégrité des fichiers (FIM).
- Automatisation du durcissement avec Bash ou Ansible.
- Évaluation de la configuration selon les recommandations CIS Benchmarks.
- Mise en place d’une stratégie de sauvegarde et de restauration.
- Audits de sécurité périodiques et surveillance des écarts de configuration.

---

## 13. Références

- [Ubuntu Security Documentation](https://documentation.ubuntu.com/security/)
- [Oracle Cloud Infrastructure Documentation](https://docs.oracle.com/en-us/iaas/Content/home.htm)
- [Lynis - CISOfy](https://github.com/CISOfy/lynis)
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks)
- [OpenSSH Documentation](https://www.openssh.com/manual.html)
- [Fail2ban](https://github.com/fail2ban/fail2ban)
- [MITRE ATT&CK](https://attack.mitre.org/)

---

## Auteur

**Mohammed Saad ZEMAR**

Étudiant en MSc CGE Management de la Cybersécurité à l’ECE Paris.

Intérêts : cybersécurité défensive, SOC, sécurité des infrastructures et administration des systèmes Linux.

[LinkedIn](https://www.linkedin.com/in/mohammed-saad-zemar-076424343/) | [GitHub](https://github.com/zemar-saad) | [TryHackMe](https://tryhackme.com/p/zemar.saad)
