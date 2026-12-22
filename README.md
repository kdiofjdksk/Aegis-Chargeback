# AEGIS-7

Prototype local de préparation de dossiers de litige e-commerce, avec génération de brouillon via l’API Gemini.

## Démarrer en local

1. Révoquez toute clé Gemini qui a été partagée dans une conversation ou un dépôt. Créez une nouvelle clé dans Google AI Studio.
2. Copiez `.env.example` vers `.env` :

   ```powershell
   Copy-Item .env.example .env
   ```

3. Ouvrez `.env` et remplacez la valeur de `GOOGLE_API_KEY` par la nouvelle clé. Ne la collez jamais dans `index.html`.
4. Lancez le serveur depuis ce dossier :

   ```powershell
   npm start
   ```

5. Ouvrez http://127.0.0.1:3000.

Le serveur relit `.env` lors du contrôle de santé et à chaque génération. Le contrôle de santé est disponible sur `/health` et ne révèle pas la clé.

## Dossiers locaux

Le bouton « Nouveau litige » ouvre le formulaire avec le numéro de commande, le réseau, le code motif, le montant, l’échéance, les dates de commande et livraison, le transporteur, le suivi, le statut 3DS et les échanges client. Les dossiers sont conservés dans le `localStorage` de ce navigateur et alimentent les indicateurs du tableau de bord. Ils ne sont ni synchronisés ni sauvegardés sur le serveur; vider les données du navigateur les supprimera.

## Génération

Le bouton « Préparer le dossier » envoie les éléments du litige sélectionné à `POST /api/generate`. Le serveur ajoute les instructions AEGIS-7, appelle Gemini et renvoie un brouillon texte téléchargeable en six sections : diagnostic, audit des preuves, chronologie, lettre de représentation, checklist et estimation de résultat/ROI. La section 4 peut être copiée séparément. Le modèle utilisé par défaut est `gemini-3.5-flash-lite`; `GEMINI_MODEL` permet de le modifier si le modèle n’est pas disponible pour votre compte ou votre région.

La clé reste côté serveur. Le brouillon reçoit les dates, les informations de livraison, le statut 3DS et les échanges saisis. Les règles de paiement, les codes de motif et les pièces doivent être contrôlés avant soumission. Le score décrit la solidité documentaire déclarée, pas la vérification des preuves ni la probabilité de gagner. Une probabilité de victoire ou un ROI ne sont pas estimés sans données fiables et comparables; le montant contesté est indiqué comme brut et conditionnel.

## Limites avant déploiement

Le serveur écoute uniquement sur l’interface locale, sans authentification ni stockage des dossiers. Ce prototype n’est pas prêt à être exposé sur Internet. Un service de production nécessite notamment authentification, autorisation par organisation, stockage chiffré, journal d’audit, limites de coûts par compte, gestion sécurisée des pièces et vérification juridique des règles citées.
