# 🚀 Automation de Déploiement : Architecture 2-Tiers

[![Ansible](https://img.shields.io/badge/Ansible-2.10+-black.svg?style=flat&logo=ansible)](https://www.ansible.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Ce dépôt contient l'automatisation complète pour le provisionnement et le déploiement d'une infrastructure **Frontend** et **Backend** via des **rôles Ansible**.

## 🏗️ Architecture du Projet

Le projet suit une structure modulaire pour séparer les responsabilités :

* **Frontend** : Serveur Web (Nginx/Apache) servant les assets statiques.
* **Backend** : API/Application et ses dépendances.
* **Gestion des Secrets** : Utilisation d'un fichier `.gitignore` strict pour protéger les données sensibles.

## 📂 Structure des fichiers

```text
.
├── playbook-tp-front.yml    # Playbook principal pour le Frontend
├── roles/                   # Dossier contenant les rôles réutilisables
│   ├── frontend/            # Configuration Nginx & Déploiement Front
│   └── backend/             # Installation & Configuration API
├── inventory.example        # Modèle de fichier d'inventaire
├── .gitignore               # Exclut inventory.demo et troistiersdeploy.sh
└── README.md                # Documentation (vous êtes ici)