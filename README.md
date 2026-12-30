<div align="center">

# 🍝 Pasta Scaduta
### Infrastructure Active Directory multi-sites : France · Pologne · Chine

![Windows Server](https://img.shields.io/badge/Windows%20Server-AD%20DS-0078D4?logo=windows&logoColor=white)
![Active Directory](https://img.shields.io/badge/Domaine-pasta.local-5E5E5E)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?logo=powershell&logoColor=white)
![VMware](https://img.shields.io/badge/Lab-VMware-607078?logo=vmware&logoColor=white)

*Un annuaire commun pour une entreprise présente dans trois pays.*

</div>

---

## 📑 Sommaire
1. [Contexte et objectif](#-contexte-et-objectif)
2. [Architecture du laboratoire](#-architecture-du-laboratoire)
3. [Démarche](#-démarche)
4. [Réalisation pas à pas](#-réalisation-pas-à-pas)
5. [Commandes utilisées](#-commandes-utilisées)
6. [Résultats et validation](#-résultats-et-validation)
7. [Difficulté rencontrée](#-difficulté-rencontrée)
8. [Compétences](#-compétences)

---

## 🎯 Contexte et objectif
Pasta Scaduta, entreprise fictive de pâtes, s'étend de la France vers la Pologne et la Chine. Projet Supinfo (PGE2) : mettre en place les bases de son infrastructure Windows Server.

## 🖥️ Architecture du laboratoire

| Machine | Site | Adresse IP | Rôle |
|---|---|---|---|
| `DC-FR` (nom d'hôte `DC-R`) | France | `10.10.10.201` | Contrôleur de domaine, DNS, DHCP, DFS, IIS |
| `DC-PL` | Pologne | `10.20.20.202` | Contrôleur de domaine, DNS, DFS, IIS |
| `RODC-CN` | Chine | `10.30.30.203` | Contrôleur en lecture seule |
| `ADMIN-FR` | France | | Outils d'administration |
| `CLIENT11` | | | Poste client |
| `DC-AMM` | Partenaire | `10.10.10.207` | Forêt `pasta-ammuffita.local` |

```mermaid
flowchart TB
    subgraph D["Domaine pasta.local"]
        FR["France<br/>DC-FR"]
        PL["Pologne<br/>DC-PL"]
        CN["Chine<br/>RODC-CN"]
        FR <-->|réplication| PL
        FR -->|lecture seule| CN
    end
    FR <-.->|approbation de forêt| AMM["pasta-ammuffita.local<br/>DC-AMM"]
```

## 🧭 Démarche

```mermaid
flowchart TD
    A["1. Réseaux VMware"] --> B["2. Forêt pasta.local"]
    B --> C["3. Sites AD et réplication"]
    C --> D["4. OU, groupes, DHCP"]
    D --> E["5. DFS"]
    E --> F["6. IIS et DNS"]
    F --> G["7. GPO"]
    G --> H["8. Administration et approbation"]
```

## 🛠️ Réalisation pas à pas

### 1️⃣ Active Directory
Deux contrôleurs complets (France, Pologne) et un RODC pour la Chine, site moins sécurisé.

![Les trois contrôleurs de domaine](captures/controleurs.png)

### 2️⃣ Sites et réplication
Un site AD par pays. Coût 400, réplication autorisée de 20h à 6h pour ménager la bande passante.

<table><tr>
<td><img src="captures/sites.png" alt="Sites AD"><br><sub>Un contrôleur par site</sub></td>
<td><img src="captures/planification.png" alt="Planification"><br><sub>Réplication de 20h à 6h</sub></td>
</tr></table>

### 3️⃣ Fichiers partagés (DFS)
Espace de noms `\\pasta.local\Partages`, dossiers répliqués entre la France et la Pologne, droits NTFS par département.

<table><tr>
<td><img src="captures/dfs-cibles.png" alt="Cibles DFS"><br><sub>Deux cibles par dossier</sub></td>
<td><img src="captures/dfs-droits.jpg" alt="Droits NTFS"><br><sub>Groupe GC_IT sur le dossier IT</sub></td>
</tr></table>

![Réplication DFS](captures/dfs-replication.png)

### 4️⃣ Site web (IIS)
IIS sur les deux sites principaux et stratégies DNS pour `pasta-scaduta.com`.

![Site ouvert sur DC-FR](captures/site-web.png)
<sub>Le site affiché depuis DC-FR</sub>

### 5️⃣ Stratégies de groupe
Mots de passe (règle renforcée pour l'IT), 7-Zip et Notepad++, fond d'écran, restrictions, lecteur réseau.

![GPO du domaine](captures/gpo.png)

### 6️⃣ Approbation de forêt
Approbation bidirectionnelle avec l'entreprise partenaire.

![Propriétés de l'approbation](captures/approbation.png)

## 💻 Commandes utilisées
```powershell
Get-ADDomainController -Filter * | Select Name, Site, IsReadOnly
repadmin /replsummary
repadmin /syncall /AdeP
dcdiag
nltest /dsgetsite
gpupdate /force
```

## ✅ Résultats et validation

| Contrôle | Résultat |
|---|---|
| Contrôleurs de domaine | ✅ 3, dont 1 en lecture seule |
| `repadmin /replsummary` | ✅ 0 échec |
| `dcdiag` (tests affichés) | ✅ réussis |
| Dossiers DFS | ✅ 2 cibles (France, Pologne) |
| Approbation de forêt | ✅ créée, bidirectionnelle |

![dcdiag](captures/dcdiag.jpg)

## 🧩 Difficulté rencontrée
**La réplication échouait** entre la France et la Pologne (erreur 8524, recherche DNS). Après correction, plus aucun échec.

<table><tr>
<td><img src="captures/replication-erreur.png" alt="Avant"><br><sub>Avant</sub></td>
<td><img src="captures/replication-ok.png" alt="Après"><br><sub>Après</sub></td>
</tr></table>

## 🎓 Compétences
`Active Directory` · `DNS` · `RODC` · `DFS` · `GPO` · `IIS` · `PowerShell` · `VMware`

---

<div align="center">

**Auteur :** Karim Sidibe · Projet Windows Server · 2026

</div>
