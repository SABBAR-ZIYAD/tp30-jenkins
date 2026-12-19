# TP 30 – Pipeline CI/CD Spring Boot + Docker

Ce TP met en place un pipeline Jenkins pour l'application Spring Boot située dans `POV-JAVA`.

## Vérification locale

Depuis `POV-JAVA` :

```powershell
.\mvnw.cmd clean install
```

Construire puis lancer l'image Docker depuis la racine de TP 30 :

```powershell
docker build -t tp30-point-of-sale POV-JAVA
docker rm -f tp30-point-of-sale 2>$null
docker run --name tp30-point-of-sale -d -p 8585:8282 tp30-point-of-sale
```

L'application est accessible sur `http://localhost:8585`.

## Configuration Jenkins

1. Installer Jenkins et ouvrir `http://localhost:8080`.
2. Dans **Manage Jenkins → Tools**, ajouter Maven avec le nom `maven`.
3. Créer un job **Pipeline** relié à ce dépôt GitHub.
4. Activer **GitHub hook trigger for GITScm polling**.
5. Choisir **Pipeline script from SCM**, SCM `Git`, branche `main`, et le fichier `Jenkinsfile`.
6. Lancer **Build Now**.

Le pipeline exécute : checkout, compilation/tests Maven, création de l'image Docker, puis lancement du conteneur sur le port `8585`.

## Webhook avec ngrok

```powershell
ngrok http 8080
```

Dans GitHub, ajouter un webhook vers `https://<url-ngrok>/github-webhook/`, avec le type `application/json` et uniquement l'événement **push**.

Ne jamais publier l'authtoken ngrok dans le dépôt.
