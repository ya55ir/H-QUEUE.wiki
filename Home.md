## Installer le projet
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

### Fichier .env
Créer le fichier .env à la racine du projet (non versionné)
```bash
touch .env
```
Rajouter les variables nécessaires au projet (clés API, secrets, etc. à préciser selon les besoins de H-Queue).

### Devise (authentification)
Le projet utilise la gem devise pour l'authentification. Après un bundle install, si ce n'est pas déjà fait :
```bash
rails generate devise:install
rails db:migrate
```

## Environnement
Vérifier que config/environments/development.rb contient bien :
```ruby
config.action_mailer.default_url_options = { host: 'localhost', port: 3000 }
```

### Lancer le serveur
```bash
rails s
```

## Ressources du projet
* [Pitch / Specs du projet](https://docs.google.com/presentation/d/1sblTQ4eIvrUSzb-1YniYLFRDsPGI_l6Q-MPC3dOyWvQ/edit)
* [User Stories & Routes](https://docs.google.com/spreadsheets/d/1P__vkFyQCup4hrUgtg3HMLIhZ1ju8Y_g5DE5bOA5sbM/edit?gid=0#gid=0)
* [Figma Design & Prototype](https://www.figma.com/design/Wwy91zWylUaS6CqW8youN3/Design---Prototype?node-id=1-2&t=FH5NeR0Rqt9UDy7N-1)
* [Schéma de la base de données](https://kitt.lewagon.com/db/150988)
* [Board Kanban](https://github.com/users/ya55ir/projects/2/views/1)
* [URL de Prod sur Heroku](https://h-queue.herokuapp.com/)
* [Nom de domaine](https://www.hqueue.app)