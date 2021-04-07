In this documents, we define the programming rules used for GeekyStore.

## Rules
1. **Routes:** 
* Routes must be declared and named on the web.app file and have its respective http method. 
* No route might be called without the route() helper method that brings Laravel. 
* All routes should be written as follows:
`Route::HTTPMETHOD('webPath', 'ControllerABSPATH@method')->name('object.method');`
2. * **Controllers:** 
* Controllers should have methods for all the user functionality on the web app. 
* Sessions and Models related actions might be handle within them. 
* There must be a Controller per Model created and might extend from Controller.
* All user restrictions and Middlewares used migth be declared inside the Controller construtor.
* Controllers should be written as follows:
`CLASS name extend Controller
{
    //Your code inside the controller.
}`
3. **Models:**
* Models must handle just the data related to it.
* All attributes must have its respective get and set methods.
* All Models might extend from Model.
* They must handle relationships with other models
* Models must be named as nouns representative of the actual object that it will simulate.
* There must be a migration (database table) per Model created.
* Models must be written as follows:
`CLASS name extends Model
{
    //Your code inside the model
}`
4. **Views:** 
* Views must use Blade statements.
* Views must always use html character protection when code is inserted.
* Views must be divided by files, depending on its functions and respective associated Controller.
* Views must not have flat text inserted. It must all come from the language functionality or the controller.
* Post and Delete methods must use '@csrf' and in the case of Delete, they must have '@method('DELETE')'.
* All views must extend form 'layout.app'.
* Views files must be named as foolows:
`viewName.blade.php`
5. **Others:** 
* PHP closing tag must never be used.
* Every member must work in a branch named after the functionality that they develop and when done, they might made a pull request to the development branch, from which they will pull for new changes.