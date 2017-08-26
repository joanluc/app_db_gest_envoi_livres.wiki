# Welcome to the app_db_gest_envoi_livres wiki!

## Création d'un livre	
1. le titre s'affiche directement dans le champ correspondant de l'interface (la partie SP des fiches ou tu parles d’un autre champ?)	
2. Une ligne consacrée aux envois de SP du titre apparaît dans toutes les fiches structures et contact.	
### le titre s'affiche automatiquement dans la partie SP des fiches avec toutes les informations nécessaires (SP, destinataire, date)
1. Le SP du destinataire  s'affiche directement dans le champ correspondant de l'interface (le contact s'affiche automatiquement selon la fiche attribuée au SP) 	
2. Une liste d’envoi du livre se crée automatiquement dans la table « envoi »	
3. Les fiche cochée « envoi systématique : all»	apparait directement dans la liste d’envoi du livre	
4. fiche cochée « envoi systématique » par genre apparait directement dans la liste d’envoi du livre pour un genre identique	
** liste d’envoi du titre comportant tous les destinataires et leurs adresses (à la création, seulement les systématiques normalement)**
## Gestion des envois	
### une fiche est cochée pour l'envoi d'un livre	
           1	la case SP d’un titre est cochée sans date d’envoi	
           2	l'envoi est enregistré à l'adresse de la fiche ? (préciser la signification) 	
	   3		La structure ou personne rejoint directement la liste d’envoi du titre	liste d’envoi du titre comportant tous les destinataires et leurs adresses
	   4		La structure ou personne est automatiquement notée comme « destinataire » de l’envoi dans ses fiches associées	
	   5		ça note automatiquement l'envoi sur les fiches associées pour éviter les doublons 	
           un seul envoi pour toutes les fiches associées
	   1		La structure ou personne est automatiquement notée comme « destinataire » de l’envoi dans ses fiches associées	
	   2		L’adresse notée sur la liste d’envoi est celle de la fiche cochée 	
	   je coche la fiche "lib. A" qui est associée avec "contact A" qui est lui-même associé avec "blog A"	
           1		seule "lib. A" apparait dans la liste d'envois	
	   2		 sur la fiche de "contact A" le livre soit noté envoyé à "lib. A". 	
	   3		 sur la fiche de "blog A" le livre soit noté envoyé à "lib. A". 	
	   Date d’envoi remplie	
               1	boucle	pour tous les autres titres en SP cochés	
	       2		le livre à envoyer est intégré dans la liste d’envoi des titres seuls	
	       3		fin de la liste des titres en SP cochés	le livre est intégré dans la liste d’envoi des titres seuls pour tous les SP cochés
	  Date d’envoi non remplie	
               1	boucle	pour 	
	       2	condition	au moins un autre titre en SP coché	
	       3	condition	tous les livres dont la case SP est cochée 	
	       4	et	 le champ d’envoi vide sont intégrés dans la liste des envois groupés	
               titre du livre et destinataire affichés, SP coché, date saisie ou « UNKNOWN »
	recherche par titre dans la liste d’envoi	
               1		si « seul »	liste sous forme : livre(s), structure et/ou contact, adresse, CP, ville, pays (plus facile pour impression et publipostage)
	       2		 Si  « groupé »	
##     Gestion des structure		
        1		faire un système de libellés pour faciliter les recherches.	
	2		recherche par mot-clé, CP, ville ou pays	
	3		pouvoir rechercher par type de structure (librairie, GSC, presse, blog)	 
        Dans cette liste de résultats, seuls les noms des entreprises, les villes et les pays sont nécessaires
	1		lier les fiches associées pour pouvoir y accéder en passant de l’une à l’autre	en étant sur la fiche structure et en cliquant sur un contact je dois pouvoir aller sur la fiche contact correspondante + si changement d’emploi, changement automatique
	1		permettre l'association d'un même contact avec plusieurs structures	
        un seul envoi pour toutes les fiches associées

##     Gestion des  contacts 		
        1		faire un système de libellés pour faciliter les recherches	. 
        Dans cette liste de résultats, seuls les noms des contacts, les villes et les pays sont nécessaires
	2		permettre l'association de plusieurs contact avec une structure	un seul envoi pour toutes les fiches associées, contact 1 par défaut
	3		permettre l'association d'un même contact avec plusieurs structures	
        lier les fiches associées pour pouvoir y accéder en passant de l’une à l’autre
