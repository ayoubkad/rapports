# Revue finale — Phase 1 (lecture seule)

Rapport : `rapport_définitif/` (69 pages, `out/main.pdf`).
Code de référence : `/Users/ayoubkaddioui/IdeaProjects/Helpdesk` (lecture seule).
Compilation actuelle : 0 erreur, 0 référence indéfinie, 0 citation indéfinie, 1 boîte trop large, 10 boîtes trop lâches.
Aucun fichier du rapport ni du code Helpdesk n'a été modifié pour produire cette revue.
Aucune valeur secrète (mot de passe, secret JWT, identifiant de base) n'est reproduite ici.

---

## 1. Synthèse

| Critère | Note | Commentaire |
|---|---|---|
| Langue | **7/10** | Français académique tenu au « nous », peu de fautes d'accord. Le rapport est dégradé par un encadré `[À COMPLÉTER]` visible page 11, par le verbe « chiffrer » appliqué à BCrypt, et par des formules creuses en conclusion. |
| Exactitude technique | **6/10** | Versions, statuts, OTP, JWT HS512, pièces jointes et la plupart des endpoints sont justes, et le chapitre 5 dit vrai sur plusieurs bugs réels. L'inventaire « 79 tests / 10 classes » est faux (111 tests, 11 classes). Le drapeau super-administrateur, `V5`, `DELETE /api/users/{id}` et `GET /api/auth/me` sont absents du modèle décrit. |
| Structure | **6,5/10** | Ordre contexte → besoins → conception → réalisation → tests → bilan respecté, avec introduction et conclusion aux chapitres 1 à 5. La contribution du chef de projet n'apparaît nulle part. La conclusion générale répète le chapitre 6 sans les résultats ni les limites. |
| Présentation | **6,5/10** | Légendes, `\label` et `\ref` sont systématiques, bibliographie entièrement citée. Manquent la liste des abréviations et des dates de consultation. Le diagramme de cas d'utilisation est peu lisible, deux pages sont presque vides, et une capture montre une catégorie « teste Nouvelle catégorie » plus une colonne « Urgente » vide. |

### Les 5 corrections les plus importantes

1. **Retirer l'encadré `[À COMPLÉTER]`** (`Chapitre1.tex:13`) et le remplacer par les dates, le lieu et une présentation réelle d'Ahdigital Automation (AdoptAI). Cet encadré est imprimé dans le PDF.
2. **Recalculer l'inventaire de tests** : 11 classes, **111** méthodes `@Test` actives (104 isolées Mockito/MockMvc + 7 `@SpringBootTest`), et non « 10 classes / 79 tests ». Corriger aussi la conclusion du chapitre 5 et le chapitre 6.
3. **Mettre le modèle de données et les droits au niveau du code** : colonne `is_system_admin`, script `V5`, `GET /api/auth/me`, `DELETE /api/users/{id}`, règles du super-administrateur. Mettre à jour le texte, la matrice, le diagramme de classes et la capture Supabase.
4. **Corriger les formulations techniques fausses ou trop fortes** : BCrypt hache, il ne chiffre pas ; l'architecture n'est pas en HTTPS ; l'aperçu navigateur couvre images et PDF, pas le « texte » ; les `PUT` de statut et d'assignation ne vérifient pas l'appartenance du ticket.
5. **Rendre le rapport défendable** : section de répartition des tâches (sans inventer les rôles), liste des abréviations, conclusion générale concrète, allègement des 12 diagrammes de séquence, et nettoyage de la figure des graphiques.

### Ce qui a été vérifié et qui est exact

À ne pas « corriger » par réflexe :

