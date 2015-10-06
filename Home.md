# AngularJS

Webcomponents
Par convention les noms de modules, controller, directives sont en PascalCase
Les controllers doivent être suffixés de "controller"
track by $index quand ng-repeat
ng-repeat start et ng-repeat end

`angular.module('app', [])` = setter, écrase

`angular.module('app')` = getter, importe

filter:query applique la fonction query à chaque item

## Outils
- Polymer
- Linteur (check les erreurs de code au fur et à mesure) -> ESLint, JSHint


## Installation
### Webpackage

Angular est en MVVM
gist.github.com/t8g

1. npm init
2. npm i webpack --save-dev (--save-dev précise une dépendance de développement
3. Créer webpack.config.js 
```
module.exports = {
	context: __dirname + '/app', 
	entry: './index.js',

	output: {
		path: __dirname + '/app',
		filename: 'bundle.js'
	}
}
```
4. Créer *index.js* dans *app*
5. lancer `node_modules\.bin\webpack`
6. Ajouter *bundle.js* à l'index.js
7. npm i webpack-dev-server --save-dev

## REST (Representational State Tansfert)

Format de communication généralement XML ou JSON (pférérence pour JSON en javascript)

```
<div ng-controller="myFirstController as ctrl">
```
 permet d'accéder au controller sous la variable ctrl
 
 ## Directives
 Elements ou attributs html créées pour Angular