Welcome to the Angular-Academy wiki!

Angular - Udemy training


Lesson 1 - set up

Install angular cli, nodeJs
Create a folder where our project at.
Cd to that folder using cmd
commands:
ng new + project name --no-strict
would you like to add angular routing? NO
CSS
done

Next:
cd to the project recently created
ng serve
default http://localhost:4200/

para abrir un proyecto desde el cmd:
cd hasta carpeta del proyecto
ng serve (para levantar proyecto)


ONCE YOU ARE IN THE FOLDER IN VSCODE
Files:
CSS: styles
HTML: where we display our staff
TS: our logic

INSIDE THE TS FILE
@Component({
selector: 'name of the component' 
template/templateUrls: asignado al file de HTLM o tambien se puede escribir codigo html entre ``
styles/stylesUrls: asginado al file CSS y tambien se puede escribir codigo directamente entre ``
})
-----
encapsulation: ViewEncapsulation. :
None: desactiva el view encapsulation
ShadowDom: ??

SELECTOR if you put the name inside [] lo convierte en un atributo y cuando se lo llame en el htlm va a romper si esta dentro de <>, habria que llamarlo dentro de un div, ej: <div name></div>
SINO tambien se o puede instanciar como una clase, '.name' y despues para llamarlo sera <div class="name"></div>
IGUAL SE SUELE USAR COMO EN EL PRIMER EJEMPLO @Component

directive [(ngModel)]="x"
le dice a angular que vea lo que se esta ingresando y guarda ese nuevo input en la variable
Para que funcione el ngModel hay que importarlo  en el file app.module.ts
despues en la parte donde dice imports, tambien hay que agregarlo para que lo reconozca

MAIN.TS es el primer file que compila
app.module.ts == para agregar un componente hay que importarlo aca si o si, no olvidar

PARA CREAR ALGO NUEVO CON ANGULAR CLI >>> NG GENERATE COMPONENT + NAME (ng g c + name | es lo mismo) eso te crea una carpeta nueva con css,htlm,ts y spec (que es para testing)

DATABINDING
TS ----- HTML
TS >>> HTML = Output Data:
String Interpolation ( {{data}} ) (outside de <>here</>) for plain text
Property Binding ( [property]="data" ) (inside the tags) if you want to change something

TS <<< HTML = React to (User) Events
Event Binding ( (event)="expression" )
For events, you don't bind to onclick but only to click (=> (click)).
para buscar:  your_element properties | your_event events 
$event es la variable que va a recibir el evento sea el dato que sea >>> to fetch data de input

COMBINATION OF BOTH Two-Way-Binding ( [(ngModel)]="data" )
insted of  (event)="expression" just put  [(ngModel)]="data" | the ngModel == event that we expect and the data variable

DIRECTIVES = intrucciones en el DOM
Structural directive
*ngIf = se espera un resultado false o true
*ngIf="data"
Se usa por ejemplo si despues de una accion, quiere que aparezca el texto. (dentro de un tag tho)
Para agregar un ELSE: *ngIf="data; else OtraData"
<ng-template #OtraData >
<p>texto que quiere que aparezca</p>
</ng-template>
Tambien se puede hacer el else con un ! en la variable del  ngIf
*ngFor="let variable of array name" se crea una variable dentro OF variable de la array
<p *ngIf="serverCreated; else noServer">Server was created, server name is {{serverName}}</p>

Attribute Directive
cambia el estado no cambia el dato
[ngStyle] ="{backgroundColor: funcion que cambia de color en .ts}"
[]señala que se quiere bindiar a una propiedad, dinamicamente change de css itself

[ngClass]="{online: serverStatus ==='online'}"
change css classes dinamicamente

ngSwitch
< div [ngSwitch]="value">
<p *ngSwitchCase="value">


MODELS.TS:
clase de objeto, donde le instanciamos todas la propiedades, tiene un constructor que tiene como parametro el tipo de dato y la  propieda y se le asignan dentro de la funcion.
export class Ingredient{
    public name: string;
    public amount: number;

    constructor(name: string, amount: number){
        this.name = name;
        this.amount = amount;
    }
}

@Input('ALIAS') :
Para que se puedan usar elementos de componentes externos. Hay que importarlo en el file.
getting something passing in the component
Si se le pone alias, se lo va a reconocer desde afuera solo con el alias, si no tiene alias se lo reconoce por el nombre de la variable.
RECIBE

