
* [Reactive Forms](https://github.com/Venkat5357/materials/wiki/reactiveforms)
* [Routing](https://github.com/Venkat5357/materials/wiki/routing)
Angular Routing:-

Route Configuration:-
* is an array of route objects.
* Each route object inclues a path and other properties.
* path propterty identifies the URL segment or segments for the route.
* Any time the address bar URL changes,the router searches the list looking for a match between the path property and the current URL segments.

How routing works:

* The router's job begins when it sees a change to the url in the address bar.
* The order of routing matters.
* router uses a first match-wins strategy when matching route paths,means that more specific paths should always be before less-specific paths such as wildcard paths.
* redirects cannot be chained.
* redirects are local unless we prefix the URL with a slash.
* when a route is activated the associated component's template is displayed in an outlet.


Directives:-
* RouterLink - ties a clickable HTML element to a route path. When user clicks on the element,the route is activated and the associated component's template is displayed.
* RouterLinkActive - assocaites a style with the active RouterLink.
* RouterOutlet - Defines where to display the template.

RouterModule.forRoot() vs RouterModule.forChild()
* forRoot() 
* declares the router directives,manages our route configuration and register the router service.
* used only once in the application normally when defining the basic application routes.
* by using the forRoot method only once in the application,only one router service is registered.
* forChild()
* declares the router directives and manages our route configuration but it does not register the router service again.
* normally use this method in every feature module.

Route Path Naming Strategies:-
* using common root path names clearly express the relationshipt between the features.

Multiple Router Outlets:-


Navigationg application routes:
* using menu option,link,image or button that activates or navigates to a route.
* user can type the associated URL segment in the address bar after the application URL or use a bookmark to that URL or user click the browser forward or back buttons.

HTML5 URLS vs HASHASH URLS:
* leverages HTML5 history pushState - HTLM5
* Leverages url fragments - HASHbase

Activating route with code
* use Router Service instance to active a route.
* use this.router.navigate(['/welcome']);
* you can use navigateByUrl method - it specifies a complete url path clearing any other passed segments.
* if we use the navigate by URL method, the entire set of URL parameters is replaced with a defined path.
* you may find that you won't use navigateByUrl very often.

Matching routes:
* feature module routes are defined first and then lastly these explicitly defined routes.

Route Parameters:
* Route Paramters are great when a route requires a small amount of data in order to display it's content.

Required Parameters:-
* colon(:) denotes that this is a placeholder for a required parameter. ex:- ( path: 'products/:id')

Reading Route Parameters:
* use ActivatedRoute Service  - basically a one-stop shop for route information.
* ActivateRoute Service provides access to URL segments , Route Parameters, query paramters,route data and more.
* Any component instantiated by the router can inject it's ActivatedRoute service.
* 2 basic ways to read route parameters.
* using acitvateroute service snapshot that provices the initial state of the route including the initial value of the route parameters.
* From Angular 4 you can use snapshot.paramMap.get('id');
* ActivateRoute service also provides a params observable.


* if only the parametes of the URL change, the component is not initialized again.

+ use plus infront to cast to a number. 

Optional Parameters:-
* optional route parameters makes it easier to pass optional or more complex information as part of the route.
* optional paramters are not configured as part of the route configuration.(means it's not involved in matching the route paths for navigation.
* optional parameters are defined in the link parameters array as a set of key and value pairs.
* any optional parameters must always be after any required route parameters in the link parameters array.

Query paramters:-
* to define parameters that work across multiple routes we use query parameters.
* just like optional paramters we use query parameters to pass optimal or complex information.
* unlike optional paramters they can be retained across routing paths.
* like optional paramters query paramters are not part of the route configuration and are not involved with matching route paths.
* by default, the router resets the query paramters during navigation.
* we can preserve the current query parameters using the preserveQueryParams directive in html or preserveQueryParams key when navigating in code.
* from Angular v4 preserveQueryParams was deprecated and repalced with queryParamsHandling.we can set queryParamsHandling to preserve to preserve the current
query parameters or merge to merge the query parameters with any existing query paramters.

Route Resolvers:-
* we can prefetch dynamic data requried for display in a component's template before routing to that component.
* without a route resolver, the component class gets the data after it's initialized.
* with a route resolver, the resolver service gets the data so the template is not displayed untill it has the data it needs.
* using resolver ensures the user don't see partial pages appear when waiting for data retrieval.

Using a route resolver:-
* build and register a router resolver service.
* Next, add the resolve property to the route configuration and assign it to the route resolver.
* read the data from ActivatedRoute service.

Building a route Resolver service:-
* a route Resolver is often created as an angular service.
* we implement Resolve interface and overide resolve method.

Routes Data Property:- 
* A route definition has a data property.
* we can use to pass a fixed object to a route.
* we pass it an object specifying a set of key and value pairs.
* the data defined in the data property cannot change throughout the lifetime of the application.
* to read the data property, we use the same ActivatedRoute service(Ex: - this.route.spanshot.data['pageTitle'];
* Note that we would not use an observable here because by definition the data property is static and won't change.

Child Routes:-
* using child routes, we define a route hierarchy to better organize,encapsulate and navigate through our applcaiton.
* makes it easier to lazy load routes improving the startup performance of the application.
* To display a template for a child route within the parent's template, the parent's template must contain a router-outlet directive.

2-ways to activate a Child Route:-
* Absolute Path (Ex:- <a [routerLInk]="['/products' , product.id , 'edit' , 'info']"><a>
* (or) Relative Path (ex: - <a [routerLink]="['info']">Info</a>

Styling,Animating and Watching Routes:-
*  use routerLinkActive='active' to style the selected Route.

Routing Events:-
watching routing events: (logging to console)
* we add an object as a second argument to the forRoot method after the route definition and set the enableTracing: 'true'.

React to routing events:-
* check images.

Route Guards:-
* canActivate - Guard navigation to a route.
* canActivateChild - Guard navigation to a child route.
* canDeactivate - Guard navigation away from a route.
* canLoad - prevent asynchronous routing.
* resolve - prefetch data before activating a route.

Building a Guard Service:-
* build as an angular service similar to any other service.
* The Guard service provider must be provided at the Angular module level not in a component.

canActivate Guard:-
* checks criteria before activating a route.
* Commonly used to : limit route access to specific users.
* Called when the URL changes to the route and matches the associated route,even if only the route parameters change.

canActivateChild:-
* checks criteria before activating a child route.
* commonly used to - limit access to child routes.
* called when the url changes to the child route.
* key difference between the canActivate guard and the canActivateChild guard is that the canActivate guard will not re-execute if only the child route is changed.

canDeactivate Guard:-
* checks criteria before leaving a route.
* commonly used to check for unsaved changes.
* Confirms leaving an incomplete operation.
* Called when the URL changes to a different route even if the only difference is the route paramters.
* it does not check the guard if the user navigates to an entirely  different site or closes the browser.

Lazy Loading:-
* asynchronous routing, which loads feature modules on request.
* when the user navigates to a route in a lazy loaded module, then the module is downloaded and compiled.
* useful for features that are only accessed ocassionally or only by specific users.
* loads all of the components declared in one specific angular module.
* loadChildren property is specifically for lazy loading.
* with lazy loading we can delay downloading features untill they are requested by the user. this can speed up the initial startup time of the application.

Preparing for Lazy Loading:-
* the features area must be defined in it's onn feature module.
* because lazy loading loads all the components declared in one specific angular module.
* Another requirement for lazy loading is that the routes are grouped as children of a single parent route because lazy loading is configured on the parent route path.
* Feature module must not be imported in any other angular module.

canLoad Guard:- 
* we can use canLoad Gaurd when working with lazy loaded components.
* checks criteria before loading an asynchronous route,so the module won't even be downloaded unless the guard requirements are met.
* commonly used to prevent loading a route if a user can't access it.
* unlike the canActivate the canLoad method cannot access the ActivatedRouteSnapshot or RouterStateSnapShot because the module defining the route is not yet loaded.


Preloading feature modules:- (Eagar Lazy Loading)
*  preloading make sense if we know that the module features will mostly likely be used.
* for application admin features,no preloading may be best.
* Router offer 3 preloading strategies - 
Nopreloading - which is the default,lazy loaded feature areas are loaded on demand when the user navigates to a route configured for lazy loading.
Preload all - which preloads all the lazy loaded feature modules.This tell the router after the initial application startup to immediately load all lazy loaded routes.
Custom - which allows us to define our own preload strategy
* use preloadingStrategy: PreloadAllModules into the forRoot method.


Notes:-
- Use Angular CLI for changing the base path (ng build --base-href /APM/)