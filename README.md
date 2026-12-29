# ☁️ Architecture Cloud AWS — Plateforme JobTrack Sénégal

**Conception, déploiement sécurisé et gouvernance des données sur Amazon Web Services (AWS) pour une plateforme nationale de gestion et de consultation d'offres d'emploi.**

🎓 *Projet réalisé dans le cadre du module **Stockage des Données dans le Cloud** (Filière Big Data, Cloud & Computing — Dakar Institute of Technology)*  
👥 *Équipe projet : **Oumar Keïta** (Lead Administrator & IAM Lead), **Desmond Batchi**, **Delmich Empoma**, **John Mvoumbi** & **Roukyat Diaby***

👉 **[📄 Consulter le rapport complet d'architecture (PDF)](https://github.com/Ramuo224/Architecture-Cloud-AWS-JobTrack/blob/main/Rapport_cloud_jobTrack_Senegal.pdf)**

---

## 💡 Contexte & Besoin Client

Pour soutenir le lancement de **JobTrack Sénégal**, l'objectif était de concevoir une infrastructure Cloud robuste, hautement disponible et sécurisée (*Security by Design*), capable de gérer quatre flux de données distincts tout en respectant une discipline budgétaire stricte (**Free Tier**) :
1. **Fichiers statiques et documents :** Stockage des CV, logos d'entreprises et descriptions d'offres.
2. **Données métier relationnelles :** Gestion transactionnelle des offres, recruteurs et candidats.
3. **Journalisation haute vélocité :** Suivi en temps réel des interactions utilisateurs (clics, consultations, favoris).
4. **Accélération des lectures :** Mise en cache en mémoire pour soulager la base principale.

---

## 🏗️ Architecture & Réalisation Technique

### 1. Gouvernance des Accès & Sécurité (`AWS IAM`) — *Lead : Oumar Keïta*
* **Principe du moindre privilège (RBAC) :** Création de 5 groupes IAM spécialisés (`Oumar-lead-admin`, `Desmond-reseau`, `Jude-stockage-objet`, `John-base-managees`, `Roukyat-Elasticache`) sans aucune politique attachée directement aux utilisateurs.
* **Sécurisation des comptes :** Zéro utilisation du compte *root* au quotidien et activation obligatoire de l'authentification multifacteur (**MFA**) pour chaque membre.
* **Rôle d'instance (`Desmond-EC2-role`) :** Attribution temporaire des droits `AmazonS3ReadOnlyAccess` au serveur EC2 sans jamais stocker de clés d'accès statiques sur la machine.

### 2. Isolation Réseau & Calcul (`Amazon VPC` & `EC2`)
* **Segmentation réseau (`10.0.0.0/16`) :** Séparation stricte entre un **sous-réseau public** (hébergeant l'instance applicative `t3.micro` Amazon Linux 2023 reliée à une *Internet Gateway*) et des **sous-réseaux privés** totalement isolés d'Internet.
* **Pare-feux virtuels (*Security Groups*) :** Trafic HTTP (port 80) ouvert au public, accès SSH (port 22) restreint uniquement à l'IP de l'administrateur, et ports **3306** (MySQL) et **6379** (Redis) accessibles exclusivement depuis le *Security Group* du serveur EC2.

### 3. Les Quatre Couches de Stockage & Cache
* **Stockage Objet (`Amazon S3`) :** Data Lake structuré en 5 préfixes métiers (`/raw`, `/documents`, `/exports`, `/logos`, `/backups`) avec chiffrement côté serveur (**SSE-S3**), versionnement activé et blocage à 100 % des accès publics (validé par test `AccessDenied`).
* **Base Relationnelle Managée (`Amazon RDS MySQL 8.0`) :** Déployée en zone privée isolée pour garantir l'intégrité transactionnelle (ACID) des offres d'emploi et profils.
* **Base NoSQL Haute Performance (`Amazon DynamoDB`) :** Table *On-Demand* avec clé composite (`userId` + `eventTimestamp`) pour absorber les logs d'activité en temps réel.
* **Cache en Mémoire (`Amazon ElastiCache Redis`) :** Stratégie de mise en cache avec durée de vie (TTL) adaptée (5 à 30 min) et gestion des risques (*Cache Eviction* et *Cache Warming*).

### 4. Extension Big Data & Business Intelligence (Architecture Analytique)
* **Catalogage & Requêtage Serverless :** Indexation automatique des exports S3 via **AWS Glue Crawler** et interrogation SQL directe sans serveur avec **Amazon Athena**.
* **Entrepôt & Restitution BI :** Architecture évolutive vers **Amazon Redshift** et maquette fonctionnelle d'un tableau de bord décisionnel sous **Amazon QuickSight** (analyse géographique par région, répartition sectorielle, tendances de contrats et top 10 des mots-clés recherchés).

---

## 🛠️ Services AWS & Technologies mobilisés

* **Sécurité & Identité :** AWS IAM (Groupes, Rôles, Politiques gérées, MFA)
* **Réseau & Calcul :** Amazon VPC, Subnets Public/Privé, Internet Gateway, Security Groups, Amazon EC2, SSH
* **Bases de données & Stockage :** Amazon S3, Amazon RDS (MySQL), Amazon DynamoDB, Amazon ElastiCache (Redis)
* **Big Data & Analytics :** AWS Glue, Amazon Athena, Amazon Redshift, Amazon QuickSight

---

© 2026 Oumar Keïta & Équipe JobTrack Sénégal — Dakar Institute of Technology (DIT)
