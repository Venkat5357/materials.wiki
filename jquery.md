* difference between onload() and document.ready()?
* Ans: Document.ready function to prevent any jQuery code from running before the document is finished loading (is ready) but onload function is called when DOM and Images are loaded on the page.In a page, we can have only one onload function but we can have more than one document.ready function
* body onload() occurs after Loading the document's DOM AS WELL AS RESOURCES(images etc.) but $document.ready() event occurs JUST AFTER LOADING THE DOM.

* difference between find and children methods?
* Find method is used to find all levels down the DOM tree but children find single level down the DOM tree.

* width() vs css(‘width’)?
*  difference in .css(‘width’) and .width() is the data type of value we specify or return from the both functions.
*  In .css(‘width’) we have to add “px” in the width value while in .width() we don’t have to add.

difference between $(this) and ‘this’ in jQuery?
* this and $(this) references the same element but the difference is that “this” is used in traditional way but when “this” is used with $() then it becomes a jQuery object on which we can use the functions of jQuery.

*  jQuery Selector is a function which makes use of expressions to find out matching elements from a DOM based on the given criteria.(ex: selectors start with the dollar sign and parentheses - $()).
* $() is a synonym of jQuery() function.
* attr() method can be used to fetch the value of an attribute from the first element in the matched set.
* prop() - used to fetch the value of a property from the first element in the matched set.

attributes vs properties?
* Attributes carry additional information about an HTML element and come in name=”value” pairs. You can set an attribute for HTML element and define it while writing the source code. 
* Property is a representation of an attribute in the HTML DOM tree. once the browser parse your HTML code ,corresponding DOM node will be created which is an object thus having properties.
* attr() gives you the value of element as it was defines in the html on page load. It is always recommended to use prop() to get values of elements which is modified via javascript/jquery , as it gives you the original value of an element's current state. 
* attributes do not change and always carry initial(default) values where as properties can change and returns the current value.

*  attr(name, value) method can be used to set the named attribute onto all elements in the wrapped set using the passed value.
* removeAttr( name ) method can be used to remove an attribute from each of the matched elements.
* removeClass(class) method remove all or the specified class(es) from the set of matched elements.
* JQuery .each() function is used to loop through each element of the target JQuery Object.
* JQuery size() and JQuery.lenght both returns the no.of element found in the object.But,jquery.lenght is faster than size() because size() is a method and length is a property.

* three types of selectors in jQuery (CSS Selector, Xpath Selector ,Custom Selector.
* methods used to provide effects (show(),hide(),fadeIn(),fadeOut(),Toggle().
* four parameters used for jQuery Ajax method
The four parameters are
URL – Need to specify the URL to send the request
type – Specifies type of request(Get or Post)
data – Specifies data to be sent to server
Cache – Whether the browser should cache the requested page
* $(document).ready() function. Everything inside it will load as soon as the DOM is loaded and before the page contents are loaded.