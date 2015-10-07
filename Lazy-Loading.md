With the help of `webpack` and `ocLazyLoad`, you can easily bundle your app by component, loading only what is needed when it is needed. Consider an alternative `home.js`

```js
import angular from 'angular';
import uiRouter from 'angular-ui-router';

let homeModule = angular.module('home', [
  uiRouter
])

.config(($stateProvider, $urlRouterProvider, $compileProvider) => {
  $urlRouterProvider.otherwise('/');

   $stateProvider
    .state('home', {
      url: '/',
      template: '<home></home>',

      // Lazy load homeComponent
      resolve: {
        loadComponent: ($q, $rootScope) => {
          let deferred = $q.defer();

          // Webpack will define a code-split point for all requires in this callback
          // This will effectively bundle this entire module into a single file
          // that only gets downloaded when this state is transitioned to
          require.ensure([], function(require) {

            // Require our modules
            // This replaces the `import` statements from above
            let component = require('./home.component');

            // Register the component so the template recognizes it
            $compileProvider.directive('home', component);

            // Continue the state transition
            deferred.resolve();

          }, 'home') // Name our bundle. Need to change webpack config output.filename = '[home].js'

          return deferred.promise;
        }
      }
    });
});

export default homeModule;
```