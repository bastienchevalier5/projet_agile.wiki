User Story 1 : Visualiser son planning d'absences
Codification : US-001
Valeur métier : 5
En tant que utilisateur,
Je veux pouvoir visualiser mon planning d'absences sur une période donnée,
Afin de voir mes jours d'absence et les motifs associés.
Règles de gestion :
Le planning d’absence doit être présenté sous la forme d’un calendrier.
Les jours d'absence doivent être marqués en rouge.
Les motifs d'absence doivent être affichés pour chaque jour concerné.
Test d'acceptation :
Étant donné que je suis un utilisateur connecté à l’application,
Lorsque je me connecte,
Alors je vois un calendrier avec les jours d'absence marqués.
Les motifs d'absence sont affichés pour chaque jour concerné.














User Story 2 : Consulter le planning des utilisateurs en tant qu’admin
Codification : US-002
Valeur métier : 5
En tant qu' administrateur,
Je veux pouvoir consulter le planning de chaque utilisateur,
Afin de suivre les absences et présences des membres de l’équipe.
Règles de gestion :
Accéder à la page "Plannings des utilisateurs".
Afficher tous les utilisateurs dans une liste.
Lorsque l'administrateur clique sur un utilisateur, son planning s’affiche (conformément à la US-001).
Test d'acceptation :
Étant donné que je suis un administrateur connecté à l’application,
Lorsque j’accède à la section "Plannings des utilisateurs" et que je sélectionne un utilisateur,
Alors je vois le planning d’absences et de présences de l’utilisateur, avec les motifs et les dates d’absences affichés pour chaque jour concerné.
Sii je ne suis pas administrateur je suis redirigé vers l’accueil avec un message d’erreur.















User Story 3 : Filtrer les plannings par période
Codification : US-003
Valeur métier : 7
En tant qu' administrateur,
Je veux pouvoir filtrer les plannings des utilisateurs par période (par exemple, par semaine ou par mois),
Afin d' obtenir une vue plus ciblée des absences et présences sur une période donnée.
Règles de gestion :
Appuyer sur le bouton de filtre pour afficher un menu déroulant permettant de choisir le type de filtre (par semaine ou par mois).
Si le filtre "semaine" est sélectionné, le calendrier doit s’afficher par semaine.
Si le filtre "mois" est sélectionné, le calendrier doit s’afficher par mois.
Test d'acceptation :
Étant donné que je suis un administrateur connecté à l’application,
Lorsque j’accède à la section "Plannings des utilisateurs" et que j'applique un filtre de date,
Alors je vois uniquement les absences et présences correspondant à la période sélectionnée.











User Story 4 : Envoyer une demande d'absence
Codification : US-004
Valeur métier : 8
En tant qu' utilisateur,
Je veux pouvoir envoyer une demande d'absence,
Afin de formaliser mes jours d'absence auprès de l'administrateur.
Règles de gestion :
Un formulaire de demande d'absence doit inclure les champs suivants :
Date de début
Date de fin
Motif d'absence (choix prédéfini ou champ personnalisé)
Champ pour des commentaires supplémentaires (facultatif).
Une fois la demande soumise, elle doit être enregistrée en attente de validation par un administrateur.
Test d'acceptation :
Étant donné que je suis un utilisateur connecté à l’application,
Lorsque je remplis le formulaire de demande d'absence et que je le soumets,
Alors ma demande est enregistrée et je reçois une confirmation que ma demande est en attente de validation.













User Story 5 : Recevoir une notification pour les absences futures
Codification : US-005
Valeur métier : 9
En tant qu' administrateur,
Je veux être notifié des absences programmées à venir,
Afin d' anticiper l'impact des absences dans l'équipe.
Règles de gestion :
Lorsqu'une absence est programmée (demande validée), une notification doit être générée pour l'administrateur.
La notification doit inclure les détails de l'absence (nom de l'utilisateur, dates, motif) et être envoyée par mail ou affichée dans l'application.
Les notifications doivent être regroupées par semaine pour une vue d'ensemble des absences à venir.
Test d'acceptation :
Étant donné que je suis un administrateur connecté à l’application,
Lorsque je consulte la section "Plannings des utilisateurs",
Alors je reçois une alerte ou un rappel pour les absences à venir dans la semaine.













