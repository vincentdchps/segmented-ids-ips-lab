# Configuration — VM attaquant 

## 1. plan d'adressage

L'objectif est de configurer la machine virtuelle **Kali Linux** sur le réseau **EXT** conformément au plan d'adressage défini et de vérifier sa connectivité.

| Paramètre | Valeur attendue | Valeur configurée |
| :--- | :--- | :--- |
| **Zone / Réseau** | EXT | EXT |
| **Sous-réseau** | `10.0.0.4/30` | `10.0.0.4/30` |
| **Masque de sous-réseau** | `255.255.255.252` (`/30`) | `/30` (`255.255.255.252`) |
| **Adresse IP Kali** | `10.0.0.6` | `10.0.0.6` |
| **Adresse de broadcast** | `10.0.0.7` | `10.0.0.7` |
| **Passerelle par défaut** | `10.0.0.5` | `10.0.0.5` |
| **Interface active** | `eth0` | `eth0` (`UP`) |

---

## 2. Vérification de l'adressage IP et du routage

### Commandes exécutées
```bash
ip a
ip r
```

### Résultats observés
* **Interface `eth0` :** L'interface est active (`state UP`) et porte l'adresse IPv4 statique `10.0.0.6/30` avec le broadcast `10.0.0.7`.
* **Table de routage :** La route par défaut pointe bien vers la passerelle `10.0.0.5` via l'interface `eth0` (`default via 10.0.0.5 dev eth0 proto static metric 100`).
* **Lien direct :** Le réseau `10.0.0.4/30` est correctement associé à `eth0`.

### Preuve de configuration (`ip a` et `ip r`)
![Vérification des adresses IP et routes sur Kali](./ip.png)
