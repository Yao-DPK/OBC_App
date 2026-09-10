# 🏀 OBC – Plateforme de gestion de centre sportif

> **Une plateforme SaaS complète pour la gestion d'un centre sportif de 200+ licenciés** – inscriptions, événements, paiements et gestion multi-rôles.

---

## 🎯 Comment ça marche

OBC digitalise l'intégralité de la gestion administrative et sportive d'un centre de basket. La plateforme remplace les processus manuels et papier par un système **centralisé, automatisé et en temps réel**.

### Le problème

Avant OBC, le centre sportif gérait **200+ licenciés** avec :
- ❌ Des formulaires d'inscription papier
- ❌ Des fichiers Excel dispersés
- ❌ Un suivi manuel des paiements
- ❌ Des documents perdus et des données manquantes
- ❌ Aucune visibilité en temps réel pour les administrateurs

### La solution

OBC propose une **plateforme unique** où :
- 🟢 Les **membres** s'inscrivent en ligne en 3 étapes
- 🟢 Les **parents** suivent les inscriptions et paiements de leurs enfants
- 🟢 Les **entraîneurs** gèrent les équipes et les événements
- 🟢 Les **administrateurs** valident les inscriptions, génèrent les documents et suivent les paiements en temps réel

### Objectifs clés

| Objectif | Description |
|----------|-------------|
| **Centraliser** | Toutes les données des membres en un seul endroit sécurisé |
| **Automatiser** | Le processus d'inscription de bout en bout |
| **Suivre** | Les paiements, documents et événements en temps réel |
| **Sécuriser** | Les données avec authentification JWT et contrôle des accès par rôle |
| **Évoluer** | Gérer 200+ membres avec une capacité d'extension |

### Aperçu du workflow

```
┌─────────────────────────────────────────────────────────────────┐
│                   PARCOURS D'INSCRIPTION MEMBRE                 │
└─────────────────────────────────────────────────────────────────┘

  [1] Pré-inscription   →   [2] Validation    →   [3] Paiement
      (Formulaire           (Revue admin)         
       en ligne)
          │                        │                     │
          ▼                        ▼                     ▼
     Le membre crée          L'admin valide        Le membre paie
     son compte et           les documents         en ligne, reçoit
     remplit ses             et approuve           confirmation
     informations

  [4] Attestation        →   [5] Membre actif
      (PDF généré)             (Accès complet)
          │                        │
          ▼                        ▼
     L'admin génère          Le membre accède
     l'attestation           à son dashboard,
     d'inscription           aux événements
                             et paiements
```


---

## ✨ Fonctionnalités

### 🌐 Landing page

Une page publique présentant le centre sportif, ses activités et le processus d'inscription.

![Landing page](.github/assets/landing.png)

---

### 🔐 Authentification

Les utilisateurs peuvent choisir entre :
- **S'inscrire** (nouveau membre)
- **Se connecter** (membre existant)
- **Mot de passe oublié** (réinitialisation)