User Story 6 : Envoyer un mail d'absence des alternants
Codification : US-006
Valeur métier : 7
En tant qu' administrateur,
Je veux recevoir une notification par mail des absences programmées des alternants,
Afin d' anticiper l'impact des absences dans l'équipe et informer les parties prenantes.
Règles de gestion :
Lorsqu'un alternant soumet une demande d'absence validée, un mail de notification doit être envoyé à l'administrateur.
Le mail doit inclure les détails des absences programmées (nom de l'alternant, dates, motif).
Un récapitulatif des absences des alternants doit être envoyé chaque semaine, en début de semaine.
Test d'acceptation :
Étant donné que je suis un administrateur connecté à l’application,
Lorsque je consulte la section "Plannings des utilisateurs",
Alors je reçois un mail récapitulatif des absences programmées des alternants pour la semaine à venir.














User Story 7 : Envoyer un mail d'absence des stagiaires
Codification : US-007
Valeur métier : 8
En tant qu' administrateur,
Je veux recevoir une notification par mail des absences programmées des stagiaires,
Afin de anticiper l'impact des absences dans l'équipe et informer les parties prenantes.
Règles de gestion :
Lorsqu'un stagiaire soumet une demande d'absence validée, un mail de notification doit être envoyé à l'administrateur.
Le mail doit inclure les détails des absences programmées (nom du stagiaire, dates, motif).
Un récapitulatif des absences des stagiaires doit être envoyé chaque semaine, en début de semaine.
Test d'acceptation :
Étant donné que je suis un administrateur connecté à l’application,
Lorsque je consulte la section "Plannings des utilisateurs",
Alors je reçois un mail récapitulatif des absences programmées des stagiaires pour la semaine à venir.















User Story 8 : Gérer les demandes d'absence en attente
Codification : US-001
Valeur métier : 6
En tant qu' administrateur,
Je veux pouvoir consulter et gérer les demandes d'absence en attente,
Afin de prendre des décisions rapidement et assurer une gestion efficace des absences.
Règles de gestion :
Accéder à la page "Demandes d'absence en attente" qui affiche toutes les demandes non traitées.
Chaque demande doit indiquer les informations suivantes :
Nom de l'utilisateur
Dates de l'absence
Motif de l'absence
Pour chaque demande, inclure des boutons pour "Valider" ou "Refuser".
Après traitement d'une demande, l'état doit être mis à jour et l'utilisateur doit recevoir une notification de la décision.
Test d'acceptation :
Étant donné que je suis un administrateur connecté à l’application,
Lorsque j’accède à la section "Demandes d'absence en attente",
Alors je vois la liste des demandes avec leurs détails et je peux choisir de valider ou refuser chaque demande.












User Story 9 : Recevoir un historique de mes absences
Codification : US-009
Valeur métier : 8
En tant qu' utilisateur,
Je veux pouvoir consulter l'historique de mes absences,
Afin de suivre mes jours d'absence passés et les motifs associés.
Règles de gestion :
L'utilisateur doit accéder à une section "Historique des absences" dans son profil.
L'historique doit afficher les absences passées avec les informations suivantes :
Dates d'absence
Motif d'absence
Statut (validée, refusée)
Test d'acceptation :
Étant donné que je suis un utilisateur connecté à l’application,
Lorsque j’accède à la section "Historique des absences",
Alors je vois la liste de toutes mes absences passées avec les motifs et les statuts.















User Story 10 : Recevoir un mail de changement d'état d'une demande d'absence
Codification : US-010
Valeur métier : 8
En tant qu' utilisateur,
Je veux recevoir un mail lorsque l'état de ma demande d'absence change,
Afin de rester informé de la validation ou du refus de ma demande.
Règles de gestion :
Lorsqu'une demande d'absence est validée ou refusée par l'administrateur, l'utilisateur doit recevoir un mail.
Le mail doit inclure les détails de la demande (dates, motif) et le nouvel état (validé ou refusé).
Les mails doivent être envoyés immédiatement après la prise de décision par l'administrateur.
Test d'acceptation :
Étant donné que je suis un utilisateur connecté à l’application,
Lorsque ma demande d'absence est traitée par l'administrateur,
Alors je reçois un mail avec les détails de ma demande et son nouvel état.














User Story 11 : Accéder à un guide des motifs d'absence
Codification : US-011
Valeur métier : 6
En tant qu' utilisateur,
Je veux avoir accès à un guide des motifs d'absence,
Afin de choisir le motif approprié lors de ma demande d'absence.
Règles de gestion :
Inclure une section "Guide des motifs d'absence" dans l'application.
Le guide doit contenir une liste des motifs d'absence acceptés, avec une brève description pour chacun.
Les utilisateurs doivent pouvoir consulter ce guide avant de soumettre leur demande d'absence.
Test d'acceptation :
Étant donné que je suis un utilisateur connecté à l’application,
Lorsque j’accède à la section "Guide des motifs d'absence",
Alors je vois une liste des motifs d'absence avec des descriptions claires pour chacun.















User Story 12 : Télécharger un justificatif d'absence
Codification : US-012
Valeur métier : 9
En tant qu' utilisateur,
Je veux pouvoir télécharger un justificatif d'absence,
Afin de fournir une preuve de mon absence lorsque cela est nécessaire.
Règles de gestion :
L'utilisateur doit pouvoir accéder à la section de sa demande d'absence pour télécharger un document justificatif.
Le fichier doit être au format PDF ou image (JPEG, PNG) et ne pas dépasser une taille de 5 Mo.
Une fois le justificatif téléchargé, il doit être lié à la demande d'absence correspondante.
Test d'acceptation :
Étant donné que je suis un utilisateur connecté à l’application,
Lorsque je consulte ma demande d'absence et que je télécharge un justificatif,
Alors le document est associé à ma demande et je reçois une confirmation que le téléchargement a réussi.













User Story 13 : Exporter les demandes d'absence
Codification : US-013
Valeur métier : 9
En tant qu' utilisateur,
Je veux pouvoir exporter mes demandes d'absence en format CSV,
Afin de garder une copie de mes absences pour mes dossiers personnels.
Règles de gestion :
L'utilisateur doit avoir accès à une option "Exporter mes demandes" dans la section "Historique des demandes d'absence".
L'export doit inclure les informations suivantes :
Date de la demande
Motif d'absence
Statut de la demande (en attente, validée, refusée)
Dates d'absence
Le fichier CSV doit être téléchargeable immédiatement après la demande d'export.
Test d'acceptation :
Étant donné que je suis un utilisateur connecté à l’application,
Lorsque je clique sur l'option "Exporter mes demandes" dans l'historique,
Alors un fichier CSV contenant les demandes d'absence est téléchargé sur mon appareil.








User Story 14 : Ajouter une note à une demande d'absence
Codification : US-014
Valeur métier : 6
En tant qu' utilisateur,
Je veux pouvoir ajouter une note à ma demande d'absence,
Afin de fournir des informations supplémentaires concernant mon absence.
Règles de gestion :
L'utilisateur doit avoir la possibilité d'ajouter une note lors de la soumission de sa demande d'absence.
La note doit être limitée à un certain nombre de caractères (par exemple, 250 caractères).
L'utilisateur doit pouvoir modifier ou supprimer la note avant que la demande ne soit validée.
La note doit être visible à l'administrateur lors de l'examen de la demande d'absence.
Test d'acceptation :
Étant donné que je suis un utilisateur connecté à l’application,
Lorsque je soumets une demande d'absence avec une note,
Alors l'administrateur voit la note associée à ma demande et je peux la modifier ou la supprimer tant qu'elle n'est pas validée.













User Story 15 : Activer le mode sombre
Codification : US-015
Valeur métier : 8
En tant qu' utilisateur,
Je veux pouvoir activer un mode sombre dans l'application,
Afin de réduire la fatigue oculaire et améliorer la lisibilité dans des environnements peu éclairés.
Règles de gestion :
L'utilisateur doit avoir accès à une option "Activer le mode sombre" dans les paramètres de l'application.
Le mode sombre doit changer l'apparence de l'interface en utilisant des couleurs sombres pour le fond et des couleurs claires pour le texte.
L'utilisateur doit pouvoir basculer entre le mode clair et le mode sombre à tout moment.
L'application doit mémoriser la préférence de l'utilisateur pour le mode choisi à la prochaine connexion.
Test d'acceptation :
Étant donné que je suis un utilisateur connecté à l’application,
Lorsque je sélectionne "Activer le mode sombre" dans les paramètres,
Alors l'interface de l'application passe en mode sombre et je peux revenir au mode clair à tout moment.












Backlog : 
Envoyer une demande d’absence
Gérer les demandes d’absences en attente
Recevoir un historique de mes absences
Gérer les demandes d’absence en attente
Envoyer un mail de changement d’état d’une demande d’absence
Envoyer un mail d’absence pour les alternants
Envoyer un mail d’absence pour les stagiaires
Visualisation du planning pour les users
Visualisation du planning pour les admins
Filtrer les plannings par période
 Accéder à un guide des motifs d’absence
Télécharger un justificatif d’absence
Exporter les demandes d’absences
Ajouter une note à une demande d’absence
Activer le mode sombre
