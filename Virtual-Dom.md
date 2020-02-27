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
}
```

First thing what we need to check is if there are any new elements and if there is no we can just remove that element.
```javascript
// There are no new elements so they can be removed	
	if(virtualNewElement === undefined) {
		$element.remove()
		return undefined
	}
```

If there is a new element we go on to check if the new element and old element are of type string. If that is true we check if the value is the same or not.
```javascript
if(typeof virtualNewElement === 'string' || typeof virtualOldElement === 'string') {
	// Check if the string is same as old string
	if(virtualOldElement !== virtualNewElement) {
		let $newNode = renderElementToHTML(virtualNewElement)
		$element.replaceWith($newNode)
		return $newNode
	} else return $element
}
```

What happens in the above pice code when the elements are not of the same value is that there will be a creation of a new HTML element and the previous node will be replaced by the new node.

But there is another case we need to catch and that is when both elements are of a different type. When the elements are of different types you can just render the new virtual element to html and replace the old note, but there is 1 more possibility and that is that the new virtual element is a function (component) we then need to create that component and give it a base and virtualOldelement that can be used when the component gets updated later. We then just replace te old node with the new node and thats done.

```javascript
// Both elements are of a different type
if(virtualOldElement.tagName !== virtualNewElement.tagName) {
			
	// element is a component
	if(typeof virtualNewElement.tagName === 'function') {
	        const component = new virtualNewElement.tagName(virtualNewElement.props)
		const virtualComponent = component.createVirtualComponent(component.props, component.state)
		let $newNode = renderElementToHTML(virtualComponent)

		component.base = $newNode
		component.virtualOldElement = virtualComponent
		$element.replaceWith($newNode)
		return $newNode
	}
			
	// Replace old element with new element
	let $newNode = renderElementToHTML(virtualNewElement);
	$element.replaceWith($newNode);
	return $newNode;

}
```

## Not quite done yet
You might have noticed that we have not done anything with attributes or children of the elements. Thats true so we need to write a diffing script for those aswel.

### Attribute diffing
To see the difference in attributes we set the keys and values in newAttrs and go on to check if there are keys in oldAttrs that are not inside newAttrs. When this is the case the attribute should be removed and a patch should be pushed into the patches array.

We then go on to patch the attributes and return the new node.
```javascript
// Check if attributes or children are different and patch them
const patchAttributes = diffAttrs(virtualOldElement.attributes, virtualNewElement.attributes)

function diffAttrs(oldAttrs, newAttrs) {
	const patches = [];

	for(const [key, value] of Object.entries(newAttrs)) {
		patches.push($node => {
			$node.setAttribute(key, value);
			return $node;
		});
	}

	for (const key in oldAttrs){
		if(!(key in newAttrs)) {
			patches.push($node => {
				$node.removeAttribute(key);
				return $node;
			});
		}
	}

	return $node => {
		for(const patch of patches){
			patch($node);
		}
		return $node;
	};
}

```

### Children diffing
Now the only thing thats left is diffing the children, this wil be more complicated. 

What can happen:
#### oldChildren is longer then newChildren
We loop through the oldChildren and call the diff function to see the difference between old nodes and new nodes. The excess children in oldChildren will be removed because we check if there is a newVirtualElement in the diff function and if there is not the node wil be removed

#### oldChildren is shorter then newChildren
We now do the same as the first case by diffing the old nodes and the nodes that are still left in newChildren will have to be created and add them to the parent element.

```javascript
const childPatches = [];
oldVirtualChildren.forEach((oldVirtualChild, i) => {
	childPatches.push(($node) => diff($node, oldVirtualChild, newVirtualChildren[i]));
});
```
In the above piece code we handle the diffing between the oldVirtualChildren and the newVirtualChildren and push them into the childPatches array. This now contains all the oldVirtualChildren but with its patched values.

Now if there are any newChildren that were not yet in oldChildren we need to push them in a additionalPatches array.

```javascript
const additionalPatches = [];
for (const additionalVirtualChild of newVirtualChildren.slice(oldVirtualChildren.length)) {
	additionalPatches.push($node => {
		$node.appendChild(renderElementToHTML(additionalVirtualChild));
		return $node;
	});
}
```

Now we have 2 arrays, 1 with the patches for the old elements and 1 with patches to create new elements that were not yet there.

There are 2 thing now left to do:
* Apply the patches for the old children to the old $child element
* Apply the additionalPatches to the $parent element (because these patches only need to be appended and there is no old element to be patched)

```javascript
return $parent => {
	for (const patch of additionalPatches){
		patch($parent);
	}

	for (const [patch, $child] of zip(childPatches, $parent.childNodes)) {
		patch($child);
	}

	return $parent;
};
```