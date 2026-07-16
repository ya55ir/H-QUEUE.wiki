## [[Installer le projet en local|Installer le projet en local]]

## Tester en local sur son smartphone

Ngrok expose le `localhost:3000` sur une URL publique. C'est utile pour tester depuis son environnement local sur un smartphone. Chaque dev utilise **son propre domaine** Ngrock via une variable dans le `.env`.

### Installer ngrok

```bash
brew install ngrok
```

### Créer un compte gratuit sur https://dashboard.ngrok.com, et ajouter le authtoken généré par Ngrock :

```bash
ngrok config add-authtoken TON_AUTHTOKEN
```

Chaque compte gratuit reçoit **un domaine fixe** (ex avec celui de Nico : `noneroded-sanious-indira.ngrok-free.dev`). On ne peut pas le renommer sur le plan gratuit.

### Configurer le fichier `.env`

Ajouter le domaine (sans `https://`, sans slash) dans le `.env` en local :

```
NGROK_HOST=ton-domaine.ngrok-free.dev
```

### Relancer le serveur local

Couper le serveur local puis le relancer pour prendre en charge la mise à jour de la variable d'env.

### Ouvrir un tunnel entre votre localhost et Ngrock

Cette commande est un peu un équivalent du Rails s pour Ngrock.

```
ngrok http --url=$NGROK_HOST 3000
```

### Tester sur votre smartphone

Ouvrer `https://ton-domaine.ngrok-free.dev` sur votre téléphone. Vous devriez voir la page ci-desous. Cliquer sur Visite Site.

<details>
<summary>📱 Voir le rendu attendu</summary>

<img width="250" alt="Rendu H-Queue sur smartphone via ngrok" src="https://github.com/user-attachments/assets/46d52fcd-c73f-4f41-8fee-cb029d0f4931" />

</details>


## Ressources du projet
* [Pitch / Specs du projet](https://docs.google.com/presentation/d/1sblTQ4eIvrUSzb-1YniYLFRDsPGI_l6Q-MPC3dOyWvQ/edit)
* [User Stories & Routes](https://docs.google.com/spreadsheets/d/1P__vkFyQCup4hrUgtg3HMLIhZ1ju8Y_g5DE5bOA5sbM/edit?gid=0#gid=0)
* [Figma Design & Prototype](https://www.figma.com/design/Wwy91zWylUaS6CqW8youN3/Design---Prototype?node-id=1-2&t=FH5NeR0Rqt9UDy7N-1)
* [Schéma de la base de données](https://kitt.lewagon.com/db/150988)
* [Board Kanban](https://github.com/users/ya55ir/projects/2/views/1)
* [URL de Prod sur Heroku](https://h-queue.herokuapp.com/)
* [Nom de domaine](https://www.hqueue.app)