## Honourable mention
Thanks to [Thijs](https://github.com/iSirThijs/web-app-from-scratch-1920) for all the help he provided with coming up with solutions on writing this VDOM, he has been of great help so check him out.

## Resources used to build this virtual dom

* [Building a simple vdom from scratch](https://dev.to/ycmjason/building-a-simple-virtual-dom-from-scratch-3d05)
* [Create your own virtual dom to understand it pt.1](https://medium.com/@aibolkussain/create-your-own-virtual-dom-to-understand-it-part-1-47b9b6fc6dfb)
* [Create your own virtual dom to understand it pt.2](https://medium.com/@aibolkussain/create-your-own-virtual-dom-to-understand-it-part-2-c85c4ffd15f0)

## Introduction
This virtual dom combines the 3 guides by using the diffing algorithm used in the first guide, and using the component based approach in the last 2 guides.

## Component based approach
In the application we use components to render our DOM, every component is extended from a basecomponent.
This component lets the other components make use of state and properties and it also lets the components update their own state by the use of a setState function that will update the component its been called from.

```javascript
import { updateComponent } from '../virtualdom/virtualdom.mjs'

export default class BaseComponent {
	constructor(props) {
		this.props = props
		this.state = {}
	}

	setState(state) {
		this.state = Object.assign({}, state)
		updateComponent(this)
	}
}
```

## Creating virtual elements
The creation of js objects for elements to be represented as real HTML elements is done by the createVirtualElement function. This function makes a object with tagName, attributes, children and events.

```javascript
export function createVirtualElement( tagName, { attributes = {}, children = [], events = {} } = {} ) {
	const virtualElement = Object.create(null)
	Object.assign(virtualElement, {
		tagName,
		attributes,
		children,
		events
	})
	return virtualElement
}
```

With this function we can create virtual elements inside our components like this:
```javascript
return createVirtualElement('div', {
	attributes: {
		class: 'app'
	},
	children: [
		createVirtualElement('main', {
			children: ['Hi there']
		})
	]
})
```

## Rendering virtualelements to DOM
Now that we have a virtual representation of what our DOM should look like we can start with writing a function that will render our virtual representation to the DOM.

Things to look out for: 
* checking if the virtualElement is a string. If that is the case return a textNode.
* checking if tagName is a string (this wil become clear when we render components)
* add attributes and eventlistners to the $element
* recursively renderElementToHTML for children of html objects and append them to $element


```javascript
export function renderElementToHTML(virtualElement) {
	// The virtual element is a string: return a text node
	if (typeof virtualElement === 'string')	return document.createTextNode(virtualElement);
	
	let {tagName, attributes, children, events} = virtualElement;
	let $element;
	if (typeof tagName === 'string') {
		// The tagname is a 'valid' HTML so using it to render
		$element = document.createElement(tagName);
		
		// set it's attribute
		for (const [key, value] of Object.entries(attributes)) {
			$element.setAttribute(key, value);
		}

		for (const [event, callback] of Object.entries(events)) {
			$element.addEventListener(event, callback);
		}

	}

	(children || []).forEach(child =>$element.appendChild(renderElementToHTML(child)));
	return $element;
}
```

## Creating virtual components
Because we are doing the component based approach we need a way to create the virtual components. Im going to use the header component as a example.

```javascript
import BaseComponent from './baseComponent.mjs'
import { renderComponent, createVirtualElement, updateComponent, renderElementToHTML } from '../virtualdom/virtualdom.mjs'

export default class Header extends BaseComponent {
	constructor(props) {
		super(props)
	}

	createVirtualComponent(props,state) {
		return createVirtualElement('header', {
			children: [
				createVirtualElement('div', {
					children: ['Hey header component']
				})
			]
		})
	}
}

```

In the code above you see that the Header class has a function called createVirtualComponent, this function consists of virtualElements. This wil return and Object representing the virtual dom of this components.

### Rendering the virtual component
To start rendering the virtual component we need to add some functionality to our renderElementToHTML function so it can handle the rendering of components.

we do this by adding this else if statement
```javascript
else if(typeof tagName === 'function') {
		const component = new tagName();
		const renderedComponent = component.createVirtualComponent(component.props, component.state);
		$element = renderElementToHTML(renderedComponent);
		
		component.base = $element;
		component.virtualElement = renderedComponent;
	}
```

The code above will trigger when we but our Header class inside a createVirtualElement function since Header is a class the else if statement will be true. 

We start by creating a component and call the components createVirtualComponent method to get the virtual representation of that component. We then render that virtual representation to real HTML and save that into the base of the component so we can later use this to write the diffing algorithm. We also save the virtual representation of the dom to our component.

## Mounting VDOM to the window
Now that we have all the functionality to create virtual components and virtual elements we can start mounting it to the browser window. We do this by creating a App component that will be behaving as the parent for all its child components. 

```javascript
export default class App extends Component {
	constructor(props) {
		super(props)
		this.virtualElement = this.createVirtualComponent(this.props, this.state)
		this.base = renderElementToHTML(this.virtualElement)
	}

	createVirtualComponent(props,state) {
		return createVirtualElement('div', {
			attributes: {
				class: 'app'
			},
			children: [
				this.header.createVirtualComponent(this.header.props,this.header.state),
			]
		})
	}
}
```

```javascript
const render = ($element, parent) => {
	parent.appendChild($element)
}

const app = new App()

render(app.base, document.body)
```

Now all thats left is implementing the diffing algorithm that is based on the first guide mentioned. I will be explaining the functionality of this script [on this page](https://github.com/damian1997/web-app-from-scratch-1920/wiki/Diffing-algorithm)