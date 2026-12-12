# Choix de l'environnement de virtualisation et des images VM

* **Auteur :** Lokendra (`@Enshield`)
* **Tâche associée :** [#21 — T1.3 Préparation de l'environnement de virtualisation et choix des images VM](https://github.com/vincentdchps/segmented-ids-ips-lab/issues/21)
* **Jalon :** Livrable 1 — Éléments prévisionnels du projet

---


**_Choix de l'hyperviseur_** : VirtualBox car gratuit et open source. Il permet aussi de créer des réseaux internes isolés pour chaque zone.

**_Choix des VMs :_** 
- Routeur Principal / sonde serveur : Debian 13.8.0 netinst + CLI
- Serveur Web : Debian 13.8.0 netinst + CLI
- Poste client : Debian 13.8.0 netinst + bureau Xfce
- Attaquant : Kali en standard (Xfce) en version 2026.3 avec l'image VM prête (+ de confort)

**_Installation_ :** Installation individuelle de chaque VM depuis l'ISO officielle. Ainsi les id des VMs seront uniques (machine-id, MAC, SSH) mais lors de l'importation entre nous, il se peut qu'ils ne le soient plus, alors il faudra les régénérer manuellement.

**Pourquoi Debian 13.8.0 ?**
C'est la version stable et récente avec les derniers correctifs de sécurité.
https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-13.8.0-amd64-netinst.iso

**_netinst_** : Installation Debian via internet pour pouvoir choisir les paquets à installer.
**_CLI_** : En ligne de commande donc sans bureau pour minimiser les paquets, la surface d'attaque et maximiser les performances.

**_Ressources attribuées aux VMs :_** 
 - **Routeur Principal / sonde serveur** : 
     - vCPU : 2
     - RAM : 4 Go
     - Disque : 20 Go
     - Cartes réseau : NAT (accès Internet), EXT, DMZ, LAN
     - Hostname : routeur
- **Serveur Web** : 
     - vCPU : 2
     - RAM : 4 Go
     - Disque : 20Go
     - Cartes réseau : DMZ
     - Hostname : serv-web
- **Poste client** : 
     - vCPU : 2
     - RAM : 2 Go
     - Disque : 20 Go
     - Cartes réseau : LAN
     - Hostname : client01
- **Attaquant** : 
     - vCPU : 2
     - RAM : 4 Go
     - Disque : 30 Go
     - Cartes réseau : EXT
     - Hostname : kali

**PC hôte recommandé** : 4 cœurs / 8 threads ou plus et 16 Go de RAM
