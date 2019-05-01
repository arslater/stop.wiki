## Architecture ##
When you run the command
`ng new name-of-project`
You get the [following files and structure.](https://user-images.githubusercontent.com/31708823/56324492-83f1e900-615e-11e9-9bbd-e36bd11691a9.png)

But what file does what thing? Before the breakdown of each item, it's important to know that Angular is a framework that is comprised of a series of **NgModules**. Each, of which, provide a compilation context for individual **components**.

Basically speaking, Angular is constructed in a very modular way. To generate a new **component** a new **NgModule** is created that contains all of the specific information related to that instance. 

An Angular app always has 1 root module (this is what is generated when you create a new Angular app). This root module is what enables bootstrapping. 

#### node_modules/ ####
* Contains all of the libraries for building Angular
#### src/ ####
* This is where the source code of the webapp is. Really everything that you do as far as "coding" is done within this folder.
#### src/assets/ ####
* This is where you put images, etc, that are relevant to the project. 

#### src/styles.scss ####
* Contains the global css styles for the whole app.

#### angular.json ####
* Contains the configuration of the app.

#### src/app/ ####
* This contains all of the source code related to the webapp. It is already populated with the following files after creating the project (INSERT COMMAND FOR THAT HERE!!)
* All of the files that are prefaced with a **app.** are WEBAPP components 
#### src/app/app.component.scss ####
* This is the root module (we can tell because it is prefaced with **app**)
* This contains the CSS styles for the component
#### src/app/app.component.html ####
* The html page that your app starts on.
* This starts as a "template" of the component
#### src/app/app.component.spec.ts ####
* Conventionally, this contains the tests of the component
#### src/app/app.component.ts ####
* This is written in **typescript**
* Contains the logic of the module
#### src/app/index.html ####
* The main file of the app
* Contains the <code html>\<app-root>\</app-root></code> tags which generate the app. 

### To "Run" Your Webapp ###
The command to run your webapp is **ng serve -o** where the ''-o'' just means to show the output of the command. To just run it in the background, you can omit the -o.
* Getting a whole bunch of "red" and error messages? Try running **npm install** to make sure that you've installed all the needed modules for your project. Then try running the **ng serve -o** command. 

## What are all these things? ##
### Component? ###

#### What it is ####
* Think of as small pieces of something that are independent of eachother; ie) they can operate without eachother.
* The first [tutorial](https://mdbootstrap.com/education/angular/getting-started-2-components/) gives a really good example of how components interact with each other. 
* There can be a main component that has "child" components that inherit properties from it. 
* It's important to make generic components, so that they can be used in several places in the app.

### What it has ###
* Each component has it's own folder which contains...
  * Component Logic [**NAME-OF-COMPONENT.ts**]
  * Component Template [**NAME-OF-COMPONENT.html**]
  * Component Styles [**NAME-OF-COMPONENT.scss**]
  * Component Tests [**NAME-OF-COMPONENT.spec.ts**]
  * App.module Code [**NAME-OF-COMPONENT.module.ts**]
* And note, each of these files are prefaced with the name of the component -- not literally "NAME-OF-COMPONENT".
* More data about the specifics can be found in the "what does it do?" section below
### How do I create It? ###
* The command to create a component is <code ng>ng generate component NAME-OF-COMPONENT </code>
* This creates/generates a component(with it's own folder!) with all of the files specified in the "What it Has" section, above.
### What does it [they] do? ###
* Each component is comprised of 4 files, each contianing all of the code specific for that component. They are as follows.
#### *.component.ts ####
```ts
        /* Part 1: Imports */
        import { Component } from '@angular/core'
        
        /* Part 2: Metadata */
        @Component({
            selector: 'app-root',
            templateURL: './app.component.html',
            styleUrls: ['.app.component.scss']
         })
         
         /* Part 3: Class */
         export class AppComponent {
             title='app';
         }
```
* Consists of 3 parts: Imports,  metadata and class. 
* At the top of the file you'll see <code ng> import { Component } from '@angular/core';</code> This is importing the ``Component`` from the Angular library; it's REQUIRED to make our Component work. 
* ``Component`` is a **decorator**, meaning that it provides configuration metadata that determines how the component should be handled at runtime. 
* If you want to use other components within this component, then this is where you would import them.
* Metadata: specified by the <code ng> @Component</code> decorator, this allows us to speicify the metadata, containing a few parameters
    * ``selector``: contains the name of the tag that can be used to create this component. So if you wanted to CALL this component in the html, you would have the following in the ```<body>``` tags: ```<app-root></app-root>``` Or whateveris on the right side of selector. 
    * ``templateUrl``: Contains the REALTIVe URL/path to the html template (``app.component.html`` file)
    * styleURL: contains the array of CSS styles to be used for styling the component or a path to the external file (``app.component.scss`` file )
 * Class: Contains the attributes and functions for the component. The logic of what the component does is located in here.
#### *.component.html ####
 * Responsible for viewing the component. Contians the html "scaffolding"
#### *.component.scss ####
 * The pretty css stuff is stored here.
#### *.component.spec.ts ####
 * Component tests are located here.
#### *.component.module.ts ####
 * When first creating the Component, you have the file 'app.modile.ts'
 * This file gets bootstrapped when the application runs
 * THIS FILE IS ONLY REQUIRED FOR THE APP COMPONENT. 
## Resources ##
[Architecture](https://angular.io/guide/architecture) <br>
[Angular tutorial that I followed](https://mdbootstrap.com/education/angular/getting-started/)