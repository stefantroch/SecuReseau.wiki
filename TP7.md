# TP7 · Défendre

## Démarrer · Vérification SHA-256

<img width="937" height="168" alt="image" src="https://github.com/user-attachments/assets/cb8b0c2e-0025-4741-b675-58b0e01bbb20" />
---

## Mission 1 · Lire une capture comme un défenseur

### Q1 · Quelles machines se parlent ? Laquelle a commencé ?

<img width="1450" height="191" alt="image" src="https://github.com/user-attachments/assets/079ca3f2-e4e0-46dd-9851-bcd63d38da50" />

<img width="792" height="221" alt="image" src="https://github.com/user-attachments/assets/ac753d73-c869-4ac4-97f7-eb3664d40500" />

Deux machines se parlent :
- **172.16.0.8** (réseau privé) → c'est elle qui **commence** : elle envoie les SYN.
- **64.13.134.52** (IP publique) → la cible, elle ne fait que répondre.

### Q2 · Que fait-elle ? (avec la preuve)

172.16.0.8 fait un **scan de ports TCP SYN** sur 64.13.134.52.

Preuve : elle envoie des SYN vers de nombreux ports différents, toujours depuis le même port source (**36050**), et ne termine jamais la connexion.

### Q4 · Quels ports répondent ? Que veut dire chaque réponse ?

<img width="1726" height="292" alt="image" src="https://github.com/user-attachments/assets/372c9df8-1b34-4a3a-aa59-ff4af9c7264c" />

Filtre : `tcp.flags.syn==1 && tcp.flags.ack==1`

<img width="1477" height="273" alt="image" src="https://github.com/user-attachments/assets/bb0d6619-8b8b-42f4-b6f5-126daee4aa83" />


| Réponse de la cible | Signification |
|---|---|
| **SYN/ACK** | port **ouvert** (un service écoute) |
| **RST/ACK** | port **fermé** (la machine existe mais rien n'écoute) |
| **Rien** | port **filtré** (probablement un firewall qui bloque) |

- **Ouverts (SYN/ACK)** : **22** (SSH), **53** (DNS), **80** (HTTP)
- **Fermés (RST)** : 25 (SMTP), 70 (Gopher) → à confirmer avec `tcp.flags.reset==1`
- **Tous les autres** : aucune réponse → filtrés

**Pourquoi des retransmissions ?** Normalement : SYN → SYN/ACK → ACK.
Ici l'attaquant **n'envoie jamais le ACK final** : il a déjà son info (port ouvert), il n'a pas besoin d'ouvrir la connexion.
La cible, sans réponse, **retransmet son SYN/ACK** (à ~3 s, ~9 s, ~21 s).
C'est la signature d'un **SYN scan (half-open)**, type `nmap -sS` : plus rapide et plus discret qu'une connexion complète.

https://d3fend.mitre.org/

### Q5 · Tactique ATT&CK

![ATT&CK](screenshots/m1-q5-attack.png)

### D3FEND · Offensive Lookup sur la technique de Q5

![Offensive Lookup](screenshots/m1-d3fend-lookup.png)

![Parade dans la matrice](screenshots/m1-d3fend-parade.png)

---

## Mission 2 · Colonial Pipeline (2021)

### Étape 1 · Mes 4 parades

### Étape 1 · Mes parades

| # | Parade D3FEND | Tactique | Étape de l'attaque cassée |
|---|---------------|----------|---------------------------|
| 1 | **Multi-factor Authentication** (D3-MFA) | **Harden** | **L'entrée** : le mot de passe compromis ne suffit plus, il faut aussi le second facteur que l'attaquant n'a pas |
| 2 | **Account Locking** (D3-AL) | **Evict** | **Le compte VPN dormant** : un compte qui ne sert plus est désactivé, il n'y a plus de porte à ouvrir |
| 3 | **User Geolocation Logon Pattern Analysis** (D3-UGLPA) | **Detect** | **La connexion VPN suspecte** : un compte inactif depuis longtemps qui se connecte depuis un lieu inhabituel déclenche une alerte |
| 4 | **Restore File** (D3-RF) | **Restore** | **Le chiffrement / la rançon** : avec des sauvegardes hors ligne, on restaure les fichiers au lieu de payer 4,4 M$ |
| 5 | **Credential Compromise Scope Analysis** (D3-CCSA) | **Detect** | **Le mot de passe compromis** : en analysant l'historique des connexions, on repère quels identifiants ont fuité, pour les révoquer et voir jusqu'où l'attaquant est allé |

**Parade qui, à elle seule, aurait bloqué l'entrée : Multi-factor Authentication.**
Les attaquants avaient le bon mot de passe : sans le second facteur, ce mot de passe volé devenait inutile et ils ne passaient pas le VPN.


![Matrice D3FEND](screenshots/m2-e1-matrice.png)

### Étape 2 · Comparaison avec l'analyse MITRE

![Graphe Colonial Pipeline](screenshots/m2-e2-graphe.png)

![Zoom parades](screenshots/m2-e2-zoom.png)

- Mes parades présentes chez MITRE :
- Parade MITRE qui m'a échappé :
- Ma parade absente chez MITRE :

---

## Bonus · NotPetya (2017)

| # | Parade | Tactique D3FEND | Étape de l'attaque cassée |
|---|--------|-----------------|---------------------------|
| 1 |        |                 |                           |
| 2 |        |                 |                           |
| 3 |        |                 |                           |
| 4 |        |                 |                           |

![Graphe NotPetya](screenshots/bonus-notpetya-graphe.png)

- Comparaison avec MITRE :
