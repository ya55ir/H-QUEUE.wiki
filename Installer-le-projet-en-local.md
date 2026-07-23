### Cloner le repo
```bash
mkdir -p ~/code/ya55ir
cd ~/code/ya55ir
gh repo clone ya55ir/H-QUEUE
cd H-QUEUE
```

### Installer les Gems
```bash
bundle install
```

### Setup de la base de données
```bash
rails db:create db:migrate db:seed
```

### Variables d'environnement
Créer le fichier .env à la racine du projet (non versionné)
```bash
touch .env
```
Rajouter les variables Twillio nécessaires au projet
```ruby
TWILIO_ACCOUNT_SID=[REMPLACER_PAR_SID]
TWILIO_AUTH_TOKEN=[REMPLACER_PAR_TOKEN]
TWILIO_PHONE_NUMBER=REMPLACER_PAR_PHONE_NUMBER]
```

### Devise (authentification)
Le projet utilise la gem devise pour l'authentification. Après un bundle install, si ce n'est pas déjà fait :
```bash
rails generate devise:install
rails db:migrate
```

### Environnement
Vérifier que config/environments/development.rb contient bien :
```ruby
config.action_mailer.default_url_options = { host: 'localhost', port: 3000 }
```

### Lancer le serveur
```bash
rails s
```