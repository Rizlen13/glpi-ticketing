# Lab : préparer GLPI pour le ticketing (entreprise fictive, 42 utilisateurs et 42 ordinateurs)

> Lab réalisé dans le cadre de ma formation **Technicienne informatique de proximité (TIP)**.
> J'ai trouvé un tuto qui m'a aidée à réaliser les étapes, et j'ai utilisé un assistant IA pour comprendre les manipulations et résoudre les blocages.
> Je suis en apprentissage : ce lab montre ce que j'ai fait et compris, pas une maîtrise complète de GLPI.

Suite de mon lab [Installer GLPI 11 sur Windows avec XAMPP](https://github.com/Rizlen13/glpi-xampp-windows).

## Objectif

Rendre un GLPI tout neuf réaliste pour m'entraîner au ticketing : créer une entreprise fictive, **Provence Logistique**, avec ses services, ses salariés et leurs ordinateurs, puis donner les bons profils aux techniciens.

| Élément | Contenu |
|---|---|
| Services (groupes) | Direction, Comptabilité, Ressources humaines, Commercial, Logistique, Informatique |
| Utilisateurs | 42 (26 salariés fictifs + 16 personnes du service Informatique) |
| Ordinateurs | 42 (un par utilisateur) |
| Outil d'import | Plugin **Data Injection** (import de fichiers CSV) |

Les données sont **fictives** : adresses e-mail en `.test` (domaine réservé aux tests) et numéros de téléphone dans les plages réservées à la fiction. Les prénoms du service Informatique sont masqués sur les captures.

**Ordre obligatoire :** groupes → utilisateurs → ordinateurs. Chaque fichier fait référence au précédent : un ordinateur est attribué à un utilisateur, qui appartient à un groupe.

---

## Étape 1 : installer le plugin Data Injection

### 1.1 Enregistrer GLPI sur GLPI Network

Le Marketplace de GLPI demande une clé d'enregistrement gratuite.

- Création d'un compte sur services.glpi-network.com, puis copie de la clé (menu Enregistrement)

![Inscription GLPI Network](captures/01-glpi-network-inscription.png)
![Compte créé](captures/02-glpi-network-compte-cree.png)

- Dans GLPI : **Configuration → Générale**, onglet **GLPI Network**, coller la clé, **Sauvegarder**

![Configuration générale](captures/03-configuration-generale.png)
![Clé enregistrée](captures/04-cle-enregistree.png)
![Clé valide](captures/05-cle-valide.png)

> Le navigateur a proposé d'enregistrer la clé comme mot de passe d'un compte GLPI : j'ai refusé. C'est ce remplissage automatique qui m'avait déjà bloquée à la première connexion (voir le lab précédent).

### 1.2 Installer et activer le plugin

**Configuration → Plugins**, puis l'icône **Marketplace**, onglet **Découvrir**, recherche « Data Injection » : installer, puis activer.

![Page Plugins](captures/06-page-plugins.png)
![Marketplace](captures/07-marketplace-decouvrir.png)
![Plugin installé](captures/08-data-injection-installe.png)
![Plugin activé](captures/09-data-injection-active.png)

### 1.3 Donner les droits au profil Super-Admin

Un plugin activé n'apparaît pas tant que le profil n'a pas les droits dessus : **Administration → Profils → Super-Admin**, onglet **Data Injection**, tout cocher, **Sauvegarder**. Puis **déconnexion et reconnexion**, car GLPI ne recharge les droits qu'à la connexion.

![Liste des profils](captures/10-liste-profils.png)
![Fiche Super-Admin](captures/11-fiche-profil-super-admin.png)
![Droits Data Injection](captures/12-droits-data-injection.png)

Résultat : **Outils → Data Injection** apparaît dans le menu.

![Menu Outils](captures/13-menu-outils-data-injection.png)

---

## Étape 2 : créer les 6 groupes

**Administration → Groupes → +**, un groupe par service. Les noms doivent être **exactement** ceux du fichier CSV, accents compris : l'import les compare lettre par lettre.

![Nouveau groupe](captures/14-nouveau-groupe.png)
![Groupe créé](captures/15-groupe-direction-cree.png)
![Les 6 groupes](captures/16-six-groupes.png)

---

## Étape 3 : importer les 42 utilisateurs

### 3.1 Créer le modèle d'import

**Outils → Data Injection → Modèles → +**

| Réglage | Valeur |
|---|---|
| Type de données à importer | Utilisateur |
| Création des lignes | Oui |
| Mise à jour des lignes | Oui |
| Autoriser la création d'intitulés | Oui |
| Mise à jour des champs existants | Non |

![Modèles](captures/17-modeles-vide.png)
![Modèle créé](captures/18-modele-utilisateurs-cree.png)

### 3.2 Charger le fichier et associer les colonnes

Fichier `utilisateurs_fictifs_glpi_42.csv`, encodage **UTF-8** (pour garder les accents : Léa, Inès, Zoé…).

![Fichier choisi](captures/19-fichier-utilisateurs-choisi.png)

Chaque colonne du fichier est associée à un champ de GLPI. La colonne `login` sert de **champ de liaison** : c'est elle qui permet de reconnaître une personne déjà présente.

| Colonne du CSV | Champ GLPI |
|---|---|
| login | Identifiant (champ de liaison) |
| nom | Nom de famille |
| prenom | Prénom |
| email | E-mails |
| telephone | Téléphone |
| mobile | Téléphone mobile |
| titre | Titre |
| service | Groupe |

![Correspondances vides](captures/20-correspondances-vides.png)
![Correspondances remplies](captures/21-correspondances-remplies.png)

### 3.3 Informations complémentaires et validation

Le profil et l'entité ne sont pas dans le fichier : je les ai ajoutés dans l'onglet **Infos complémentaires** (Profil par défaut, Entité par défaut), puis j'ai validé le modèle.

![Infos complémentaires](captures/22-infos-complementaires.png)
![Modèle validé](captures/23-modele-valide.png)

### 3.4 Lancer l'import

Avant de lancer, j'ai vérifié que **Profil par défaut = Self-Service** et **Entité = Entité racine**. Avec un profil vide, les comptes importés deviennent invisibles dans la liste des utilisateurs.

![Confirmation](captures/24-import-utilisateurs-confirmation.png)
![Import réussi](captures/25-import-utilisateurs-reussi.png)

Résultat : **42 / 42 lignes**, et la liste compte 47 utilisateurs (les 42 importés + les comptes créés par GLPI).

![47 utilisateurs](captures/26-liste-47-utilisateurs.png)

---

## Étape 4 : donner les bons profils au service Informatique

Tout le monde arrive en **Self-Service** : ce profil peut seulement créer et suivre ses propres tickets. Le service Informatique a besoin de traiter les tickets.

**Administration → Entités → Entité racine**, onglet **Utilisateurs** : ajout d'une habilitation pour chaque personne du service, avec **Récursif = Oui**.

| Personnes | Profil |
|---|---|
| 15 techniciens support | Technician |
| Responsable informatique | Supervisor (il traite les tickets et peut aussi suivre et réattribuer ceux de l'équipe) |

![Habilitations](captures/27-entite-racine-utilisateurs.png)

Chaque informaticien garde aussi sa ligne **Self-Service (D)** créée par l'import. Une personne peut avoir plusieurs profils dans GLPI et choisit avec lequel travailler en haut à droite de l'écran.

---

## Étape 5 : importer les 42 ordinateurs

Même méthode, avec un nouveau modèle de type **Ordinateur**. Ici, **Autoriser la création d'intitulés = Oui** est indispensable : c'est ce qui crée automatiquement les types, fabricants, modèles et statuts.

| Colonne du CSV | Champ GLPI |
|---|---|
| nom | Nom (champ de liaison) |
| num_inventaire | Numéro d'inventaire |
| num_serie | Numéro de série |
| type | Type |
| fabricant | Fabricant |
| modele | Modèle |
| statut | Statut |
| utilisateur | Utilisateur |
| groupe | Groupe |

![Correspondances ordinateurs](captures/28-correspondances-ordinateurs.png)
![Import ordinateurs réussi](captures/29-import-ordinateurs-reussi.png)

Résultat : **42 ordinateurs** dans le parc, chacun rattaché à son utilisateur et à son service. Par exemple, PC-COM-02 appartient à Karim Simon, du service Commercial.

![Parc](captures/30-parc-42-ordinateurs.png)
![Fiche PC-COM-02](captures/31-fiche-pc-com-02.png)
![Tableau de bord du parc](captures/32-tableau-de-bord-parc-42.png)

---

## Étape 6 : catégories et premiers tickets (à venir)

- Créer les catégories ITIL (Poste de travail, Impression, Réseau, Logiciels, Comptes et accès, Téléphonie) et leurs sous-catégories
- Un salarié crée un ticket depuis l'interface simplifiée
- Un technicien le prend en charge, ajoute un suivi et une solution
- Le salarié approuve la solution : le ticket passe en **Clos**

---

## Ce que j'ai appris

- Installer un plugin GLPI depuis le Marketplace et gérer ses droits par profil
- Importer des données en masse à partir de fichiers CSV (correspondances, champ de liaison, encodage UTF-8)
- Respecter l'ordre des imports quand les données dépendent les unes des autres
- La différence entre les profils Self-Service, Technician et Supervisor, et la notion d'habilitation récursive
- Vérifier chaque import (nombre de lignes, fiche d'un élément au hasard) plutôt que supposer que tout s'est bien passé