EventEmitter=te permite emitir tus propios eventos.
creas una variable del evento que quieras recibir con = new EventEmitter<tipo de dato>();
despues en la funcion donde uses ese evento va: this. variable del evento. emit(dato):

@Ouput('ALIAS'):
Pasa las propiedades a los otros componentes.
passing somthing out of the component
Si se le pone alias, se lo va a reconocer desde afuera solo con el alias, si no tiene alias se lo reconoce por el nombre de la variable.
MANDA para afuera

COMO FUNCIONA @INPUT(), CUANDO LE PONES ESO ENFRENTE DE UNA VARIABLE LUEGO PARA LLAMARLO DESDE OTRO COMPONENTE HIJO VA [ACA]="". Example: *ngFor="let recipe of recipes"
        [recipe]="recipe">

@ViewChild('serverContentInput', {static: true}) serverContentInput: ElementRef;
If you DON'T access the selected element in ngOnInit (but anywhere else in your component), set static: false instead!

SERVICES : 
stateless object y tiene some usefull functions, estas funciones se pueden invocar desde cualquier componente.

Adding services:
Se crea service.ts file
Injectable()
component: constructor (private data: service)
provicers: [service] //SOLO SE USA CUANDO QUIERE UN SERVICIO PARA ESE COMPONENTE NADA MAS
ngOnIni (){ call it from here}
app.module.ts: @ngModule, hay que iportarlo aca
SI SE IMPORTA EN EL APPMODULE, ESTE AFECTA A TODA LA APP
SI SE IMPORTA EN EL APPCOMPONENT, ESTE AFECTA A TODOS LOS COMPONENTES MENOS LOS OTROS SERVICIOS

Si se agrega en el APPMODULE no es necesario importarlo en providers de los otros componentes.
Para injectar un servicio dentro de otro hay que agregar el CONSTRUCTOR(private dato: service) y INJECTABLE()

Angular entiende los servicios, si un componente padre tiene tal servicio luego los componentes hijos sabran usar este servicio
@Injectable() >>> hace referencia que es injectable por otro servicios, se le agrega al servicio que sea inyectar algo no al que queremos injectar. EL QUE RECIBE, only if you wait to get something injected



LYFECYCLE
cada vez que se crea un nuevo componente
ngOnInit: called once the component is initialized.
run after the constructor.
ngOnchanges(changes: SimpleChanges): se ejecuta multiples veces, al comienzo y cada vez que un bounded property changes. cuando recibe nuevos valores.
ngDoCheck: called during every change detection run. se ejecuta cada vez que angular checkea algo (cada vez que hay una accion).
ngAfterContentInit: called after content (ng-content) has been projected into view. se ejecuta por cada ng.content que haya en el html
nfAfterView: once our component finished initialized.
ngAfterViewChecked: called every time the view and child view have been checked.
ngOnDestroy: called once the component is about to be destroyed. (por ejemplo con los objetos observables, cuando no esta en uso se destruye (cuando salis de la vista) pero este permanece en memoria, cuando se vuelve al componente que se destruyo, se creara uno nuevo(ej: subcripcion) pero cuando se sale del componente esa subcripcion vivira en la memoria, hasta que unsubscribe)

ROUTES:
In appModule:
const appRoutes: Routes = {
    {path: 'name of the path', component: Component}
}
imports: [
RouterModule.forRoot(appRoutes)
]

Para llamarlo en html
<router-outlet></router-outlet> // señala todos los routers existentes.
para que redirecciones dentro de un <a href="/name of the path"> // this is not the correct way cause it reload the page every time you click on the links

correct way:
dentor de un <a routerLink="/name of the path">
[routerLink]="['/name of path','/second path']" // property binding, para varios routers?¿
sin el / delante del path lo que hace es que la app va a querer agregar ese path sin / a donde estes parado en ese momento (esto pasa dentro de componentes hijos, asi que en el componente principal se puede poner sin el / pero depsues dentro de los hijos se le tiene que agregar)
routerLink="..name of path" para retroceder hasta tal

Darle styles:
routerLinkActive="active" //al hacer click en una solapa marca la misma y muestra como que estas en esa vista
[routerLinkActiveOptions]="{exact:true}" // se va a activar SOLO si tiene el exact path name

Proggramabily router:
html file
(click)="onLoadServer()"
en el componente donde quieras tener la logica
contructor(private router: Router){}
example:
onLoadServer(){
this.router.navigate('/name path')} // para navegar a cualqueir vista

