---
title: "MeltingSpot : affectation et suivi des roleplays par API"
date: 2026-12-10
description: "La fiche MeltingSpot distingue les données accessibles par l’API Roleplay d’un connecteur LMS prêt à l’emploi."
pages: ["/roleplay-ia/meltingspot", "/roleplay-ia", "/roleplay-ia/alternatives/meltingspot", "/roleplay-ia/integration-lms", "/roleplay-ia/prix"]
---

La documentation API de MeltingSpot décrit une affectation en masse de membres à un roleplay. Pour un participant, elle permet ensuite de lister les sessions commencées, de la plus récente à la plus ancienne, avec leur modalité texte, audio ou vidéo, leurs dates, leur durée et des statuts détaillés. Pour une session achevée qui comporte une compétence notée, la réponse peut inclure un score global compris entre 0 et 1. Ces champs documentent des données disponibles ; ils ne valident ni la qualité de la notation ni un résultat pédagogique.

Le catalogue d’activités inclut également des événements de début et de fin de roleplay. Une API n’équivaut toutefois pas à un connecteur LMS prêt à l’emploi. Avant achat, il reste à faire démontrer les identifiants, inscriptions, lancements, reprises, statuts, scores, erreurs et suppressions de bout en bout, ainsi que les droits d’accès et la finalité des remontées individuelles. Les pages consultées ne documentent pas SCORM, xAPI ou LTI pour le Roleplay.

La page tarifaire générale affiche toujours un plan SaaS à partir de 1,50 € par utilisateur actif mensuel et un plan Corporate sur devis selon le volume, les intégrations et la sécurité. Ce montant n’est pas présenté comme un prix isolé du Roleplay.

Sources officielles relues le 10 décembre 2026 : [affectation des participants](https://help-api.meltingspot.io/operation/operation-inviteroleplayparticipants), [sessions d’un participant](https://help-api.meltingspot.io/operation/operation-listroleplayparticipantsessions), [activités](https://help-api.meltingspot.io/operation/operation-listactivities), [produit Roleplay](https://meltingspot.io/en/products/roleplay) et [tarification](https://meltingspot.io/en/pricing). Les notes, formats, cas d’usage, disclosure et statut de test restent inchangés. Aucun test produit, audit d’intégration ou validation de résultat n’a été réalisé.
