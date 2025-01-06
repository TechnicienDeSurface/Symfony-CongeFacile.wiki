Liste des fonctionnalités

Base de donnée
    	Back-end : 
	  - Création des Entity * 
	  - Création des clés étrangères * 
	  - Création des DataFixtures *
	  - Création des routes * 
	  - Création des différents dossiers dans public (ico/img/css/js)* 
	  - Télécharger l’ensemble des images/icônes * 
Gestion des erreurs*
Front-end :
  - 403 : Design de la page d’erreur *
  - 404 : Page d’erreur avec lien de redirection au menu principal. *
Back-end :
  - 403 : Page d’erreur avec lien de redirection au menu principal.*
  - Gestion des erreurs des formulaires*
  - Gestion des contraintes SQL/Modélisation*


Non connecté
	Front-end :
  - Page de connexion *
  - Mot de passe oublié
  - Slide bar non connecté
Back-end :
- Connexion fonctionnelle
- Mot de passe oublié avec envoi fonctionnelle
- Visuel de la slide bar en fonction de qui est connecté fonctionnelle 

Connecté en collaborateur (employé)
	Front-end :
	 - Slide bar côté “employé”
  - Page accueil
  - Page nouvelle demande
  - Page historique des demandes 
 => Détails d’une demande côté collaborateur
  - Page mes informations
  - Page mes préférences * Facultatif
Back-end :
  - Slide bar côté “employé” fonctionnelle avec visuelle et rôle connecté
  - Page nouvelle demande avec la soumission fonctionnelle
		=> Nombre de jours demandés calculés automatiquement en fonction de la date de          début et de fin renseignée. Seulement jours ouvrés. 
		=> Statut en cour/accepté ou refusé pour les demandes.
  - Filtre historique des demandes ordre croissant et décroissant fonctionnelle
  - Pagination par 10 demandes maximum par page
  - Détails historique des demandes fonctionnelle
  - Affichage champs pré-rempli de ces informations + impossibilité de modifier les informations pour le collaborateur
  - Réinitialisation du mot de passe + 3 champs obligatoires fonctionnelle
  - Doit correspondre entre nouveau mot de passe et confirmation du mot de passe fonctionnelle.
  - Ajouter contrainte sécurité sur le mot de passe : (ex. 1 caractère spécial, 10 caractères minimum, 1 majuscule, 1 minuscule, 1 chiffre) * Facultatif
  - Pouvoir refuser ou accepter ces préférences fonctionnelles * Facultatif
  - Si l’utilisateur coche alerte congé, alors rappelé par mail 7 jours avant le congé * Facultatif
  - Déconnexion (redirection avec route) fonctionnelle




Connecté en manager (chef)
	Front-end :
	  - Slide bar côté “manager”
	  - Page demande en attente
	  	 => Détails d’une demande côté “manager”
	  - Historique des demandes côté “manager”
	  - Page mon équipe
 	  	=> Page ajouter un collaborateur
	  - Page statistiques * Facultatif
	  - Page mes informations côté “manager”
	  - Page mes préférences côté “manager” * Facultatif


	Back-end :
	  - Slide bar côté “manager” fonctionnelle avec visuelle et rôle connecté

	  - Demandes en attentes :
	  	=> Nombre de demandes en attente dans la slide bar fonctionnelle
	  	=>  Filtre des demandes en attente, ordre croissant et décroissant fonctionnelle
	  	=> Pagination par 10 éléments par page maximum fonctionnelle
	  - Détails des demandes :
	  	=> Accéder aux informations détails des demandes fonctionnelles
	  	=> Pouvoir refuser ou valider les demandes fonctionnelle
	  	=> Pouvoir saisir et envoyer un commentaire fonctionnelle
		=> Affichage de la page en fonction des réponses valider ou refuser fonctionnelle
	  - Historique des demandes :
	  	=> Filtre historique des demandes ordre croissant et décroissant fonctionnelle
	  	=> Liste des demandes avec 10 éléments par page maximum fonctionnelle
	  	=>  Pouvoir accéder au détails des demandes fonctionnelle
	  - Mon équipe :
   	  	=> Filtre mon équipe ordre croissant et décroissant fonctionnelle
	  	=> Pouvoir ajouter un collaborateur fonctionnelle
