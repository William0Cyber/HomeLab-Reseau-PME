# Homelab : réseau d'une PME (pfSense, Active Directory, GPO, VLAN)

Réseau complet d'une petite entreprise fictive, monté de zéro dans des machines virtuelles Hyper-V : un pare-feu pfSense, un domaine Active Directory, un dossier partagé protégé par groupe, des GPO, et une segmentation en VLAN avec des règles de pare-feu vérifiées par des tests.

**Compétences mises en œuvre :** pfSense · Active Directory · DNS · DHCP · GPO · droits NTFS et de partage · VLAN 802.1Q · règles de pare-feu · Hyper-V · PowerShell · diagnostic réseau

---

## Sommaire

1. [Architecture](#architecture)
2. [Environnement](#environnement)
3. [Étape 1 : pare-feu pfSense](#étape-1--pare-feu-pfsense)
4. [Étape 2 : Active Directory](#étape-2--active-directory)
5. [Étape 3 : partage et GPO](#étape-3--partage-et-gpo)
6. [Étape 4 : VLAN et règles de pare-feu](#étape-4--vlan-et-règles-de-pare-feu)
7. [Problèmes rencontrés et résolution](#problèmes-rencontrés-et-résolution)
8. [Sécurité](#sécurité)
9. [Ce que j'ai appris](#ce-que-jai-appris)
10. [Pistes d'amélioration](#pistes-damélioration)

---

## Architecture

```
                    Internet
                       │
                 Box (192.168.1.1)
                       │
              WAN hn0 (DHCP, 192.168.1.0/24)
              ┌────────┴────────┐
              │     pfSense     │
              └────────┬────────┘
              LAN hn1 (trunk 802.1Q)
   ┌───────────────┬───┴───────────┬───────────────┐
   │               │               │               │
 LAN natif      VLAN 10         VLAN 20         VLAN 99
 10.0.0.0/24    COMPTA          RH              INVITES
                10.0.10.0/24    10.0.20.0/24    10.0.99.0/24
   │
 SRV-AD01 (10.0.0.10)
 contrôleur de domaine pme.local, DNS, partage Compta
```

| Réseau | Passerelle | DHCP | DNS distribué | Accès |
|---|---|---|---|---|
| LAN | 10.0.0.1 | .100 → .200 | 10.0.0.10 (AD) | Serveurs |
| VLAN 10 COMPTA | 10.0.10.1 | .100 → .200 | 10.0.0.10 (AD) | Serveur AD + internet |
| VLAN 20 RH | 10.0.20.1 | .100 → .200 | 10.0.0.10 (AD) | Serveur AD + internet |
| VLAN 99 INVITES | 10.0.99.1 | .100 → .200 | 1.1.1.1 | Internet uniquement |

---

## Environnement

- **Hyperviseur :** Hyper-V sur Windows 11 Pro
- **Pare-feu :** pfSense CE 2.9.2 (VM génération 2, 2 Go de RAM)
- **Serveur :** Windows Server 2025 Standard, SRV-AD01 (2 vCPU, 4 Go de RAM)
- **Poste client :** Windows 11 Entreprise, joint au domaine (2 vCPU, 4 Go de RAM)
- **Commutateurs virtuels :** « WAN » externe (relié à la carte physique), « LAN » privé

---

## Étape 1 : pare-feu pfSense

**Objectif :** placer un pare-feu entre internet et le réseau de l'entreprise.

- Deux interfaces : WAN (hn0) en DHCP depuis la box, LAN (hn1) en **10.0.0.1/24**.
- Serveur DHCP sur le LAN, plage 10.0.0.100 à 10.0.0.200.
- « Block RFC1918 Private Networks » décoché sur le WAN, comme on le fait quand pfSense est placé derrière une box : son WAN est lui-même dans un réseau privé (192.168.1.0/24).
- Mot de passe administrateur par défaut remplacé, IPv6 désactivée sur le WAN (le LAN n'utilise que l'IPv4).

**Preuve :** depuis le poste client, `tracert 1.1.1.1` passe d'abord par pfSense (10.0.0.1), puis par la box. Le trafic traverse bien le pare-feu.

![Paramètres de la VM pfSense](images/01-vm-pfsense-parametres.png)
![Console pfSense : WAN et LAN](images/02-console-wan-lan.png)
![Tableau de bord pfSense](images/04-webgui-pfsense.png)
![tracert depuis le client](images/05-tracert-client.png)

---

## Étape 2 : Active Directory

**Objectif :** centraliser les comptes, l'authentification et le DNS de l'entreprise.

- **SRV-AD01** en IP fixe 10.0.0.10/24, passerelle pfSense, DNS 127.0.0.1. Un contrôleur de domaine a toujours une adresse fixe, sinon les clients ne le retrouvent plus.
- Rôle AD DS installé, nouvelle forêt **pme.local**. Le DNS s'installe avec.
- Redirecteurs DNS vers 1.1.1.1 et 9.9.9.9 : le serveur répond pour pme.local et transmet le reste.
- DHCP de pfSense modifié pour distribuer **10.0.0.10** comme DNS : les postes trouvent le domaine automatiquement.

**Organisation de l'annuaire :**

```
pme.local
└── PME
    ├── Utilisateurs
    │   ├── Compta      (2 comptes)
    │   ├── RH          (2 comptes)
    │   └── Direction   (2 comptes)
    ├── Ordinateurs
    └── Groupes         GG_Compta, GG_RH, GG_Direction
```

- 6 comptes fictifs, avec changement de mot de passe obligatoire à la première connexion : l'administrateur ne connaît jamais le vrai mot de passe d'un employé.
- Groupes globaux de sécurité, un par service. Les droits sont donnés aux groupes, jamais aux personnes.
- Poste client joint au domaine et rangé dans PME > Ordinateurs. `whoami` renvoie `pme\j.martin`.

![IP fixe de SRV-AD01](images/06-ip-fixe-srv-ad01.png)
![Domaine pme.local](images/07-domaine-pme-local.png)
![Unités d'organisation et utilisateurs](images/08-ou-utilisateurs.png)
![Membres du groupe GG_Compta](images/09-groupe-compta.png)
![Client connecté au domaine](images/10-client-domaine.png)

---

## Étape 3 : partage et GPO

### Dossier partagé de la compta

- `C:\Partages\Compta` sur SRV-AD01, partagé sous le nom « Compta ».
- **Droits de partage :** « Tout le monde » retiré, GG_Compta en Modifier.
- **Droits NTFS :** héritage désactivé, groupe « Utilisateurs » retiré, GG_Compta en Modification. Restent Administrateurs, Système et Créateur propriétaire.
- Pourquoi désactiver l'héritage : sans ça, le dossier reprend les droits du disque C:, où tous les utilisateurs du domaine peuvent lire.

### GPO_Compta_Lecteur

- Liée à l'UO PME > Utilisateurs > Compta.
- Configuration utilisateur > Préférences > Paramètres Windows > Mappages de lecteurs : `\\SRV-AD01\Compta` en **S:**.
- La règle suit l'utilisateur : un employé de la compta retrouve son lecteur sur n'importe quel poste.

### GPO_Postes_BlocageUSB

- Liée à l'UO PME > Ordinateurs.
- Configuration ordinateur > Stratégies > Modèles d'administration > Système > Accès au stockage amovible : « Toutes les classes de stockage amovible : refuser tout accès ».
- But : empêcher les fuites de données et l'entrée de logiciels malveillants par clé USB, quel que soit l'utilisateur.

**Preuves :** le lecteur S: apparaît chez un employé de la compta, et `gpresult /r /scope computer` montre GPO_Postes_BlocageUSB appliquée au poste. Je n'ai pas pu tester le blocage avec une vraie clé : Hyper-V ne transmet pas simplement une clé USB à une VM.

![Droits du partage Compta](images/11-droits-partage-compta.png)
![Lecteur S: chez un employé de la compta](images/12-lecteur-compta.png)
![gpresult](images/13-gpresult.png)

---

## Étape 4 : VLAN et règles de pare-feu

**Objectif :** isoler les services entre eux, et les invités du reste de l'entreprise.

### Trunk Hyper-V

Dans l'interface d'Hyper-V, une carte réseau ne porte qu'un seul VLAN. Pour que pfSense reçoive plusieurs VLAN étiquetés, sa carte LAN est passée en **trunk** en PowerShell sur l'hôte :

```powershell
Get-VMNetworkAdapter -VMName "PFSENSE" | Where-Object SwitchName -eq "LAN" |
    Set-VMNetworkAdapterVlan -Trunk -AllowedVlanIdList "10,20,99" -NativeVlanId 0
```

Le VLAN natif 0 garde le LAN existant (serveur) fonctionnel sans étiquette.

### Interfaces et DHCP

- VLAN 10, 20 et 99 créés sur hn1, puis assignés comme interfaces COMPTA, RH et INVITES, chacune en /24.
- Un serveur DHCP par VLAN. Les invités reçoivent un DNS public (1.1.1.1) et le domaine `invites.local`, pour ne pas exposer le nom du domaine interne.
- Alias **RESEAUX_PRIVES** = 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16 (les trois plages privées).

### Règles

pfSense lit les règles de haut en bas et applique **la première qui correspond**. L'ordre est donc essentiel.

**INVITES**

| # | Action | Source | Destination | Rôle |
|---|---|---|---|---|
| 1 | Block | INVITES subnets | RESEAUX_PRIVES | Aucun accès à l'entreprise ni à la box |
| 2 | Pass | INVITES subnets | any | Internet |

**COMPTA** (et RH, avec les mêmes règles)

| # | Action | Source | Destination | Rôle |
|---|---|---|---|---|
| 1 | Pass | COMPTA subnets | 10.0.0.10 | Serveur AD : domaine, DNS, lecteur S: |
| 2 | Block | COMPTA subnets | RESEAUX_PRIVES | Pas d'accès aux RH, au LAN ni à la box |
| 3 | Pass | COMPTA subnets | any | Internet |

L'exception (le serveur) passe avant le blocage général, et internet arrive en dernier.

### Tests

Le poste client a été placé dans le VLAN 99, puis dans le VLAN 10 (Hyper-V > Carte réseau > identification de réseau local virtuel).

| Test | VLAN 99 INVITES | VLAN 10 COMPTA |
|---|---|---|
| Adresse reçue | 10.0.99.100, suffixe invites.local | 10.0.10.100, suffixe pme.local |
| Serveur AD (10.0.0.10) | ❌ bloqué | ✅ joignable, connexion au domaine et lecteur S: |
| Box (192.168.1.1) | ❌ bloquée | non testé |
| Passerelle RH (10.0.20.1) | non testé | ❌ bloquée |
| Internet (google.fr) | ✅ | ✅ |

**Résultat :** la compta accède au serveur et à internet, mais pas au réseau des RH. Les invités n'ont qu'internet. Le VLAN RH reprend exactement les règles de COMPTA, mais je ne l'ai pas testé avec un poste.

![Interfaces VLAN](images/14-interfaces-vlan.png)
![Règles INVITES](images/15-regles-invites.png)
![Test depuis le VLAN invités](images/16-test-invites.png)
![Règles COMPTA](images/17-regles-compta.png)
![Test depuis le VLAN COMPTA : ipconfig et ping](images/18-test-compta-ipconfig.png)
![Test depuis le VLAN COMPTA : lecteur S:](images/19-test-compta-lecteur.png)

---

## Problèmes rencontrés et résolution

### 1. Le lecteur S: n'apparaissait pas

`gpresult /r` montrait bien la GPO appliquée, mais aucun lecteur dans l'explorateur. Plutôt que de tout refaire, j'ai vérifié chaque couche, l'une après l'autre :

1. `ping 10.0.0.10` : le serveur répond, le réseau n'est pas en cause.
2. `net share` sur le serveur : le partage Compta existe.
3. `Test-NetConnection 10.0.0.10 -Port 445` : True, le partage de fichiers (SMB) est joignable.
4. Restait la GPO elle-même. En la relisant, j'ai vu que le chemin commençait par **un seul anti-slash** : `\SRV-AD01\Compta`.

La faute venait du clavier : la VM était en QWERTY Canada, où l'anti-slash n'est pas au même endroit. J'ai corrigé le chemin en `\\SRV-AD01\Compta` et gardé une seule disposition de clavier. Le lecteur est apparu à la reconnexion suivante.

### 2. Des règles de pare-feu dans le mauvais ordre

Sur INVITES, puis de nouveau sur COMPTA, la règle qui autorise internet s'est retrouvée tout en haut. Comme pfSense applique la première règle qui correspond, elle laissait tout passer, et les règles de blocage en dessous ne servaient à rien.

J'ai remis les règles dans l'ordre (l'exception, puis le blocage, puis internet). Depuis, je relis la liste avant chaque Apply Changes, et je vérifie par un test.

### 3. Un blocage trop étroit pour les invités

Ma première règle ne bloquait que 10.0.0.0/8. En la relisant avant de tester, je me suis rendu compte qu'elle laissait passer la box et l'adresse WAN de pfSense, qui sont en 192.168.1.0/24.

J'ai créé l'alias RESEAUX_PRIVES avec les trois plages privées. J'avais d'abord pensé mettre 172 et 192 en /8, mais ça aurait aussi bloqué de vraies adresses publiques. Le test a ensuite confirmé que la box n'était plus joignable.

### 4. Pas de DHCP possible sur les VLAN

Les VLAN n'apparaissaient pas dans le menu DHCP Server. J'avais laissé le masque en /32 sur leurs interfaces : une seule adresse, donc aucune place pour en distribuer. Corrigé en /24.

### 5. Le LAN en conflit avec la box

Par défaut, pfSense met son LAN en 192.168.1.1/24. Or le WAN recevait déjà une adresse de la box dans ce même réseau, et deux interfaces ne peuvent pas être dans le même réseau. J'ai passé le LAN en 10.0.0.1/24.

### Plus rapidement

- Après la promotion en contrôleur de domaine, les comptes locaux du serveur n'existent plus : il faut se connecter avec `PME\Administrateur`.
- La session étendue d'Hyper-V passe par le Bureau à distance, auquel un employé n'a pas droit. Pour tester avec le compte de Julie, j'ai désactivé la session étendue.

---

## Sécurité

- Aucun mot de passe dans ce dépôt ni sur les captures. Les mots de passe du labo sont dans un gestionnaire de mots de passe.
- Le mot de passe administrateur par défaut de pfSense a été changé dès la première connexion.
- Aucune adresse IP publique visible : IPv6 désactivée sur le WAN, `tracert` coupé après la box.
- Les comptes utilisateurs sont fictifs.

---

## Ce que j'ai appris

- Le plan d'adressage se prévoit avant de configurer quoi que ce soit. Mon conflit avec la box venait de là.
- On donne les droits à des groupes, pas à des personnes. Pour un nouvel employé de la compta, il suffit de l'ajouter dans GG_Compta.
- Un partage Windows a deux niveaux de droits, le partage et le NTFS, et il faut que les deux autorisent l'accès.
- Une GPO utilisateur suit la personne sur tous les postes, une GPO ordinateur s'applique au poste, quel que soit l'utilisateur.
- Sur un pare-feu, l'ordre des règles compte autant que les règles elles-mêmes.
- Une règle qui « a l'air bonne » ne suffit pas : je la teste depuis le réseau concerné.
- Quand quelque chose est « appliqué » mais ne marche pas, je vérifie couche par couche au lieu de tout recommencer.

---

## Pistes d'amélioration

- Tester les règles du VLAN RH avec un poste, et le blocage USB sur une machine physique.
- Limiter la règle vers le serveur aux ports utiles (DNS, Kerberos, LDAP, SMB) au lieu d'ouvrir toute l'adresse.
- Utiliser un nom de domaine interne basé sur un vrai domaine (par exemple `ad.monentreprise.fr`) plutôt que `.local`, que Microsoft déconseille aujourd'hui.
- Nommer les postes selon une convention (`PC-COMPTA01`) avant de les joindre au domaine.
- Ajouter un second contrôleur de domaine pour la redondance.
- Mettre en place un VPN pour le travail à distance et centraliser les journaux du pare-feu.