- Spring Boot **3.2.5**, Java **17**, Lombok **1.18.36**, JJWT **0.11.5**, `spring-dotenv` **4.0.0** (`pom.xml`).
- Front déclaré : React `^19.2.8`, React Router `^7.18.2`, Vite `^8.2.0`, Axios `^1.19.0`, Tailwind CSS `^3.4.3`, Recharts `^3.10.1`, Lucide `^1.28.0`. Ce sont des plages semver, pas des versions verrouillées. L'écriture « 19.2.8 » reste acceptable si l'on précise « version déclarée ».
- Sept contrôleurs : `Auth`, `Ticket`, `Categorie`, `Commentaire`, `Attachement`, `User`, `Admin`.
- Statuts `NOUVEAU`, `EN_COURS`, `RESOLU`, `CLOTURE`. Priorité Java : `BASSE`, `MOYENNE`, `HAUTE` seulement.
- OTP : 6 chiffres (`SecureRandom`), hash BCrypt, expiration 10 minutes, renvoi bloqué 60 secondes (HTTP 429), JWT émis dès la vérification.
- JWT : HS512, sujet = e-mail, émission, expiration 24 h (`86400000` ms). Le filtre recharge l'utilisateur et répond 403 si `actif = false`.
- Fichiers : 5 Mo, extensions `png`, `jpg`, `jpeg`, `pdf`, `docx`, contrôle MIME, anti *path traversal*, métadonnées en base, binaire sous `./uploads/tickets/`.
- `ddl-auto: update`. Pas de Flyway ni de Liquibase dans `pom.xml`. `DataInitializer` crée bien 3 rôles, 4 comptes, 4 catégories et 5 tickets (les tickets seulement si la table est vide).
- Les limites déjà écrites au chapitre 5 sont **vraies** : désalignement `AdminStatistics` / `AdminMetricsDTO`, `datePublication` absente de `CommentaireDTO` (l'interface affiche donc « Non défini »), `priority`, `keyword` et `category` non lus dans `AdminTickets.jsx`, `URGENTE` présente dans le front et dans `V4` mais pas dans l'énumération, `createurId` en paramètre, `GET /api/tickets/**` sans contrôle d'appartenance, garde technicien commentée dans `CommentaireService`, exceptions SMTP avalées, `RuntimeException` générique mappée en HTTP 404, valeurs de repli dans `application.yaml`.
- Collection Postman : 7 requêtes, conformément au tableau.
- Les 4 `@Test` commentés de `TicketServiceTest` et `TicketControllerTest` sont bien exclus du décompte actif.
- Aucun test Vitest, Jest ou Playwright dans `package.json`. `oxlint` est bien le script `lint`.
- L'intitulé « Helpdesk Intelligent » est réel (`Login.jsx`) et le rapport a raison de dire qu'il n'y a pas de moteur d'IA.
- WebSocket, mot de passe oublié et journal d'audit sont bien absents : les perspectives ne les présentent pas comme réalisées.
- Toutes les figures et tous les tableaux ont une légende, un `\label`, et un `\ref` avant leur apparition. Les 14 entrées bibliographiques sont citées. Aucun `\todo` autre que celui du chapitre 1. Aucun listing de code trop long.

---

## 2. Tableau des constats

| # | Sévérité | Fichier:ligne | Texte actuel | Problème | Correction proposée |
|---|---|---|---|---|---|
| 1 | CRITIQUE | `Chapitres/Chapitre1.tex:13` | `\todo{Préciser les dates exactes et la durée du stage (ex. du JJ/MM/2026 au JJ/MM/2026)...}` | La commande imprime un encadré jaune **[À COMPLÉTER]** dans le PDF (page 11), avec des dates fictives « JJ/MM/2026 ». Inacceptable dans une version rendue. | Supprimer `\todo{...}`. Le remplacer par 4 à 6 lignes factuelles : dates réelles, lieu, activité d'Ahdigital Automation. Ne pas inventer ces faits : les fournir avant la phase 2. |
| 2 | CRITIQUE | `Chapitres/Chapitre5.tex:21` ; rappel `:165` ; `Chapitres/Chapitre6.tex:21` | « 10 classes de tests JUnit 5 totalisant **79 méthodes `@Test` actives** (dont 72 tests isolés […] et 7 tests d'intégration) » | Décompte périmé. Le dépôt contient **11** classes et **111** `@Test` actifs. Les 7 `@SpringBootTest` restent exacts (6 + 1). Les tests isolés sont donc **104**, pas 72. L'écart est de +32, concentré sur le super-administrateur. | Remplacer par : « 11 classes, 111 méthodes `@Test` actives (104 tests isolés Mockito/MockMvc, 7 tests `@SpringBootTest`) ». Mettre à jour la conclusion du chapitre 5 et le chapitre 6. Détail des lignes du tableau : voir le correctif sous ce tableau. |
| 3 | MAJEUR | `Chapitres/Chapitre5.tex:35-49` (lignes du tableau) | `AuthServiceTest` 13 ; `AuthControllerTest` 7 ; `UserServiceTest` 7 ; `UserControllerTest` 5. `DataInitializerTest` absent. | Comptes réels : `AuthServiceTest` **17**, `AuthControllerTest` **8** (ajout de `GET /api/auth/me`), `UserServiceTest` **26** (règles du super-administrateur), `UserControllerTest` **10** (403, 409, DELETE 204/403, `isSystemAdmin`). `DataInitializerTest` : **3** tests Mockito. Les autres lignes du tableau (15, 14, 10, 6, 1, 1, Postman 7, et les 4 tests commentés) sont exactes. | Remplacer uniquement ces cinq cellules et ajouter la ligne `DataInitializerTest`. Ne pas réécrire les lignes déjà justes. |
| 4 | MAJEUR | `Chapitres/Chapitre3.tex:186` | « scripts SQL (`helpdesk-backend/database/migrations/V1__...` à `V4__...`) » | Chemin faux. Emplacement réel : `helpdesk-backend/src/main/resources/database/migrations/`. Il existe **`V5__system_admin_flag.sql`**, qui ajoute `is_system_admin`. | « `helpdesk-backend/src/main/resources/database/migrations/`, de `V1` à `V5` ». Dire que `V5` ajoute le drapeau de super-administrateur. Le récit de migration MySQL vers PostgreSQL est, lui, étayé par `migration_mysql_to_postgresql.md`. |
| 5 | MAJEUR | `Chapitres/Chapitre3.tex:201` | « `app_users` : […] `nom`, `prenom`, `email`, mot de passe haché, `telephone`, `actif`, `role_id`, champs de vérification » | Il manque `date_creation` (pourtant visible sur la figure Supabase et dans l'entité) et **`is_system_admin`** (entité `User`, défaut `false`). Le diagramme de classes (`classeD1.puml`, `Images/class-diagram.png`) omet aussi `isSystemAdmin`. La figure `supabase.png` ne montre pas cette colonne : elle est en retard sur `V5`. | Ajouter les deux colonnes dans le texte. Régénérer le diagramme de classes et la capture du schéma après ajout de la colonne. Tant que la capture n'est pas refaite, écrire en légende qu'elle précède `V5`. |
| 6 | MAJEUR | `Chapitres/Chapitre4.tex:167` et `Chapitres/Chapitre2.tex:155` | « Les comptes administrateurs sont épinglés […] et protégés contre la modification directe » ; matrice : « Gérer les utilisateurs : Oui » pour l'administrateur, sans autre ligne. | Trop large. Le code distingue un **super-administrateur** (`isSystemAdmin`) : lui seul peut promouvoir, rétrograder, désactiver ou supprimer un autre administrateur ; son propre compte ne peut être ni rétrogradé, ni désactivé, ni supprimé ; personne ne peut modifier son propre rôle, se désactiver ou se supprimer ; le dernier administrateur actif est protégé (HTTP 409). L'interface épingle le super-administrateur, pas « tous les administrateurs ». `DELETE /api/users/{id}` et `GET /api/auth/me` ne sont décrits nulle part. | Remplacer la phrase par la règle réelle (super-administrateur / administrateur ordinaire). Ajouter à la matrice : consultation de son profil (`GET /api/auth/me`), suppression d'un compte (réservée, avec les interdictions ci-dessus). Citer les codes 403 et 409. |
| 7 | MAJEUR | `Chapitres/Chapitre5.tex:155-156` | Les limites citent `createurId` et l'absence de contrôle sur `GET /api/tickets/**`. | Incomplet, alors que le chapitre se présente comme un audit. `PUT /api/tickets/{id}/assigner`, `/statut`, `/cloturer` et `/rouvrir` ne vérifient pas que le technicien est affecté au ticket : le rôle suffit. `assignerTechnicien` n'exige pas que `techId` soit un compte `TECHNICIEN`. Il n'y a pas de machine à états : `changerStatut` accepte n'importe quelle valeur de l'énumération. L'interface, elle, passe bien en lecture seule sur l'onglet « Autres techniciens » (`TechnicianDashboard.jsx`). | Ajouter trois puces : pas de contrôle d'appartenance sur les écritures de ticket ; pas de vérification du rôle de la cible d'assignation ; pas de transitions interdites. Préciser que la lecture seule est une barrière d'interface. |
| 8 | MAJEUR | `Chapitres/Chapitre4.tex:28` | « chiffre le mot de passe via `BCryptPasswordEncoder` » | BCrypt ne chiffre pas : il produit une empreinte irréversible. Le chapitre 3 dit correctement « hachés » et « hachage ». | « hache le mot de passe avec `BCryptPasswordEncoder` ». |
| 9 | MAJEUR | `Chapitres/Chapitre5.tex:15` | « contrôle du chiffrement » | Les tests contrôlent le hachage BCrypt, la signature JWT et les codes HTTP, pas un chiffrement des données. Aucun TLS n'est configuré dans l'application. | « contrôle du hachage des mots de passe, de la signature JWT et des permissions par rôle ». |
| 10 | MAJEUR | `Chapitres/Chapitre3.tex:119` | flèche « Interface Web / HTTPS » | Le code sert le front en HTTP local (ports 5173, 3000, 5174) et l'API sur le port **8081**, sans terminaison TLS. | « Interface web / HTTP (environnement de développement) ». Réserver HTTPS à une perspective de déploiement. |
| 11 | MAJEUR | `Chapitres/Chapitre4.tex:115` | « aperçu sécurisé dans le navigateur (images, PDF, texte via Blob authentifié) » | L'aperçu gère les images et les PDF. La branche « texte » ne vise que `text/*`, `.txt`, `.log`, `.json`, formats refusés à l'envoi. Un DOCX autorisé tombe sur « prévisualisation non prise en charge ». | « aperçu des images et des PDF ; les fichiers DOCX sont téléchargeables sans aperçu ». |
| 12 | MAJEUR | `Chapitres/Chapitre4.tex:91` et figure `ui-charts-prio-cat.png` (`Chapitre4.tex:149-151`) | « *Matériel*, *Logiciel*, *Réseau & Connexion*, *Accès & Comptes*, **etc.** » ; légende des graphiques sans commentaire. | Les quatre noms sont exactement ceux de `DataInitializer`. Le « etc. » est faux pour le jeu initial. La capture affiche en plus une catégorie « teste Nouvelle catégorie » et une colonne **Urgente** à zéro, ce qui contredit l'énumération et fait peu sérieux dans un chapitre de réalisation. | Retirer « etc. ». Soit refaire la capture avec les quatre catégories et sans colonne Urgente, soit déplacer cette figure au chapitre 5 comme preuve de l'anomalie `URGENTE`, avec une phrase qui le dit. |
| 13 | MAJEUR | `Chapitres/Chapitre5.tex:82-103` | Tableau T01–T10, colonne Statut : toutes les lignes sont « Réussi ». | Le même chapitre démontre ensuite des défauts visibles : date de commentaire « Non défini », indicateurs d'administration faux, lien `?priority=URGENTE` ignoré. Un lecteur du tableau conclut que tout fonctionne. | Ajouter T11–T13 en statut « Échec » ou « Partiel » (horodatage des commentaires, KPI `AdminStatistics`, filtres d'URL), ou écrire avant le tableau que ces scénarios ne couvrent que le chemin nominal et renvoient aux limites de la section suivante. |
| 14 | MAJEUR | Ensemble du rapport (page de garde `main.tex:138-145`, chapitres 1 et 6) | Quatre auteurs, voix exclusivement « nous ». Aucune répartition. | La contribution du chef de projet (conception, répartition, endpoints, schéma) n'est ni visible ni distinguée. Un commentaire de code attribue les graphiques à une coéquipière, mais cela ne suffit pas à établir la répartition. | Ajouter une sous-section « Répartition des tâches » au chapitre 1, sous forme de tableau à faire valider par les auteurs. Ne pas la remplir avec des rôles devinés. Voir la liste « À vérifier ». |
| 15 | MAJEUR | `main.tex:120` et `tkhrbi9at/Resume.tex:3` | Couverture : « RAPPORT DE CONCEPTION ET DÉVELOPPEMENT ». Résumé : « projet réalisé durant le stage ». | Le document ne se présente pas comme un rapport de stage sur la couverture, alors que le corps parle d'un stage. À aligner sur le modèle de la FST. | Si le modèle de la faculté l'exige : « Rapport de stage » en titre de couverture, et garder le titre applicatif en sous-titre. À confirmer avant modification. |
| 16 | MAJEUR | `main.tex` (aucun glossaire) ; première occurrence `Chapitres/Chapitre1.tex:47` | « code OTP » sans développement. Pas de liste des abréviations. JWT est développé plus loin, SPA l'est au chapitre 2, KPI au chapitre 1. | OTP, API, REST, DTO, RBAC, MIME, SMTP, JPA, JPQL, CSV, UUID, CI/CD restent dispersés. Un rapport d'ingénieur attend une nomenclature. | Créer `tkhrbi9at/Abreviations.tex`, l'insérer après les listes de figures et de tableaux, et développer OTP à la première occurrence : « mot de passe à usage unique (OTP) ». |
| 17 | MAJEUR | `tkhrbi9at/Conclusion_generale.tex:1-14` et `Chapitres/Chapitre6.tex` (pas de `\section{Conclusion}`) | La conclusion générale reprend la pile technique et « particulièrement enrichissante », sans les 111 tests, l'OTP, ni les limites. Le chapitre 6 n'a pas de conclusion, contrairement aux chapitres 1 à 5. | Double finale. La dernière page qu'un jury lit est la plus vague. Incohérent avec le chapitre 5, qui est pourtant honnête. | Réécrire la conclusion générale en une page : problème, ce qui est livré, ce qui est vérifié, ce qui reste ouvert (sécurité, `URGENTE`, KPI, stockage local). Ajouter au chapitre 6 une transition de 5 lignes vers cette conclusion, sans recopier les perspectives. |
| 18 | MAJEUR | `Chapitres/Chapitre3.tex:219-410` | Douze diagrammes de séquence, chacun précédé d'une liste qui répète la figure. | Le chapitre 3 porte le rapport à lui seul. Les scénarios utiles sont l'authentification, la création, l'assignation ou le statut, et un flux de pièce jointe ou les métriques. Les huit autres répètent le texte. | Garder 4 diagrammes dans le corps. Déplacer les 8 autres en annexe, ou les supprimer si l'annexe n'est pas demandée. Ne pas garder à la fois la liste numérotée complète et la figure. |
| 19 | MAJEUR | `Chapitres/Chapitre2.tex:65-69`, `diagrams_fixed/usecaseD.puml`, `Images/usecase-diagram.png` | Figure 2.1, page PDF 20 presque uniquement occupée par le diagramme. | L'administrateur est rejeté en bas, les traits d'`<<include>>` traversent toute la figure. Plusieurs cas (commentaire, recherche, note interne, lecture seule) n'incluent pas le contrôle JWT, contrairement aux autres. La suppression de compte et le super-administrateur n'y figurent pas. | Regénérer : administrateur à droite, demandeur à gauche, technicien au centre. Relier les cas authentifiés au cas JWT, ou retirer les `<<include>>` incohérents. Ajouter « Supprimer un compte » seulement après validation du point 6. |
| 20 | MAJEUR | PDF pages 46 et 65 (flottants `[H]`) | Page 46 : uniquement la phrase sur « Helpdesk Intelligent ». Page 65 : uniquement la dernière phrase du chapitre 5. | Veuves produites par des figures `[H]` trop hautes. Le journal ne signale pas ces pages, mais l'extraction du PDF les montre presque vides. | Après la figure de connexion, garder la précision « Helpdesk Intelligent » sur la même page (`\vspace` réduit, ou figure en `0.72\textwidth`). En fin de chapitre 5, rattacher la phrase de transition au paragraphe précédent pour qu'elle ne tombe pas seule. |
| 21 | MINEUR | `Chapitres/Chapitre3.tex:186` | « cinq tickets exemples si la base est vide » | « Tickets exemples » ne s'accorde pas. La condition ne porte, dans le code, que sur les tickets. Rôles, comptes et catégories sont créés dès qu'ils manquent, même si des tickets existent déjà. | « cinq tickets d'exemple, uniquement lorsque la table `tickets` est vide. Les rôles, les comptes et les catégories sont créés s'ils sont absents. » |
| 22 | MINEUR | `Chapitres/Chapitre3.tex:186` (omission) | Le texte dit la migration faite et le pilote PostgreSQL utilisé. | `pom.xml` déclare encore `mysql-connector-j` (commentaire « Driver MySQL »). Le rapport ne le dit pas. | Ajouter : « le pilote MySQL reste déclaré dans `pom.xml` et devra être retiré avant une mise en production ». |
| 23 | MINEUR | `Chapitres/Chapitre5.tex:159` | « `application.yaml` conserve des valeurs de repli » pour la base et la clé JWT. | Affirmation exacte, mais incomplète : `JwtUtils` répète aussi un secret par défaut dans `@Value`. `show-sql` vaut vrai par défaut. Ne pas citer les valeurs. | Étendre la puce : repli également dans `JwtUtils`, et journalisation SQL activée par défaut. Ajouter en perspective que ces secrets doivent être révoqués s'ils ont été commités. |
| 24 | MINEUR | `Chapitres/Chapitre3.tex:402` | « calcule `totalTickets`, `ticketsResolus`, `ticketsEnCours` et `tauxResolution` » | Exact, mais le taux n'est pas « résolus / total ». Le service compte `RESOLU` + `CLOTURE`, puis arrondit à deux décimales. `ticketsResolus` ne compte que `RESOLU`. | Préciser la formule en une proposition, pour éviter une question de soutenance. |
| 25 | MINEUR | `Chapitres/Chapitre4.tex:64` | « filtrage multi-critères (par mot-clé avec *debounce*…) » | Le délai réel est 300 ms (`useDebounce`). Le front accepte aussi un statut `EN_ATTENTE` absent de `StatutTicket`. L'alerte technicien compte `HAUTE` ou `URGENTE`, pas seulement une priorité « urgente ». | « recherche différée de 300 ms ». Mentionner `EN_ATTENTE` à côté de `URGENTE` dans les anomalies du chapitre 5. |
| 26 | MINEUR | `Chapitres/Chapitre3.tex:178` | Liste des pages incluant `AdminSettings` au même rang que la gestion des utilisateurs. | La page existe, mais elle affiche le profil et une liste statique de privilèges. Elle ne persiste aucun paramètre. | « `AdminSettings`, page de profil en lecture seule, sans réglage enregistré ». |
| 27 | MINEUR | `Chapitres/Chapitre3.tex:34` | « `spring-dotenv` 4.0.0 […] lecture de `.env` » | La dépendance est dans `pom.xml`. Aucun import Java ne l'utilise : le chargement, s'il a lieu, est implicite. | « dépendance déclarée pour charger un fichier `.env` ; aucun appel explicite dans le code ». |
| 28 | MINEUR | `Chapitres/Chapitre2.tex:139` | « Créer un ticket : Oui / -- (interface) / -- (interface) » | La cellule est obscure. `POST /api/tickets` n'a pas de `@PreAuthorize` : tout compte authentifié peut créer un ticket par l'API. Seule l'interface le réserve au demandeur. | « Oui en interface. Technicien et administrateur : non en interface ; l'API ne restreint pas le rôle. » |
| 29 | MINEUR | `Chapitres/Chapitre4.tex:33-53` | L'énumération parle d'abord d'inscription, puis de vérification, puis de connexion. La première figure affichée est la connexion. | L'ordre de lecture ne suit pas le scénario. | Ordre des figures : inscription, vérification, connexion. La phrase sur « Helpdesk Intelligent » reste sous la figure de connexion. |
| 30 | MINEUR | `Chapitres/Chapitre5.tex:113` | `\includegraphics[width=0.48\textwidth]{cnxinvalid.png}` | Les autres captures sont entre 0,75 et 0,9. Celle-ci reprend tout l'écran de connexion, donc le message d'erreur devient petit. Le pied marketing (« Tournés vers l'avenir ») n'apporte rien au test. | Recadrer sur le message « Mot de passe incorrect ! », ou passer à `0.72\textwidth`. |
| 31 | MINEUR | `Chapitres/Chapitre4.tex:156` et noms de fichiers | `dahsboardadmin.png`, `registre.png`, `listeticket.png`, `creeticket.png` | Fautes de nommage invisibles dans le PDF, mais gênantes à la maintenance. | Renommer en `dashboard-admin.png`, `register.png`, `liste-tickets.png`, `creation-ticket.png` et mettre les `\includegraphics` à jour. À ne faire qu'avec les sauvegardes prévues en phase 2. |
| 32 | MINEUR | `Images/` (fichiers non référencés) | Présents sur le disque, absents du `.tex`. | `usecaseD.png`, `classeD1.png`, `sequencD2.png` à `sequencD13.png`, `cnxvalid.png`, `administrateur.png`, `Untitled.png`, `Gemini_Generated_Image_mpzk6mmpzk6mmpzk.jpg`, dossier `_old_backup/`. Ils n'entrent pas dans le PDF. L'image Gemini n'a pas sa place dans un dossier de rendu. | Ne pas les supprimer dans la phase 2 sans accord. Les sortir du dossier livré, ou les laisser dans `_old_backup` s'ils servent d'historique. |
| 33 | MINEUR | Journal `out/main.log` | 10 underfull, 1 overfull (4,76 pt). | `Chapitre3.tex` lignes 179, 204, 271, 299 (underfull) et 339 (overfull) : URL et identifiants en `\nolinkurl` / `\texttt`. `Chapitre4.tex:22`. `Chapitre5.tex:149-151` (badness jusqu'à 3838). `Chapitre6.tex:37`. | Couper les phrases les plus longues (surtout chapitre 5, lignes 149-150) en deux. Ne pas élargir la marge pour cela. |
| 34 | MINEUR | `tkhrbi9at/Bibliographie.tex:1-46` | Quatorze références web, toutes citées, sans date de consultation. | Une webographie de rapport de stage indique en général « consulté le … ». Les URL Spring 3.2.5 sont cohérentes avec la version utilisée. | Ajouter une date de consultation unique, réelle, sur chaque entrée. Ne pas inventer une date : utiliser le jour où les pages ont été ouvertes. |
| 35 | MINEUR | `tkhrbi9at/Conclusion_generale.tex:1` | `\chapter*{Conclusion Générale}` | En français, seul le premier mot du titre prend une majuscule. | « Conclusion générale ». Aligner l'entrée de table des matières. |
| 36 | MINEUR | `Chapitres/Chapitre1.tex:102` ; `Chapitre4.tex:14` ; `Chapitre4.tex:115` ; `Chapitre6.tex:34` | « au fil de l'eau » ; « stylage » ; « Blob » ; « RBAC / Ownership » | Registre un peu relâché, ou anglicisme là où le rapport a déjà le terme français (« mise en forme », « appartenance »). | « au fur et à mesure » ; « mise en forme » ; « objet binaire » ; « contrôle d'accès selon le rôle et contrôle d'appartenance ». |
| 37 | MINEUR | `tkhrbi9at/Remerciements.tex:10` et `:16` | « Nous tenons également » puis « Nous exprimons également » ; « collègues d'équipe ». | Répétition de « également ». Remercier « nos collègues d'équipe » est ambigu : les quatre signataires sont l'équipe. | Varier le second adverbe. Remplacer par « aux personnes qui ont travaillé avec nous sur ce projet » seulement si le remerciement vise d'autres personnes que les auteurs. Sinon, supprimer la phrase. |
| 38 | MINEUR | `Chapitres/Chapitre1.tex:15-17` | Paragraphe sur « la transformation numérique des entreprises ». | Développement générique, sans fait propre à AdoptAI ni au stage. | Réduire à deux phrases, puis enchaîner sur l'absence de suivi centralisé. Le compléter seulement avec des éléments réels sur l'entreprise (point 1). |
| 39 | MINEUR | `Chapitres/Chapitre2.tex:12` et `:32` ; `:44` | « Les besoins fonctionnels décrivent les services… » ; « Les besoins non fonctionnels définissent les contraintes… » ; « temps de réponse fluides ». | Définitions de cours, puis un objectif de performance sans mesure. | Supprimer les deux phrases de définition. Remplacer « fluides » par « le filtrage et les indicateurs s'appuient sur des requêtes groupées ; aucun temps de réponse n'a été mesuré ». |
| 40 | MINEUR | `Chapitres/Chapitre4.tex:12-18` | Nouvelle liste React 19.2.8, Vite 8.2.0, Spring Boot 3.2.5, etc. | Répète le tableau 3.1, à quelques outils près (IDE, Postman). | « L'environnement reprend la pile du tableau 3.1. S'y ajoutent Visual Studio Code, IntelliJ IDEA et Postman. » |
| 41 | MINEUR | `tkhrbi9at/Conclusion_generale.tex:12` | « particulièrement enrichissante, aussi bien sur le plan technique que professionnel » | Formule d'attente, sans résultat. | La supprimer au profit d'un acquis précis : conception d'une API sécurisée par rôles, schéma PostgreSQL, revues de fusion Git. |
| 42 | MINEUR | Captures `ui-login.png`, `verificationemail.png`, `admin-users.png` | Compte `admin@helpdesk.com`, code OTP saisi, téléphones `060000000x`, un e-mail flouté sur une ligne et pas sur les autres. | Les comptes semence du dépôt sont acceptables s'ils sont présentés comme tels. Le floutage partiel suggère qu'au moins une adresse a été jugée personnelle. Le code OTP affiché est sans doute périmé (validité 10 minutes) mais n'a pas à figurer. | Légender « jeu de démonstration ». Flouter toute adresse qui n'est pas un compte semence, ou refaire la capture avec les seuls comptes du `DataInitializer`. Effacer le code OTP de la capture de vérification. |
| 43 | MINEUR | `main.tex:22` | `\usepackage{hyperref}` chargé avant TikZ, `tabularx`, `booktabs`. | Aucun avertissement à la compilation actuelle. L'usage recommandé est de charger `hyperref` en dernier. | Déplacer `\hypersetup` et `hyperref` juste avant `\begin{document}`, puis recompiler. Ne le faire que si la phase 2 touche `main.tex`. |
| 44 | MINEUR | `main.tex:170-179` | Table des matières, puis figures, tableaux, puis remerciements, résumé, abstract. | Beaucoup de modèles FST placent les remerciements et le résumé avant la table des matières. Ici les liminaires sont dans la table, ce qui est cohérent, mais peut diverger du modèle local. | Ne pas déplacer sans le modèle de la faculté. Noté en « À vérifier ». |

### Correctif chiffré du tableau 5.1 (constat 3)

À reporter seulement dans les cellules fausses :

| Suite | Tests actifs dans le code | Écart avec le rapport |
|---|---|---|
| `TicketServiceTest` | 15 (+ 2 commentés) | 0 |
| `FileStorageServiceTest` | 14 | 0 |
| `AuthServiceTest` | 17 | +4 (exposition `isSystemAdmin`, `getCurrentUser`) |
| `TicketControllerTest` | 10 (+ 2 commentés) | 0 |
| `AuthControllerTest` | 8 | +1 (`GET /api/auth/me`) |
| `UserServiceTest` | 26 | +19 (règles du super-administrateur, suppression, dernier administrateur) |
| `UserControllerSecurityTest` | 6, intégration | 0 |
| `UserControllerTest` | 10 | +5 (403, 409, DELETE, `isSystemAdmin`) |
| `CommentaireServiceTest` | 1 | 0 |
| `HelpdeskBackendApplicationTests` | 1, intégration | 0 |
| `DataInitializerTest` | 3, Mockito | ligne absente |
| **Total** | **111** dont **7** `@SpringBootTest` | le rapport dit 79 |

Périmètre à écrire pour `UserServiceTest` : « liste, collision d'e-mail, rôle invalide, et règles du super-administrateur (promotion, rétrogradation, désactivation, suppression, auto-modification, dernier administrateur) ».

---

## 3. À supprimer ou à raccourcir

| Emplacement | Action | Justification |
|---|---|---|
| `Chapitre1.tex:13` | Supprimer l'encadré, pas le sujet | C'est un placeholder, pas un contenu. Le remplacer par des faits (constat 1). |
| `Chapitre1.tex:15-17` | Raccourcir à 4 lignes | Généralités sur la transformation numérique, sans donnée du stage. |
| `Chapitre2.tex:12` et `:32` | Supprimer les deux phrases de définition | Le jury sait ce qu'est un besoin fonctionnel. Garder la liste BF01–BF14, qui est spécifique. |
| `Chapitre2.tex:63` | Raccourcir à 3 lignes | Le paragraphe répète le diagramme de cas d'utilisation qui suit. Garder les scénarios 2.5, ils apportent les préconditions. |
| `Chapitre3.tex:219-410` | Garder 4 séquences dans le corps ; déplacer ou supprimer les 8 autres | Chaque séquence est racontée deux fois (liste puis figure). Huit flux secondaires (consultation, recherche, commentaires, catégories, liste et téléchargement et suppression de pièces jointes) suffisent en annexe. Conserver authentification, création, assignation ou statut, métriques. |
| `Chapitre4.tex:12-18` | Remplacer par un renvoi au tableau 3.1 | La pile est déjà donnée avec les versions. Ne garder que les IDE et Postman. |
| `Chapitre4.tex:40` | Garder, ne pas rallonger | La mise au point sur « Helpdesk Intelligent » est utile et exacte. La placer sous la figure, pas sur une page seule. |
| `Chapitre5.tex:120-142` | Fusionner avec le tableau T01–T10 | Le second tableau (« cycle de vie ») répète T05, T06 et T08. Une ligne « réouverture » et une ligne « commentaire refusé si clôturé » suffisent dans le premier tableau. |
| `Chapitre6.tex:9-28` | Raccourcir le bilan d'un tiers | Il répète les objectifs du chapitre 1 et la pile du chapitre 3. Garder l'évaluation « atteints / réserves » et les perspectives, qui sont les seules parties nouvelles. |
| `Conclusion_generale.tex` | Réécrire en une page, ne pas supprimer le chapitre | En l'état, elle double le chapitre 6 et retire les limites. Elle doit devenir le seul texte de clôture lu par le jury. |
| `Remerciements.tex:16` | Supprimer ou recibler | Remercier « nos collègues d'équipe » alors que les auteurs sont l'équipe. |
| Images non référencées et `_old_backup/` | Hors du dossier livré | Aucun effet sur le PDF. L'image générée Gemini ne doit pas accompagner le rendu. |
| Aucun listing de code | Ne rien ajouter de long | Il n'y a pas de dump à déplacer en annexe. Un extrait de 8 lignes maximum (`@PreAuthorize` ou la règle du super-administrateur) serait utile ; au-delà, non. |

---

## 4. Améliorations de présentation

1. **Liste des abréviations**, après la liste des tableaux : OTP, JWT, API, REST, DTO, RBAC, MIME, SMTP, JPA, JPQL, SQL, CSV, UUID, CI/CD, SPA, KPI, BCrypt, HS512. Développer chaque sigle à la première occurrence dans le corps.
2. **Matrice des droits déjà présente** : la garder, elle vaut mieux qu'un paragraphe. La compléter avec les lignes super-administrateur, suppression de compte et `GET /api/auth/me` (constat 6). Remplacer « -- (interface) » par une formulation lisible (constat 28).
3. **Tableau des endpoints en annexe**, pas dans le chapitre 3. Le rapport n'annonce pas de total ; le code en expose 28 : authentification 5, utilisateurs 4, tickets 9, catégories 3, commentaires 2, pièces jointes 4, métriques 1. Un tableau éviterait de les disperser dans douze séquences.
4. **Diagramme de cas d'utilisation** : le regénérer (constat 19). Largeur actuelle `0.72\textwidth` sur une page quasi vide : après régénération, viser `0.92\textwidth` et une figure qui ne chasse pas tout le texte.
5. **Diagramme de classes et schéma Supabase** : ajouter `isSystemAdmin` / `is_system_admin`, sinon la légende doit dire que la figure est antérieure à `V5`.
6. **Captures** : largeurs aujourd'hui mêlées (`0.48`, `0.75`, `0.82`, `0.85`, `0.88`, `0.9`). Uniformiser les écrans applicatifs à `0.85\textwidth` et les diagrammes de séquence à `0.92\textwidth`. Recadrer `cnxinvalid.png`. Remplacer `ui-charts-prio-cat.png` ou la commenter. Vérifier le floutage (constat 42).
7. **Pages creuses** : page 46 et page 65. Cause : option `[H]`. Pour ces deux endroits, préférer que le texte explicatif tienne avec la figure.
8. **Boîtes LaTeX** : couper la phrase des lignes 149-150 du chapitre 5 (badness 3838). C'est le seul défaut vraiment visible ; l'overfull de 4,76 pt au chapitre 3 est mineur.
9. **Nomenclature des titres** : « Conclusion générale », pas « Conclusion Générale ». Les titres de sections sont déjà en phrase, c'est bien ; ne pas les passer en capitales.
10. **Webographie** : ajouter « consulté le … » avec une date réelle.
11. **Pas de code source long.** Si un extrait est ajouté, le limiter à la signature de `DELETE /api/users/{id}` ou à l'annotation `@PreAuthorize`, en `listings`, avec une légende.
12. **`hyperref` en fin de préambule** seulement si `main.tex` est déjà ouvert pour le glossaire. Recompiler ensuite : le PDF doit rester à 0 erreur et ne pas gagner d'avertissement de référence.

---

## 5. À vérifier par l'auteur

Ces points ne sont pas tranchés par le code ni par le rapport. Ne pas les rédiger tant qu'ils ne sont pas confirmés.

1. **Dates, durée, lieu et activités d'Ahdigital Automation (AdoptAI).** Absents, remplacés par l'encadré du chapitre 1. Le nom légal « Ahdigital Automation » opérant sous « AdoptAI » est cohérent dans tout le rapport, mais non recoupé avec un document d'entreprise.
2. **Nature du document exigée par la FST** : rapport de stage individuel, ou rapport de projet collectif. La couverture porte quatre noms et le texte dit « nous ». Le titre de couverture ne dit pas « rapport de stage ».
3. **Répartition réelle des tâches.** Le rapport ne la donne pas. Ne pas la déduire des commentaires du code. À faire confirmer par les quatre auteurs, puis l'écrire dans un tableau : conception, répartition, API, schéma, interfaces, tests.
4. **Graphie officielle des encadrants.** « M. IDDOUCH EL Mehdi » et « M. Ouedraogo Brice » sont stables entre la couverture et les remerciements, avec des capitales incohérentes. Les conserver telles quelles si ce sont les formes utilisées par les intéressés.
5. **Modèle de mise en page de la faculté** : ordre remerciements / résumé / table des matières, présence obligatoire d'une liste d'abréviations, d'annexes, de dates de consultation.
6. **La capture `admin-users.png` contient-elle un compte réel ?** Une adresse est floutée, les autres non. Les adresses `@helpdesk.com` et les numéros `060000000x` correspondent au jeu semence ; les noms affichés ne correspondent pas tous à `DataInitializer` (qui prévoit « Tech Support », « User Test », « Ayoub tech », « Admin System »). Confirmer qu'aucun compte personnel ne reste lisible.
7. **Faut-il laisser la colonne « Urgente » et la catégorie « teste Nouvelle catégorie »** comme preuve de bug, ou refaire une capture propre pour le chapitre 4 ?
8. **Date de consultation des quatorze liens** de la webographie.
9. **Secrets de repli.** Le rapport a raison : `application.yaml` contient des valeurs par défaut pour la base et le secret JWT, et `JwtUtils` en contient une autre. Elles ne sont pas recopiées dans cette revue. Confirmer qu'elles ont été révoquées si le dépôt a été partagé. Ne pas les faire apparaître dans le rapport.
10. **`spring-dotenv` charge-t-il vraiment un `.env` au démarrage ?** La dépendance est déclarée, sans appel visible.
11. **Les 111 tests passent-ils aujourd'hui ?** Ils ont été comptés dans les sources. Ils n'ont pas été exécutés pendant cette revue (`mvn test` non lancé, phase 1 en lecture seule). Le rapport ne doit pas écrire « 111 tests réussis » sans une exécution.

---

## 6. Journal de compilation (état avant toute correction)

- Commande déjà reflétée par `out/main.log` : `latexmk -pdf`, 69 pages, 8 267 530 octets.
- Erreurs : 0. Références non définies : 0. Citations non définies : 0. Labels dupliqués : 0.
- Overfull : `Chapitre3.tex:339-341`, 4,76 pt.
- Underfull : dix, dont le plus grave est `Chapitre5.tex:149-150` (badness 3838 puis 2478).
- La phase 2 devra recompiler et comparer ce journal. Objectif : 0 erreur, et pas de nouvel avertissement de référence. Les underfull résiduels sur des URL longues peuvent rester s'ils sont signalés.

Phase 1 terminée. Aucune modification du rapport n'a été appliquée. En attente de la liste des constats à corriger.
