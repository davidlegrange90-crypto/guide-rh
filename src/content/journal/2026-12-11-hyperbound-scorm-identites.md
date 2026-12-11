---
title: "Hyperbound : flux SCORM, SSO et provisionnement"
date: 2026-12-11
description: "La fiche Hyperbound documente les versions SCORM, les remontées LMS, les contraintes d’iframe et le cycle d’identité SAML/SCIM."
pages: ["/roleplay-ia/hyperbound", "/roleplay-ia", "/roleplay-ia/alternatives/hyperbound", "/roleplay-ia/integration-lms", "/roleplay-ia/prix", "/roleplay-ia/rgpd-hebergement"]
---

La documentation Hyperbound mise à jour le 3 décembre 2026 décrit l’export d’un ou plusieurs roleplays en paquets SCORM 1.2 ou SCORM 2004. L’administrateur peut définir un seuil de réussite et rendre l’activité obligatoire. Après lancement depuis le LMS, la complétion, la réussite et les scores sont annoncés comme renvoyés vers ses tableaux de bord.

Le paquet n’embarque pas le roleplay : il l’affiche dans une iframe et se reconnecte à Hyperbound pour exécuter la conversation et la notation. Le domaine du LMS doit être autorisé par Hyperbound. La documentation prévient que certaines combinaisons de navigateur et d’affichage en iframe peuvent empêcher l’usage. Un pilote doit donc tester domaine, cookies et politiques d’iframe, navigateurs, connexion réseau, lancement, reprise, score, erreurs et comportement après mise à jour du bot.

Les guides d’identité documentent SAML 2.0 pour Okta et Microsoft Entra ID, puis SCIM en option. Côté Entra, un utilisateur assigné peut être créé automatiquement, ses changements de profil synchronisés et son accès bloqué après désactivation. Sans SCIM, la première connexion SSO ajoute l’utilisateur à l’espace et compte dans les licences : groupes, départs, sièges et réattributions doivent être cadrés avant le déploiement.

Le Trust Center déclare par ailleurs que tous les serveurs Hyperbound sont situés aux États-Unis, que les données client ne servent pas à l’entraînement et que les données stockées sont chiffrées au repos. La page tarifaire présente toujours la résidence UE comme une option : son périmètre, ses exceptions, les sous-traitants, transferts, sauvegardes et durées doivent donc être confirmés dans le DPA et le contrat.

Sources officielles relues le 11 décembre 2026 : [guide SCORM](https://support.hyperbound.ai/articles/1325850413-how-to-add-ai-roleplays-to-lms-using-scorm), [SSO et SCIM Okta](https://support.hyperbound.ai/articles/5515983024-set-up-okta-sso-and-optional-scim-for-hyperbound), [SSO et SCIM Entra](https://support.hyperbound.ai/articles/8596327229-set-up-microsoft-entra-id-sso-and-optional-scim-for-hyperbound), [FAQ sécurité](https://security.hyperbound.ai/faq), [sous-traitants](https://security.hyperbound.ai/subprocessors), [offres](https://www.hyperbound.ai/pricing) et [intégrations](https://www.hyperbound.ai/integrations). Les notes, formats, cas d’usage, disclosure et statut de test restent inchangés. Aucun test produit, audit de sécurité ou test d’intégration n’a été réalisé.
