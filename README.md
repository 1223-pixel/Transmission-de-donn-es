# 🌐 Transmission de données et réseaux locaux (TDRL)

Travaux dirigés et travaux pratiques du module **TDRL**.

- **Niveau :** LFI3 (3ᵉ année)
- **Année universitaire :** 2021/2022
- **Enseignante :** Dr. Nedia Badri
- **Établissement :** Faculté des Sciences de Tunis – Département des Sciences de l'Informatique

---

## 🎯 Objectifs du module

À la fin de ce module, l'étudiant(e) sera capable de :

- expliquer le modèle OSI et la pile TCP/IP ;
- calculer un plan d'adressage IPv4 avec des sous-réseaux ;
- comprendre la transmission numérique (codages) et analogique (débit, bande passante, Shannon) ;
- détecter les erreurs au niveau liaison (CRC, Ethernet, HDLC) ;
- construire et configurer un réseau avec Cisco Packet Tracer (routage statique et dynamique).

---

## ✏️ Travaux dirigés (TD)

| N° | TD | Thèmes abordés | Énoncé |
|----|----|----------------|--------|
| 1 | Transmission des données | Modèle OSI (rôle des couches, encapsulation), LAN/MAN/WAN, TCP/IP, classes d'adresses, fragmentation IP, masques de sous-réseau | [PDF](TD/TD1_Transmission_de_donnees.pdf) |
| 2 | Adressage IPv4 | Découpage en sous-réseaux, choix du masque, plages d'adresses, adresses de broadcast | [PDF](TD/TD2_Adressage_IPv4.pdf) |
| 3 | Transmission numérique | Codages en bande de base : NRZ, RZ, NRZI, Manchester, Manchester différentiel, AMI, B8ZS, HDB3 + QCM | [PDF](TD/TD3_Transmission_numerique.pdf) |
| 4 | Transmission analogique | Bande passante, formule de Shannon, rapidité de modulation, débit binaire, valence, échantillonnage | [PDF](TD/TD4_Transmission_analogique.pdf) |
| 5 | Couche liaison de données | Contrôle d'erreurs (CRC), trame Ethernet, acquittements et contrôle de flux, trame HDLC et transparence binaire | [PDF](TD/TD5_Liaison_de_donnees.pdf) |

---

## 🖥️ Travaux pratiques (Cisco Packet Tracer)

| N° | TP | Thèmes abordés | Énoncé |
|----|----|----------------|--------|
| 1 | Introduction à Packet Tracer | Interface du logiciel, types d'équipements et de câbles, premier réseau local (2 PC reliés par un câble croisé), adressage IP, test avec `ping`, commandes `ipconfig`, couleurs des liens | [PDF](TP/TP1_Introduction_Packet_Tracer.pdf) |
| 2 | Routage statique | Concentrateur et commutateur, table de routage, commande `ip route`, réseau à 3 routeurs, tests avec `ping`, `show ip route` et `traceroute`, serveur HTTP | [PDF](TP/TP2_Routage_statique.pdf) |
| 3 | Routage dynamique | Configuration des routeurs (interfaces FastEthernet et Serial), protocole RIP, *clock rate*, test d'envoi de paquets entre réseaux | [PDF](TP/TP3_Routage_dynamique.pdf) |

---

## 📁 Organisation du dépôt


TDRL/
├── README.md
├── TD/
│   ├── TD1_Transmission_de_donnees.pdf
│   ├── TD2_Adressage_IPv4.pdf
│   ├── TD3_Transmission_numerique.pdf
│   ├── TD4_Transmission_analogique.pdf
│   └── TD5_Liaison_de_donnees.pdf
└── TP/
    ├── TP1_Introduction_Packet_Tracer.pdf
    ├── TP2_Routage_statique.pdf
    └── TP3_Routage_dynamique.pdf


---

## 🧭 Ordre conseillé

1. **TD1** (modèle OSI, TCP/IP) puis **TD2** (adressage IPv4)
2. **TP1** : prise en main de Packet Tracer
3. **TD3** et **TD4** : transmission numérique et analogique
4. **TP2** : routage statique
5. **TD5** : couche liaison de données
6. **TP3** : routage dynamique

---

## 📄 Licence et utilisation

Ces supports sont partagés à des fins **pédagogiques**.
Merci de citer l'auteure en cas de réutilisation.
