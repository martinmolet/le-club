# Modèle de données · Le Club

Version 0.1 · à valider. Tiré du prototype (artefact c45f780c), puis normalisé pour Supabase (Postgres).

Légende : **V0** = version fine à tester avec 2-3 clubs. **P3** = phase 3 (vie du club). **P6** = après lancement. On crée seulement les tables V0 pour l'instant, mais elles sont pensées pour accueillir la suite sans tout refaire.

---

## 1. Personnes et comptes

### `accounts` · V0
Le compte de connexion. Un par adresse e-mail, quel que soit le nombre de clubs.
| Champ | Type | Note |
|---|---|---|
| id | uuid | = `auth.users.id` de Supabase |
| email | text | unique |
| created_at | timestamptz | |

### `persons` · V0
Le « profil Le Club » : saisi une fois, partagé avec tous les clubs. Un compte gère son propre profil et ceux de ses enfants.
| Champ | Type | Note |
|---|---|---|
| id | uuid | |
| account_id | uuid → accounts | compte qui gère ce profil |
| kind | enum `adult` / `child` | |
| first_name, last_name | text | obligatoires |
| birth_date | date | obligatoire pour un enfant |
| phone | text | adulte seulement (l'enfant utilise celui du responsable) |
| photo_path | text | fichier dans le stockage |

Dans le prototype, ces infos étaient recopiées dans chaque club. Ici elles sont stockées une seule fois : changer son téléphone le change partout.

---

## 2. Club

### `clubs` · V0
| Champ | Type | Note |
|---|---|---|
| id | uuid | |
| name | text | |
| slug | text | unique, pour `leclub.app/rejoindre/<slug>` |
| invite_code | text | unique, ex. `BF19-2026` |
| city | text | |
| structure_type | enum `asso` / `private` | |
| size_range | enum | moins de 50 / 50-150 / 150-300 / 300+ |
| color_name, color_light, color_dark | text | couleur du club, deux versions |
| logo_path, banner_path | text | |
| manual_validation | bool | valider chaque demande à la main |
| pending_sees_planning | bool | « voir le planning » avant validation |
| rsvp_enabled | bool | P6, false par défaut |
| created_at | timestamptz | |

### `club_staff` · V0
L'équipe du club. Une ligne par personne et par club.
| Champ | Type | Note |
|---|---|---|
| id | uuid | |
| club_id | uuid → clubs | |
| account_id | uuid → accounts | vide tant que l'invitation n'est pas acceptée |
| invited_email | text | |
| role | enum `owner` / `admin` / `coach` | un seul `owner` par club |
| title | text | fonction affichée : Président, Trésorière… |
| status | enum `invited` / `active` | |

### `disciplines` · V0 · `levels` · V0 · `venues` · V0
| Table | Champs |
|---|---|
| disciplines | id, club_id, name, position |
| levels | id, club_id, name, position |
| venues | id, club_id, name, address |

---

## 3. Adhésion

### `memberships` · V0
Le lien entre un profil et un club. Une personne peut avoir une adhésion dans plusieurs clubs.
| Champ | Type | Note |
|---|---|---|
| id | uuid | |
| club_id | uuid → clubs | |
| person_id | uuid → persons | unique avec club_id |
| status | enum `pending` / `active` / `refused` / `left` | |
| level_id | uuid → levels | attribué par le coach |
| paid | bool | cotisation réglée, visible owner/admin seulement |
| rules_accepted_at, privacy_accepted_at | timestamptz | consentements, signés par le responsable pour un enfant |
| image_consent | bool | droit à l'image |
| source | enum `app` / `import` | |
| joined_at, decided_at | timestamptz | |
| decided_by | uuid → club_staff | qui a validé ou refusé |

`membership_disciplines` · V0 : membership_id, discipline_id.

### `form_questions` · V0 · `form_answers` · V0
Le formulaire d'inscription que chaque club compose.
| Table | Champs |
|---|---|
| form_questions | id, club_id, label, help, type (texte court, texte long, date, nombre, oui/non, choix unique, choix multiples, fichier), options text[], required, position, **is_health** |
| form_answers | membership_id, question_id, value jsonb, file_path |

`is_health` marque les questions de santé (certificat, allergies, traitement…). Le prototype les repérait par mots-clés : ici le club coche la case, et ces réponses ne sont lisibles que par owner et admin.

---

## 4. Planning

### `courses` · V0
Cours réguliers et événements ponctuels dans la même table.
| Champ | Type | Note |
|---|---|---|
| id | uuid | |
| club_id | uuid → clubs | |
| name | text | |
| discipline_id | uuid → disciplines | vide = toutes disciplines |
| color | text | vide = couleur de la discipline |
| weekdays | smallint[] | cours régulier (1 = lundi) |
| date | date | événement ponctuel (sinon vide) |
| start_time | time | |
| duration_min | int | |
| venue_id | uuid → venues | |
| place_name, place_address | text | lieu ponctuel non enregistré dans les lieux du club |
| coach_id | uuid → club_staff | vide = à attribuer |
| signup_required, max_places | bool, int | P3 |

`course_levels` · V0 : course_id, level_id (aucune ligne = tous niveaux).

### `course_exceptions` · V0
Une séance précise d'un cours régulier : course_id, date, kind (`cancelled` affichée « annulée » / `removed` retirée du planning).

### `event_registrations` · P3 · `rsvps` · P6 · `attendance` · P6
Inscriptions aux événements, réponses « Je viens », présences. Toutes portent sur une séance : course_id + date + membership_id.

---

## 5. Discussion

### `channel_categories` · P3 · `channels` · V0 · `channel_permissions` · V0 · `messages` · V0
Pour la V0, chaque club a un seul salon, #annonces, où seul le staff publie. Les tables sont déjà celles de la discussion complète pour ne rien migrer en phase 3.
| Table | Champs |
|---|---|
| channels | id, club_id, category_id, name, topic, type (`announce` / `text`), position |
| channel_permissions | channel_id, target, can_view, can_write, can_react |
| messages | id, channel_id, author_staff_id ou author_person_id, posted_by_account_id, body, mentions uuid[], created_at, deleted_at |

`target` reprend les groupes du prototype : tous les membres, en attente, parents, coachs, une discipline, un niveau, un rôle.
`reactions` · P3 : message_id, reactor, emoji.

---

## 6. Rôles adhérents et saison · P3
| Table | Champs |
|---|---|
| member_roles | id, club_id, name, description, position |
| member_role_levels | role_id, level_id (rôle attribué automatiquement par niveau) |
| member_role_assignments | role_id, membership_id |
| seasons | id, club_id, name, starts_on, ends_on, requires_payment, pauses_access, status |
| season_documents | season_id, question_id (documents à refournir) |
| season_paused_roles | season_id, role_id |
| renewals | season_id, membership_id, state (`todo` / `sent` / `validated`) |

---

## 7. Règles d'accès (côté serveur, testées)
- Un compte ne voit que les clubs où il a une adhésion ou une place dans l'équipe.
- Un responsable voit et modifie les profils de ses enfants, pas ceux des autres.
- Coach : planning, niveaux, salons. Pas de `paid`, pas de réponses `is_health`, pas de validation des demandes.
- Admin et owner : tout le club. Seul l'owner gère l'abonnement et supprime le club.
- Adhérent en attente : voit ce que le club ouvre aux « en attente » (planning si activé, salons réglés pour), n'écrit nulle part.
- Fichiers : bucket privé, certificats lisibles par owner, admin et le responsable du profil uniquement.
- Hébergement Supabase en Europe.

---

## Questions à trancher
1. **Niveau** : le prototype donne un seul niveau par adhérent pour tout le club. Dans un club multi-disciplines comme BFA, quelqu'un peut être confirmé en boxe thaï et débutant en grappling. Un niveau par club, ou un niveau par discipline ?
2. **Cotisation** : on garde un simple « réglé / pas réglé », ou il faut un montant et une date ?
3. **Nom du staff** : je propose de reprendre le prénom et le nom du compte (saisis une fois), et de garder seulement la fonction propre à chaque club. D'accord ?
4. **Import CSV des adhérents** : dans la V0 ou plus tard ?
