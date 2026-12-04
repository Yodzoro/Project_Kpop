# K-POP+

Plateforme web dédiée à l'univers de la musique pop sud-coréenne.

K-POP+ est un projet personnel qui rassemble au même endroit des informations sur la K-pop, pour les fans comme pour les personnes qui découvrent cet univers. Je l'ai conçu et développé moi-même : architecture de l'information, UX/UI design et développement web.

## Fonctionnalités

* **Actualités** : articles avec tags colorés, filtres par tag et par date de publication, pagination
* **Artistes** : annuaire des groupes (masculins, féminins, mixtes) et des artistes solo, avec une page de profil pour chacun, une navigation alphabétique et une navigation par membres sur les pages de groupes
* **Événements** : calendrier avec légende par type d'événement, filtrable par artiste, mois et année
* **Classements** : classements mensuels des artistes
* **Comebacks** : dernières sorties musicales
* **Recherche** : filtres par type de contenu, résultats classés par catégories
* Contenus reliés entre eux (d'une actualité à un artiste, par exemple) et vidéos YouTube intégrées aux articles

## Technologies

Django, HTML, CSS, JavaScript

## Structure du projet

Le projet est divisé en une configuration générale et plusieurs applications Django :

* `kpopsite` : configuration générale
* `main` : pages principales du site
* `news` : actualités
* `artists` : artistes
* `events` : événements

Rôles : administrateur, éditeur d'actualités et visiteurs du site.

## État du projet

Le site n'est pas encore en ligne et une partie des contenus reste à finaliser. Les rubriques « À propos », « Guide » et « Quiz » sont en cours de conception.

Prochaines étapes : finalisation des contenus, rubriques Guide et Quiz, version multilingue (français, espagnol, russe) et tests utilisateurs.

## Liens

* Présentation détaillée du projet : https://zhurina.fr/fr/projets/kpopplus/
* Version initiale du projet (PHP) : https://github.com/Yodzoro/PROJECT_web

## Remarque

Ce projet reprend en partie le code d'une version précédente, commencée pendant ma Licence Informatique. Le design a été repensé et le projet adapté à Django (et non plus à PHP). Le code d'affichage des vidéos YouTube a aussi été modifié, car l'ancien code ne fonctionnait plus.

