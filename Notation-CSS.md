Pour la philosophie et l'intérêt de fonctionner en approche composants et utilitaires pour le CSS, mais aussi voir que ce n'est pas la seule méthode, les pour, les contres...etc... => [lis cet article intéressant](https://medium.com/@arieldi/bref-voici-comment-%C3%A9crire-du-css-maintenable-et-%C3%A9volutif-comment-nommer-ses-class-css-cbe4b3437b49)

Voici les types de structures de class que nous utilisons :

## Les composants :
`.ffmc-c-NomDuComposant-enfant-sousEnfant`, rangé dans **_squelettes/dev/sass/components_** avec comme nom **_NomDuComposant.scss**

Ne pas hésiter à faire un sous-dossier pour regrouper plusieurs composants, par exemple **_/components/article_** pour y mettre les composants qui sont en lien avec les articles (**_ArticleCommentaires.scss**, **_ArticleHeader.scss**...)

## Les utilitaires :
`.ffmc-u-nomUtilitaire`, rangé dans **_squelettes/dev/sass/utils_** avec comme nom **_nomUtilitaire.scss**

Il y a par exemple un utilitaire `.ffmc-u-wrapper` qui se charge de limiter la largeur d'une section, ou encore `.ffmc-u-hspace` qui se charge d'ajouter des padding sur les côtés d'une section. 

---

ℹ️ **_Disclamer_**

Effectivement, vous allez voir des dossiers et des notations qui ne correspondent pas tout à fait à cette méthodologie, tout simplement car ce sont des développements antérieurs. L'idée n'est pas de re-coder un composant pour le plaisir d'en changer la syntaxe, cependant il est bienvenue de le faire si le composant est retravaillé de manière significative (pas d'obligation, mais c'est agréable pour tout le monde au long terme 😉)