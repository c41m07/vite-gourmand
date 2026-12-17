# Vite & Gourmand — consignes de travail

## Résultat attendu

- Pars du parcours concerné et du résultat observable attendu. Identifie les contraintes et la vérification qui prouvera la réussite. Pour un travail complexe, donne un plan bref et adapte-le aux découvertes.
- Pour une question, explique où intervenir et pourquoi, sans modifier les fichiers. Une demande explicite de réalisation autorise les modifications ciblées dans son périmètre, pas une refonte transverse ni un changement d’architecture.
- Choisis la méthode la plus simple compatible avec l’existant. Confronte les hypothèses, y compris celles de la demande, au code et aux tests. En cas d’échec, isole la cause, essaie une autre approche dans le périmètre et poursuis les parties indépendantes. Signale les duplications ou risques sans élargir le chantier.
- Commence avec un effort de raisonnement moyen (`medium`) pour les tâches courantes. Augmente-le si plusieurs couches interagissent, si la cause reste incertaine ou si la sécurité ou les données sont en jeu.

## Architecture Symfony 8 · PHP ≥ 8.4

- Dans `app/src`, respecte PSR-4 (`App\`, jamais `App\src\`) et `app/.php-cs-fixer.dist.php`. Un élément principal par fichier PHP, de même nom en PascalCase. Méthodes et variables en anglais, camelCase ; commentaires en français. Pas de généralisation de `strict_types` sans décision explicite.
- Contrôleurs : HTTP et routage. Formulaires : Form Types Symfony. Repositories : accès aux données. Entités : Doctrine ORM. Isole la logique métier dans les services, handlers ou managers existants selon leur rôle.
- Suffixes par rôle : `Controller`, `Command`, `FormType`, `Repository`, `Handler`, `Manager`, `Subscriber`, `Listener`, `Trait`. Dans `Dto/`, uniquement `Dto`, `ViewDto` ou `DataDto`. Entités : nom métier sans suffixe. Évite les noms vagues comme `Utils` ou `Helper`.
- Lors d’un renommage, aligne fichier, classe, namespace, imports, services, routes, templates et tests concernés. Dans `app/tests`, termine les classes de test par `Test.php` ; garde les supports dans des sous-dossiers dédiés.
- Twig pour le rendu (`app/templates`, snake_case, partiels préfixés par `_`), Stimulus pour les interactions, Webpack Encore et Bootstrap selon l’existant. Pour une modification d’interface, vérifie le parcours réel sur petit et grand écran, la cohérence visuelle et les textes.

## Limites à respecter

- Obtiens un accord explicite pour toute suppression de fichier, renommage massif, refonte transverse, ajout ou mise à niveau majeure de dépendances, modification d’infrastructure ou de sécurité.
- Même exigence pour les changements de schéma, migrations Doctrine et imports SQL, notamment `sql/schema.sql` et `sql/seed.sql`. Précise impact, risques, retour arrière et contrôles. Une opération destructive exige un accord spécifique.
- Aucun contournement de l’authentification, des rôles, des permissions ou du CSRF, même temporaire. Pour `app/config/packages/security.yaml`, justifie le changement, décris son impact et vérifie les accès autorisés et refusés avec des tests adaptés.
- Ne versionne aucun secret. N’expose aucune donnée sensible dans les journaux, exports, captures ou réponses. Traite un secret versionné comme un incident : signale-le sans le reproduire et propose une correction. Les notes de `.local/notes/` restent privées et non versionnées.

## Vérification et restitution

Depuis la racine du dépôt côté hôte (WSL pour un dépôt WSL), privilégie le [Makefile](Makefile) et le [guide de démarrage](docs/technical/setup.md).

- `make start` vérifie les prérequis puis démarre les services Docker Compose. Il n’installe pas les dépendances et ne migre pas la base. `make setup` prépare aussi les dépendances, la base et les assets : vérifier l’autorisation avant de modifier la base.
- Pour un défaut, reproduis le cas et consulte si utile `make log` ou le profiler en développement. Vérifie le correctif sur ce même cas et couvre les régressions pertinentes.
- `make test` exécute PHPUnit ; `make check` vérifie Composer, le lint et PHPStan sans corriger les sources. Adapte les contrôles au changement. `make fixer` modifie les sources : ne l’utilise pas comme simple vérification.
- Utilise le skill disponible le plus spécifique. Si le contexte manque localement, consulte GitHub, Figma ou Trello selon la source, en lecture seule si elle suffit. Signale les sources indisponibles sans inventer leur contenu.
- Relis le diff : périmètre, références, orthographe, UTF-8 sans BOM, fins de ligne LF. Indique le résultat, les fichiers concernés, les vérifications réellement effectuées et les limites restantes. Distingue faits et hypothèses.