![Page d'authentification](.github/assets/auth.png)

---

### 📝 Inscription (processus en 3 étapes)

Un parcours guidé en 3 étapes pour les nouveaux membres.

#### Étape 1 – Informations personnelles
Le membre renseigne ses informations (nom, date de naissance, contact, adresse). Ainsi que les informations de ses garants

![Inscription étape 1](.github/assets/obc_registration-step-1.png)

#### Étape 3 – Signature
Le membre choisit le garant qui signe son attestation et fournit une version scannée du document d'attestation fourni et signée

![Inscription étape 2](.github/assets/obc_registration-step-2.png)


#### Étape 3 – Dépôt de documents
Le membre téléverse les documents requis (pièce d'identité, certificat médical, photo).

![Inscription étape 3](.github/assets/obc_registration-step-3.png)


---

### 📊 Dashboards par rôle

Chaque rôle dispose d'un dashboard dédié avec des vues et permissions adaptées.

#### 🛡️ Dashboard Admin
Accès complet aux membres, inscriptions, paiements et documents.

![Dashboard Admin](.github/assets/obc_admin1.png)

#### 👨‍👩‍👧 Dashboard Parent
Les parents suivent les inscriptions, paiements et participations aux événements de leurs enfants.

![Dashboard Parent](.github/assets/obc_parent.png)

#### 🏀 Dashboard Joueur
Les joueurs consultent leur profil, équipe, événements et statut de paiement.

![Dashboard Joueur](.github/assets/obc_player.png)

---

### 🗂️ Gestion des inscriptions (Admin)

Les administrateurs gèrent toutes les inscriptions dans une interface centralisée :
- Filtrage par statut (en attente, validé, rejeté)
- Validation ou rejet des inscriptions
- Génération des attestations (PDF)
- Suivi des paiements

![Gestion des inscriptions](.github/assets/obc_admin_registration.png)

---

### 💳 Gestion des paiements

- Gestion des abonnements
- Historique des paiements
- Alertes de retard
- Reçus automatiques

![Gestion des paiements](.github/assets/obc_admin_payments.png)

---



## 🛠️ Technologies

### Frontend

| Technologie | Usage |
|-------------|-------|
| **React 18** | Bibliothèque UI |
| **Next.js 14** | Framework React (App Router) |
| **TypeScript** | Typage statique |
| **Tailwind CSS** | Styling |
| **Shadcn/ui** | Composants UI |
| **Zustand** | Gestion d'état |
| **Framer Motion** | Animations |

### Backend

| Technologie | Usage |
|------------|-------|
| **Node.js** | Runtime |
| **NestJS** | Framework backend |
| **TypeScript** | Typage statique |
| **PostgreSQL** | Base de données principale |
| **Drizzle ORM** | ORM type-safe |
| **JWT + bcrypt** | Authentification |

### DevOps & Cloud

| Technologie | Usage |
|------------|-------|
| **Docker** | Conteneurisation |
| **Kubernetes** | Orchestration (EKS/GKE/AKS) |
| **Terraform** | Infrastructure as Code |
| **AWS / GCP / Azure** | Déploiement multi-cloud |
| **GitHub Actions** | Pipelines CI/CD |

### Monitoring & Messaging

| Technologie | Usage |
|------------|-------|
| **Prometheus** | Collecte de métriques |
| **Grafana** | Dashboards & alerting |
| **RabbitMQ** | Messagerie asynchrone |
| **MongoDB** | Logs & analytics |

---

## 🔗 Liens

| Ressource | Lien |
|-----------|------|
| 🌐 **App en ligne** | [https://app.olympicbasket.com](https://app.olympicbasket.com) |

---

## 👤 Auteur

**Yao KONAN**  
*Software Engineer Full-Stack TypeScript (React/Node) & IA*

- 🌐 Portfolio : [yaokonan.vercel.app](https://yaokonan.vercel.app/)
- 💼 LinkedIn : [linkedin.com/in/yaokonan](https://www.linkedin.com/in/yaokonan/)
- 🐙 GitHub : [github.com/Yao-DPK](https://github.com/Yao-DPK/)
- 📧 Email : [yao.konan2709@gmail.com](mailto:yao.konan2709@gmail.com)

---

## 📄 Licence

Ce projet est sous licence **MIT** – voir le fichier [LICENSE](LICENSE) pour plus de détails.

---

## 🙏 Remerciements

- La communauté **NestJS** pour ce framework exceptionnel
- L'équipe **Next.js** pour l'App Router
- **Drizzle** pour l'ORM type-safe
- Tous les contributeurs et testeurs

---

<div align="center">

**⭐ Si vous trouvez ce projet utile, n'hésitez pas à lui donner une étoile ! ⭐**

Fait avec ❤️ par [Yao KONAN](https://github.com/yaokonan)

</div>


