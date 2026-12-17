# Règles du dépôt lsa-tst2s

## Tests en ligne : surveillance renforcée (règle de l'auteur, 17/12/2026)

Tout test ou évaluation en ligne proposé aux élèves depuis cette application (carte de la rubrique Tests qui ouvre un
serveur de test Cloudflare, ou évaluation intégrée à une page du site) applique la surveillance renforcée, sans la redemander :

- module unique `surveillance.js` (référence : projet claude.ai « Web-app BTS SIO », `sio-server/src/surveillance.js`
  et `SURVEILLANCE.md` ; aussi dans les compétences « test-anglais-en-ligne-sio » et « test-co-en-ligne »,
  dossier `references/`), inclus avant le script de la page élève ;
- plein écran demandé au clic « Commencer le test » ;
- quatre incidents enregistrés (heure, durée, nature) et envoyés aussitôt à l'enseignant : page quittée, perte de focus
  (autre fenêtre ou application touchée), fenêtre réduite (écran partagé, fenêtre flottante), sortie du plein écran ;
- question masquée par l'écran « Test en pause » pendant l'incident ;
- à chaque incident, message **en rouge** : « … ce problème vient d'être signalé à votre enseignant », puis bandeau rouge
  permanent « Incident signalé à l'enseignant : <nature> · N incidents au total » ;
- écran maintenu allumé, filigrane au nom de l'élève ; console enseignant : natures, durées, incident en cours, alerte
  au-delà de 2 incidents ;
- console enseignant : alerte sonore à chaque nouvel incident (module `alerte-console.js`, même référence : trois bips,
  bandeau rouge « Nouvel incident : NOM (nature) », 🔔 dans le titre de l'onglet, bouton « Alerte sonore »,
  actualisation toutes les 5 s pendant le test) ; pas de sirène sur le téléphone de l'élève ;
- rappeler à l'enseignant l'essai réel avant un test noté (Android dont Samsung, iPhone, ordinateur).

Modifier ce fichier ne change pas le site : ne pas toucher à `version.json` pour cela.