para que sepa que es relativo a este place
constructor(private route: ActivatedRoute)
this.router.navigate(['name path'], {realtiveTo: this.route})

Como pasar el ID de algo cuando haces click: DYNAMIC
const appRoutes: Routes = {
    {path: 'name of the path/:id', component: Component}
en el file donde este el id
constructor(private route: ActivatedRoute){}
----
const appRoutes: Routes = {
    {path: 'name of the path/:id/:name', component: Component}
este tiene dos parametros, en el URL va a mostrar path/id/name del id

ngOnInit(){
   this.user = {
      id: this.route.snapshot.params['id'], << este id es el mismo    que se le pasa en el path: 'name path/:id'
      name: this.route.snapshot.params['name']
}
}

Fetching parametros directamente
ngOnInit(){
   this.route.params
      .subscribe(
       (params: Params) => {
          this.user.id = params['id'];
          this.user.name = params['name'];
       });
}
Observable object: que saben que pueden tener un cambio en el futuro pero no sabemos cuando, ni como, ni por quien entonces un objeto observable es algo que espera a que pase algo en el futuro and then ejecuta el codigo cuando pase sin tener que esperar por el ahora
subscribe: se utiliza para actualizar nuestros parametros o reaciconar ante cambios y actualizar la pagina si estamos en esa pagina

Passing Query Parameters and Fragments:
Query parameters: parametros separados por un ? podemos unir varios querys con un &, los # para saltar a un lugar especifico de la app.

Ejemplo:
const appRoutes: Routes = [
{path: 'name path/:id/edit', component: componente que se refiere}];

En el HTML
[routerLink]="['/name path', 5, 'edit']"
[queryParams]="{allowEdit: '1'}" //key value
fragment="loading".

En donde aparece el boton:
funct(id: number){
       this.router.navigate(['/name path', id, 'edit'], {queryParams:        {allowEdit:'1'}, fragment: 'loading'});
}

How to recuperar esa informacion:
this.route.queryParams.subscribe();
this.route.fragment.subscribe();

Nesting child routes:
const appRoutes: Routes = [
{path: 'users', component: componente, children: [
     {path: ':id', component: componente},
     {path: ':id/edit', component: componente}
]}
];
para llamarlo en el html, reemplazar el llamado al componente con <router-outlet>

How to conservar navigation querys:
this.router.navigate(['name path'], {realtiveTo: this.route, queryParamsHandling: 'preserve'}) // si se usa merge, hace que se fusionen nuestros parametros con los nuevos que agreguemos, el preserve se asegura que los viejos se sobreescriben sobre los nuevos entonces conserva los viejos

PAGE NOT FOUND:
crear un componente para este file
en AppModule, agregar example:
{path:'not-found', component: PageNotFoundComponent},
{path:'**', redirectTo:'/not-found'} // el ** hace referencia a cualquier campo que se ingrese por la url y no se encuentre en el proyecto. ES IMPORTANTE AGREGARLO AL FINAL DE TODAS LAS RUTAS PORQUE SINO SE PISA CON LO DEMAS Y SIEMPRE VA A REDIRIGIR A ESE COMPONENTE

side note:
{ path: '', redirectTo: '/somewhere-else', pathMatch: 'full' }
usar pathMatch:'full' para que te redireccione solo cuando el path este vacio.

FILE DE ROUTES:
En vez de agregar todo el el AppModule, se crea un file externo app-routing.module.ts dentro se agrega la 
const router: Routes = [
{path, component}
] de todos los que se habian agregado y se agrega un

@ngModule({
imports: [
RouterModule.forRoot(router)
],
exports: [RouterModule] // qué es lo accesible de este modulo que se quiere acceder desde otro modulo?
})

este file se agrega en el imports de AppModules.

Guards: control access

se crean como services files, example:

auth-guard.service.ts
@Injectable()
export class AuthGuard implements CanActivate {
   constructor(private authService: AuthService, private router: Router) {}

   canActivate(route: ActivatedRouteSnapshot, state:  RouterStateSnapshot) // todo se importa desde @angular/router
: Observable<boolean> | Promise<boolean> | boolean {
          return this.authService.isAuthenticated().then(
                (authenticated: boolean) =>{
                    if (authenticated){
                        return true;
                     } else {
                        this.router.navigate(['/']);
}});}}

auth.service.ts
export class AuthService {
loggedIn = false;

isAuthenticated(){
const promise = new Promise(
     (resolve, reject) => {
          setTimeout(()=>{
             resolve(this.loggedIn);
          },800);
});}

login(){
     this.loggedIn = true;
}

logout(){
     this.loggedIn = true;
}
}

PARA IMPLEMENTAR EL GUARD CREADO, SE TIENE QUE IR AL PATH DONDE SE REQUIERA ESE PERMISO
{path:'servers', canActivate: [AuthGuard] , component: componente} // recordar que si se lo pone en algun componente padre este va a afectar a los componentes hijos

COMO AGREGARLO SOLO A UN COMPONENTE HIJO?
export class AuthGuard implements CanActivate, CanActivateChild {
   constructor(private authService: AuthService, private router: Router) {}

canActivateChild(route: ActivatedRouteSnapshot, state:  RouterStateSnapshot): Observable<boolean> | Promise<boolean> | boolean{
        return this.canActivate(state,route);
}
{path:'servers', canActivateChild: [AuthGuard] , component: componente} //Esto afecta solo a los componentes hijos por mas de que se lo agregues en path del padre

COMO HACER PARA CHEQUEAR QUE DESEA SALIR DEL PATH:
crear service file.

example: //NO CONTIENE ARGUMENTOS, SINO ES COMO DEBE ESTAR EXPLAYADA LA INFO
export interface canComponentDeactivate{
canDeactivate: ()=> Observable<boolean> | Promise<boolean> | boolean {
}

export class canDeactivateGuard implements CanDeactivate<CanComponentDeactivate>{
     canDeactivate(component: CanComponentDeactivate,   currentRoute: ActivatedRouteSnapshot,
       currentState: RouterStateSnapshot,
        nextState?: RouterStateSnapshot): Observable<boolean> |       Promise<boolean> | boolean {
        return component.canDeactivate(); //component hace referencia al componente en el que estemos en ese momento
}}}

para usarlo, se lo agrega en el path del router
{path:'servers' , component: componente, canDeactivate: [nombre del service del canDeactivate]}
tambien es necesario agregarlo en el AppModule | providers: []

 ALSO EN EL COMPONENTE DONDE SE LO AGREGO EN EL PATH (se agrega en el export class bla bla implements OnInit, canComponentDeactivate )
canDeactivate(): Observable<boolean> | Promise<boolean> | boolean {
ACA VA EL ACTUAL LOGIC
if (!this.allowEdit){
    return true;
}
if ((this.serverName !== this.server.name || this.serverStatus !== this.server.status) && !this.changesSaved){
      return confirm('Do you want to discard changed?')
} else {
      return true;
}}

PARA DESPLAYAR UN MENSAJE DESDE EL PATH
{path: 'name', component: componente, data: {message: 'MENSAJE QUE SE QUIERE MOSTRAR' } }

y en el ts del componente, agregamos:
ejemplo:
errorMessage: string;
constructor (private route: ActivatedRoute){}

ngOnInit(){
this.errorMessage = this.route.snapshot.data['message']
} // hace referencia al campo donde agregamos el path ESTO ES ESTATICO
----
ngOnInit(){
     this.route.data.subscribe(
        (data: Data) => {
            this.errorMessage = data['message']
}); //ESTO ES DINAMICO

DISPLAY BEFORE LOADING THE ROUTE
RESOLVER (resolving dynamic data)
ejemplo:
creamos archivo server-resolver.service.ts

interface Server {
   id: number;
   name: string;
   status: string;
}
@Injectable()
export class ServerResolver implemets Resolve<Server> {

  constructor(private serversService: ServersService) {}

  resolve(route: ActivatedRouteSnapshot, state: RouterStateSnapshot): Observable <Server> | Promise<Server> | Server {
    return this.serversService.getServer(+route.params['id']);
}}} (el + indica que viene un numero)

este file se lo tiene que agregar a providers en el AppModule

y en las rutas
{path: 'name of path', component: componente, resolve: { server: ServerResolver }} // todo el file de resolver se guarda en el objeto server.

en el componente donde se lo usa:
ngOnInit(){
    this.route.data.subscribe(
        (data: Data) =>{
        this.server = data['server']; // aca tiene que ser el objeto que se instancio en el path
});}

Si hay problemas con el navegador, usar {useHash:true}

@ngModule(
imports: [
    RouterModule.forRoot(appRoutes, {useHash:true} )
])

DUDAS:
como agregar mas de un path en el @Component - Selector
