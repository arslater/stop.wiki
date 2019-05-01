## Using Bootstrap ## 
 * TO USE BOOTSTRAP YOU MUST
1. Install it with <code npm> npm install bootstrap </code> IN THE DIRECTORY THAT YOUR PROJECT IS IN!
2. Make sure your ``index.html`` file looks like [this](https://user-images.githubusercontent.com/31708823/57044361-e74d4200-6c59-11e9-8444-78e2ab15edb3.png).

More specifically, You want to make sure that you have the following line in your <code html>\<head\></code> section:
```html  
<link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.3.1/css/bootstrap.min.css" integrity="sha384-ggOyR0iXCbMQv3Xipma34MD+dH/1fQ784/j6cY/iJTQUOhcWr7x9JvoRxT2MZw1T" crossorigin="anonymous"> 
```

And these lines somewhere in your <code html> \<body\> </code> section.

```html
<script src="https://code.jquery.com/jquery-3.3.1.slim.min.js" integrity="sha384-q8i/X+965DzO0rT7abK41JStQIAqVgRVzpbzo5smXKp4YfRvH+8abtTE1Pi6jizo" crossorigin="anonymous"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/popper.js/1.14.7/umd/popper.min.js" integrity="sha384-UO2eT0CpHqdSJQ6hJty5KVphtPhzWj9WO1clHTMGa3JDZwrnQq4sF86dIHNDz0W1" crossorigin="anonymous"></script>
<script src="https://stackpath.bootstrapcdn.com/bootstrap/4.3.1/js/bootstrap.min.js" integrity="sha384-JjSmVgyd0p3pXB1rRibZUAYoIIy6OrQ6VrjIEaFf/nJGzIxFDsf4x0xIM+B07jRM" crossorigin="anonymous"></script> 
```
Additional information can be found on the [official bootstrap site](https://getbootstrap.com/docs/4.3/getting-started/introduction/).

Bootstrap helps with structuring the app and handles things likes positioning on pages.
There is a feature called the Bootstrap Grid that handles a lot of the restructuring and sizing of the page. A good visualization can be found [here](https://mdbootstrap.com/education/angular/agenda-app-2-bootstrap/). Which is from the tutorial that I followed. 

## Passing data using <code ts> \<ng-content\> </code>
Throw a <code html> \<ng-content\>\</ng-content\> </code> in your component's html file to have it be able to share information that is in the ``app.component.html`` file. 

For example, if your ``thing.component.html`` file looks like
```html
<ng-content></ng-content>
```
You can pass data to it via invoking it in your ``app.component.html`` file like so:
```html
<app-thing>pass data</app-thing)
```