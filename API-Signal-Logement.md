# API Signal Logement

📎 Documentation : https://bo.signal-logement.beta.gouv.fr/api/doc 

## 🧑‍🔬 Recommandation en environnement demo

Créer un compte responsable territoire directement depuis le BO afin de rendre les tests plus concrets et donner de l'autonomie aux utilisateurs d'API.

Les mots de passe devront être partagé par le service https://vaultwarden.incubateur.net/ porté la dinum

## 🛠️ Création utilisateur API 

### 🛠️ Exemple d’utilisation

Avant de lancer la commande, identifier l’identifiant (id) du partenaire auquel l’utilisateur API sera rattaché.
```
scalingo -a histologe-demo run php bin/console app:create-api-partner-users \
  --api_email=api-974-epci02@signal-logement.fr \
  --partner_id=4131
```

### 🛠️ Exemple avec création d’un partenaire et d’un utilisateur BO (environnement de test uniquement)
```
php bin/console app:create-api-partner-users \
  --api_email=api-test@signal-logement.fr \
  --zip=974 \
  --partner_name="TEST PARTENAIRE" \
  --bo_email=bo-test@signal-logement.fr
```

Option | Obligatoire | Description
-- | -- | --
`--api_email` | ✅ Oui | Email du compte API à créer. Il servira pour s’authentifier aux routes protégées de l’API. Doit être une adresse valide et unique.
`--partner_id` | ❌ Optionnel | ID d’un partenaire existant. Utilisé pour rattacher directement l’utilisateur API. Ne doit pas être combiné avec `zip`, `partner_name` ou `bo_email`.
`--zip` | ❌ Optionnel | Code postal du territoire où sera créé un nouveau partenaire (utilisable uniquement hors environnement de production).
`--partner_name` | ❌ Optionnel | Nom du nouveau partenaire à créer sur le territoire donné par `--zip`.
`--bo_email` | ❌ Optionnel | Email agent du compte back-office rattaché au partenaire. Utilisé pour les tests en environnement non production.

### 🧪 Comportement

* Si `--partner_id` est fourni, la commande crée uniquement un utilisateur API rattaché au partenaire.
* Si `--zip`, `--partner_name` et `--bo_email` sont fournis dans un environnement autre que la production, la commande : 
  * Crée un nouveau partenaire.
  * Crée un utilisateur BO associé au partenaire.
  * Crée un utilisateur API pour ce même partenaire.


