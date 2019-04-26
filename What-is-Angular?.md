## Architecture ##
When you run the command
`ng new name-of-project`
You get the [following files and structure.](https://user-images.githubusercontent.com/31708823/56324492-83f1e900-615e-11e9-9bbd-e36bd11691a9.png)

But what file does what thing? Before the breakdown of each item, it's important to know that Angular is a framework that is comprised of a series of **NgModules**. Each, of which, provide a compilation context for individual **components**.

Basically speaking, Angular is constructed in a very modular way. To generate a new **component** a new **NgModule** is created that contains all of the specific information related to that instance. 

An Angular app always has 1 root module (this is what is generated when you create a new Angular app). This root module is what enables bootstrapping. 

#### node_modules/ ####
* Contains all of the libraries for building

#### app.component.css ####
* This is the root module (we can tell because it is prefaced with **app**)
* In general, component 
#### app.component.html ####
* The html page that your app starts on

### To "Run" Your Webapp ###
The command to run your webapp is **ng serve -o** where the ''-o'' just means to show the output of the command. To just run it in the background, you can omit the -o.
* Getting a whole bunch of "red" and error messages? Try running **npm install** to make sure that you've installed all the needed modules for your project. Then try running the **ng serve -o** command. 


## Resources ##
[Architecture](https://angular.io/guide/architecture) <br>
[Angular tutorial that I followed](https://mdbootstrap.com/education/angular/getting-started/)