# mini-soc-detection-pipeline

🚧 **En voie de construction**

SOC de laboratoire : détection d'intrusions réseau (Suricata, Zeek) et hôte (Wazuh),
centralisation dans Splunk, tableaux de bord Grafana, attaques simulées depuis Kali Linux.

Projet du module Cybersécurité, 3 INFO, ENICarthage, 2026/2027.
Cahier des charges : [docs/Cahier_des_charges_Projet_SOC_3INFO.pdf](docs/Cahier_des_charges_Projet_SOC_3INFO.pdf)

## Architecture
- Réseau surveillé : 192.168.10.0/24 (Kali, serveur cible)
- Réseau de gestion SOC : 192.168.20.0/24 (sonde, Splunk, Grafana)

## Avancement
- [x] Réseau virtuel et isolement de Kali
- [x] Suricata (4 règles locales)
- [x] Zeek (journaux JSON, script personnalisé)
- [ ] Splunk
- [ ] Wazuh
- [ ] Grafana
- [ ] Scénarios d'attaque S1 à S5

## Répartition du travail
(à compléter)
