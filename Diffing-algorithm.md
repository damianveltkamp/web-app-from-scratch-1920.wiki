## Honourable mention
Thanks to [Thijs](https://github.com/iSirThijs/web-app-from-scratch-1920) for all the help he provided with coming up with solutions on writing this VDOM, he has been of great help so check him out.

## Resources used to build this virtual dom

* [Building a simple vdom from scratch](https://dev.to/ycmjason/building-a-simple-virtual-dom-from-scratch-3d05)
* [Create your own virtual dom to understand it pt.1](https://medium.com/@aibolkussain/create-your-own-virtual-dom-to-understand-it-part-1-47b9b6fc6dfb)
* [Create your own virtual dom to understand it pt.2](https://medium.com/@aibolkussain/create-your-own-virtual-dom-to-understand-it-part-2-c85c4ffd15f0)

## Updating components
I have explained how to create [virtual elements and components](https://github.com/damian1997/web-app-from-scratch-1920/wiki/Virtual-Dom) on this page, here i mentioned that the components extend a basecomponent that has a setState method. This method will call a updateComponent function that in turn calls the diffing algorithm to update the components virtual dom.

```javascript
export function updateComponent(component) {
	let virtualComponent = component.createVirtualComponent(component.props, component.state)
	component.base = diff(component.base, component.virtualElement, virtualComponent)
}
```

So now when the state of the App is updated we want the DOM in our browser to change to represent the new state of the app. So we have to see what the difference between the new virtual DOM and the old virtual DOM is.

We call our diffing function and want to get the $element (wich is the base of the component) and we want the oldVirtualElement and newVirtualElement aswel as the parent

```javascript
export function diff($element, virtualOldElement, virtualNewElement, parent) {
	if(virtualNewElement === undefined) {
		$element.remove()
		return undefined
	}
}
```