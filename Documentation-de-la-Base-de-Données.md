# 📘 Documentation de la Base de Données  
Projet : Gestion de Tâches Familiales & Groupes

---

##  Introduction

Cette base de données constitue le **cœur métier** de notre application.  
Elle gère toute la logique de gestion collaborative de tâches dans un contexte de **foyer, colocation, association ou entreprise**.

Elle permet :

-  La gestion des utilisateurs, groupes et rôles  
-  La création, assignation, transfert et suivi de tâches  
-  Les notifications, pings et demandes d’échange  
-  L’intégration calendrier (Google/Apple)  
-  Les connexions QR sur écran commun  
-  L’audit complet des actions  
-  La sécurité des données (RLS, permissions, rôles)

**Objectif :** fournir un backend robuste et sécurisé que le frontend peut interroger simplement via des **fonctions RPC**.

---

## 📂 Table des matières

1. [Structure générale](#-structure-générale)
2. [Utilisateurs & Groupes](#-utilisateurs--groupes)
3. [Tâches & Assignations](#-tâches--assignations)
4. [Transferts & Notifications](#-transferts--notifications)
5. [Préférences & Calendrier](#-préférences--calendrier)
6. [Audit & Historique](#-audit--historique)
7. [Fonctions RPC](#-fonctions-rpc)
8. [Vues disponibles](#-vues-disponibles)
9. [Sécurité & RLS](#-sécurité--rls)
10. [Bonnes pratiques](#-bonnes-pratiques)

---

##  Structure générale

La base de données est composée de :

- **12 tables principales**
- **Fonctions RPC** pour encapsuler la logique métier
- **Vues** pour simplifier les lectures
- **Audit logs** pour la traçabilité
- **RLS & policies** pour la sécurité

---

##  Utilisateurs & Groupes

### `profiles`
Stocke les informations de base d’un utilisateur.

| Champ | Type | Description |
|-------|------|-------------|
| user_id | UUID (PK, FK → auth.users) | ID utilisateur |
| display_name | text | Nom affiché |
| avatar_url | text | URL de l’avatar |
| pin_hash | text | Hash du code PIN pour écran commun |
| locale | text | `fr` ou `en` |
| created_at / updated_at | timestamptz | Dates de création / MAJ |

---

### `groups`
Représente un foyer, une entreprise, etc.

| Champ | Type | Description |
|-------|------|-------------|
| id | UUID PK | ID unique |
| name | text | Nom du groupe |
| type | enum(`family`, `roommates`, `company`, `other`) | Type de groupe |
| shared_calendar_id | text | ID du calendrier Google lié |
| created_at / updated_at | timestamptz | Dates |

---

### `memberships`
Lien entre un utilisateur et un groupe, avec rôle et permissions.

| Champ | Type | Description |
|-------|------|-------------|
| id | UUID PK | ID d’appartenance |
| group_id | UUID FK → groups | Groupe |
| user_id | UUID FK → auth.users | Utilisateur |
| role_name | text | Nom du rôle |
| importance | int (0-100) | Niveau hiérarchique |
| custom_permissions | jsonb | Permissions personnalisées |
| joined_at / left_at | timestamptz | Dates |

---

##  Tâches & Assignations

### `tasks`
Liste de toutes les tâches.

| Champ | Type | Description |
|-------|------|-------------|
| id | UUID PK | ID tâche |
| group_id | UUID FK → groups | Groupe |
| template_id | UUID FK → task_templates (optionnel) | Modèle de tâche |
| title | text | Titre |
| description | text | Description |
| due_at | timestamptz | Échéance |
| required_count | int | Nb de participants requis |
| is_free | boolean | Tâche libre ? |
| status | enum(`open`, `done`, `cancelled`) | Statut |
| created_by | UUID FK → memberships | Créateur |
| created_at / updated_at | timestamptz | Dates |

---

### `task_assignments`
Associe des membres à une tâche.

| Champ | Type | Description |
|-------|------|-------------|
| id | UUID PK | ID |
| task_id | UUID FK → tasks | Tâche |
| membership_id | UUID FK → memberships | Membre |
| assigned_at | timestamptz | Date d’assignation |
| completed_at | timestamptz | Date de complétion |

---

### `task_transfers`
Gère les échanges et dons de tâches.

| Champ | Type | Description |
|-------|------|-------------|
| id | UUID PK | ID transfert |
| group_id | UUID FK → groups | Groupe |
| task_id | UUID FK → tasks | Tâche transférée |
| from_membership_id | UUID FK → memberships | Donneur |
| to_membership_id | UUID FK → memberships | Destinataire |
| return_task_id | UUID (optionnel) | Tâche échangée |
| status | enum(`pending`, `accepted`, `refused`, `cancelled`) | Statut |
| message | text | Message |
| created_at / resolved_at | timestamptz | Dates |
| resolved_by | UUID FK → memberships | Résolveur |

---

##  Transferts & Notifications

### `notifications`
Système de messages internes pour événements importants.

| Champ | Type | Description |
|-------|------|-------------|
| id | UUID PK | ID notification |
| membership_id | UUID FK → memberships | Destinataire |
| type | enum(`task_reminder`, `transfer_request`, `ping`, `task_assigned`) | Type |
| data | jsonb | Données |
| read_at | timestamptz | Date de lecture |
| created_at | timestamptz | Date de création |

---

### `hub_sessions`
Gère les connexions QR pour écran commun.

| Champ | Type | Description |
|-------|------|-------------|
| id | UUID PK | ID session |
| group_id | UUID FK → groups | Groupe |
| membership_id | UUID FK → memberships (nullable) | Membre connecté |
| device_name | text | Nom de l’appareil |
| code | text | Code QR |
| expires_at | timestamptz | Expiration |
| connected_at / disconnected_at | timestamptz | Connexions |
| created_at | timestamptz | Date de création |

---

##  Préférences & Calendrier

### `calendar_connections`
Stocke les connexions OAuth aux agendas externes.

| Champ | Type | Description |
|-------|------|-------------|
| id | UUID PK | ID connexion |
| membership_id | UUID FK → memberships | Membre |
| provider | text | `google` ou `apple` |
| access_token / refresh_token | text | Tokens OAuth |
| expires_at | timestamptz | Expiration |
| scope | text | Permissions |
| created_at / updated_at | timestamptz | Dates |

---

### `member_preferences`
Préférences par membre et par groupe.

| Champ | Type | Description |
|-------|------|-------------|
| id | UUID PK | ID |
| membership_id | UUID FK → memberships | Membre |
| group_id | UUID FK → groups | Groupe |
| work_address / school_address | jsonb | Adresses |
| brief_hour | time | Heure de briefing |
| calendar_visibility | text | `full`, `busy`, `hidden` |
| preferences | jsonb | Autres paramètres |

---

##  Audit & Historique

### `audit_log`
Journal d’audit complet.

| Champ | Type | Description |
|-------|------|-------------|
| id | bigint PK | ID |
| group_id | UUID FK → groups | Groupe |
| actor_membership_id | UUID | Auteur |
| action | text | Action |
| subject_type | text | Type d’objet |
| subject_id | UUID | ID objet |
| metadata | jsonb | Données supplémentaires |
| ip_address | inet | IP |
| user_agent | text | Agent utilisateur |
| created_at | timestamptz | Date |

---

##  Fonctions RPC

| Fonction | Description |
|----------|-------------|
| `create_group_with_defaults` | Crée un groupe et ajoute l’admin |
| `claim_task` | S’assigner une tâche libre |
| `complete_task` | Marquer une tâche comme faite |
| `create_transfer` / `respond_to_transfer` | Gérer les échanges/dons |
| `send_ping` | Envoyer un ping |
| `generate_qr_code` / `scan_qr_code` | Gérer une session QR |
| `duplicate_week` | Copier une semaine |
| `get_today_bundle` | Récupérer toutes les infos du jour |
| `unclaim_task` | Se désister d’une tâche |

---
## Schéma db
<img alt="Untitled diagram-2025-10-15-085023" 
     src="https://github.com/user-attachments/assets/fca97ff6-4a22-430a-a23b-4cf00e30aae5" 
     style="max-width: 100%; height: auto; display: block;" />
---

##  Vues disponibles

| Vue | Description |
|------|------------|
| `v_today_tasks` | Tâches du jour avec assignations |
| `v_pending_transfers` | Transferts en attente |
| `v_active_members` | Membres actifs avec rôles |

---

##  Sécurité & RLS

- RLS activé sur **toutes les tables**  
- Policies personnalisées pour chaque table  
- Accès basé sur les rôles, permissions et appartenance aux groupes  
- Notifications, préférences et logs accessibles uniquement par leurs propriétaires

---

##  Bonnes pratiques

- ⚙️ Toujours utiliser les **fonctions RPC** pour interagir avec la base  
- 📊 Utiliser les **vues** pour l’affichage des listes et dashboards  
- 🔐 Ne jamais contourner les policies RLS côté frontend  
- 📜 Consulter `audit_log` pour le debug et les historiques  
- 🛠️ Créer les tâches récurrentes ou les intégrations externes **hors base** (Edge Functions / Cron)

---

##  Conclusion

Cette base couvre l’intégralité des besoins définis dans les User Stories P0 et P1.  
Elle est **sécurisée, cohérente et extensible**, et constitue une fondation robuste pour l’application.