=> Liste de l’équipe(collaborateur lié au manager)) avec 10 éléments par page  maximum fonctionnelle
	  	=> Pouvoir mettre à jour un collaborateur fonctionnelle
	 	=> Pouvoir supprimer un collaborateur fonctionnelle
	  	=> Champs pré-rempli de ces collaborateurs lorsqu’on clique sur détails fonctionnelle
		=> Ajouter contrainte sécurité sur le mot de passe : (ex. 1 caractère spécial, 10  caractères minimum, 1 majuscule, 1 minuscule, 1 chiffre) * Facultatif
	  Module statistiques :
  	=> Module statistique graphique : Type de demande de l’année * facultative 
	  	=> Module statistique graphique : Pourcentage d’acceptation sur l’année * facultative
	  - Mes informations “Manager”:
	 	=> Lecture seule (non modifiable) pour les informations
	  	=> Pouvoir réinitialiser son mot de passe dans ces informations fonctionnelle
Mes préférences “Manager” :
	  	=> Pouvoir accepter ou refuser ces préférences et les enregistrer fonctionnelle * facultative
	  	=> Pouvoir être alerté si nouvelle demande de congé * Facultatif

Administration Connecté en manager (chef)
	Front-end :
	  - Page Administration : Types de demandes
		=> Page Administration : Détails Types de demandes
		=> Page Administration : Ajouter Types de demandes
	  - Page Administration : Directions/services
		=> Page Administration : Détails Directions/services
		=> Page Administration : Ajouter Directions/services
	  - Page Administration : Managers
		=> Page Administration : Détails Managers
		=> Page Administration : Ajouter Managers
  - Page Administration : Postes
	=> Page Administration : Détails Postes
=> Page Administration : Ajouter Postes
Back-end :
  - Page Administration : Type de demandes
  	=> Champs pré-rempli Types de demandes fonctionnelle 
  	=> Pouvoir Mettre à jour des Types de demandes fonctionnelle
  	=> Pouvoir Supprimer des Types de demandes fonctionnelle
 	=> Pouvoir Ajouter des Types de demandes fonctionnelle
	=> Type de demandes avec 10 éléments par page maximum fonctionnelle.
	=> Le nom de la type de demande doit être unique (identifiant) fonctionnelle
	=> On ne peut pas supprimer un type de demande s’il est associé
=> Pouvoir filtrer les Type de demandes fonctionnelle

 - Page Administration : Directions/services
  	=> Champs pré-rempli Directions/services fonctionnelle 
  	=> Pouvoir Mettre à jour des Directions/services fonctionnelle
 	=> Pouvoir Supprimer des Directions/services fonctionnelle
  	=> Pouvoir Ajouter des Directions/services fonctionnelle
=> Directions/services avec 10 éléments par page maximum fonctionnelle.
=> Le nom de la Directions/services doit être unique (identifiant) fonctionnelle
=> On ne peut pas supprimer un Directions/services s’il est associé
=> Pouvoir filtrer les Directions/services fonctionnelle




 - Page Administration : Managers
  	=> Champs pré-rempli Managers fonctionnelle 
  	=> Pouvoir Mettre à jour des Managers fonctionnelle
  	=> Pouvoir Ajouter des Managers  fonctionnelle
	=> Managers avec 10 éléments par page maximum fonctionnelle.
	=> Le nom d’un Managers doit être unique (identifiant) fonctionnelle
=> On ne peut pas supprimer un Managers  s’il est associé fonctionnelle
=> Pouvoir filtrer les Managers fonctionnelle

 - Page Administration : Postes
  	 => Champs pré-rempli Postes fonctionnelle 
 	 => Pouvoir Mettre à jour des Postes fonctionnelle
 	 =>  Pouvoir Supprimer des Postes fonctionnelle
 	 =>  Pouvoir Ajouter des Postes fonctionnelle
	 => Postes avec 10 éléments par page maximum fonctionnelle.
 => Le nom d’un Postes doit être unique (identifiant) fonctionnelle
 => On ne peut pas supprimer un Postes s’il est associé fonctionnelle
 => Pouvoir filtrer les Postes fonctionnelle

  - Déconnexion (redirection avec route) fonctionnelle
