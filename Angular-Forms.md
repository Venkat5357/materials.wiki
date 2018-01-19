Angular Forms:- 

Form Building Blocks:-
* FormGroup - tracks the value and state of a group of form controls.
Benifits of FormGroup:-
* Match the value of the form model to the data model.
* Check touched,dirty and valid states of a group of elements.
* watch changes for group of elements.
* perform cross-field validatio,comparing the values of the elements in the group.

* FormControl - tracks the value and state of an individual input element.

FormArray: - 
* is simply a group of FormControls or FormGroups that are conceptualized as an array.
* unlike a FormGroup,they are accessed by index instead of by name.

FormBuilder:-
* is a class we can use when building Reactive forms to create the form control from a configuration.
* think of it as a factory that creates FormGroups and FormControls for us.
* shortens the boilerplate code required to create an instance of the root FormGroup and associated formControls and nested FormGroups.
* provided as a service,so we access the FormBuilder instance using dependency Injection.



Notes:- 
* A form itself is managed as a form group.
* FormGroups themselves can be nested within other FormGroups.

Form Model:-
* is a datastrucute that represents the HTML form.
* FormModel retains form state,such as dirty and valid.
* it retains the user's entries and it's value property.
* Angular automatically generates the FormModel.

Predefined form and input element states

ValueChanged - 
- pristine - if the value is unchanged,the state of the input element is pristine.
- dirty - - if the value is unchanged,the state of the input element is pristine.
* if all input elements on a form are pristine,then the form itself is pristine.
* if any input element on the form is dirty,then the form state is dirty.

Validity:-
* valid
    * the input element state is valid if it passes all defined validation rules.
    * the form itself is valid if all input elements on the form are valid.
* errors
* validation errors are addes to an errors collection.

Visited:-
* the below states define whether the user has visited an input element.
* touched - means the user has set focus into the input element, and then left the input element.
* untouched - means the user has not set focus into the input element, and then left the input element.
* A form is touched if any input element has been touched.
* these visited states are useful to prevent displaying the required validation error message untill the user has had a chance to enter something.

Update Input Elements from Component Class :-
* Use setValue and patchValue 

setValue : - 
* use setValue to set the value of every FormControl in the form model.
* setValue requires that we set the value of every FormControl in the formModel  or we get Exception.
patchValue:- if we want to set a subset of the values,we use pathValue instead.

Validation:-
* 

* Trick to Cross-field validation is to define a nested FormGroup for the FormControls that are valid together.

Reacting to Changes:-
* using Reactive forms we can easily watch for any changes hapenning to a FormControl or a FormGroup.
* Both FormGroup and FormControl have a valueChanges property emits events on value Changes.
* valueChanges is an Observable<any>.
* we subscribe to the observable to watch the events.
* Similarly, there's a statusChanges property that emits events on validation changes.


