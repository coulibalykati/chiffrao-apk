# ChiffrAO - construire l'APK avec GitHub (gratuit, sans rien installer)

Ce dossier contient le projet complet. GitHub le compile tout seul et vous donne le fichier APK.

## Étapes (depuis un ordinateur : le plus simple)
1. Créer un dépôt GitHub public nommé "chiffrao-apk" (https://github.com/new).
2. Y envoyer TOUT le contenu de ce dossier (glisser-déposer dans "Add file > Upload files"),
   y compris le dossier ".github" (il contient la recette de compilation).
3. Ouvrir l'onglet "Actions". La compilation démarre seule (5 à 10 minutes).
   Sinon : Actions > "Construire l'APK ChiffrAO" > "Run workflow".
4. Quand la ligne devient verte : cliquer dessus, puis télécharger "ChiffrAO-apk" en bas de page (fichier zip contenant app-debug.apk).

## Installer l'APK sur Android
1. Copier app-debug.apk sur le téléphone et le toucher.
2. Autoriser "l'installation d'applications inconnues" pour le navigateur ou le gestionnaire de fichiers quand Android le demande.
3. Installer : l'icône ChiffrAO apparaît.

Cet APK est signé avec une clé de test : il s'installe directement, mais il n'est pas destiné à Google Play.
Pour Google Play, il faut un APK/AAB signé avec votre propre clé et un compte développeur payant.

## Points d'attention
- Les données sont enregistrées dans l'application sur le téléphone.
- Dans l'APK, les boutons "Télécharger CSV", "Sauvegarder (fichier)" et "Imprimer / PDF" peuvent ne pas fonctionner
  (limite des vues web Android). Le tableau du devis reste copiable depuis la zone de texte.
- Avant de désinstaller l'application, notez que les données seront perdues.
