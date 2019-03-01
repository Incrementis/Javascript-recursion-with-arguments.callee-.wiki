# Welcome to the Javascript-recursion-with-arguments.callee- wiki!

<sub>This repository is part of a larger <a href="https://github.com/Incrementis/Repository-INDEX-/wiki/Effective-Javascript-Repositories">project!</a></sub>

[:arrow_backward: PREVIOUS PROJECT](https://github.com/Incrementis/Javascript-output-code-as-string-/wiki)|
[NEXT PROJECT  :arrow_forward: ](https://github.com/Incrementis/Javascript-stack-trace-with-caller-/wiki)
***
Javascript`s property [_**arguments.callee**_](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/arguments/callee) is able to refer to the function in which it is called.
This allows the developer to use it for recursive purposes, as the following example should show:

```javascript
var myName  = "Incrementis";
var letters = [];

//Divides the string into letters and saves them into an array
function Divide(name, position, container)
{
	if(position === 0)
	{
		container.push(name[0]);
	}
	else
	{
		//Call of the function "Divide" within "Divide"
		arguments.callee(name, position-1, container);
		
		container.push(name[position]);
	}
}

//First Call
Divide(myName, myName.length-1, letters);

//Outputs: ["I", "n", "c", "r", "e", "m", "e", "n", "t", "i", "s"]
console.log(letters);
```
📕 It seems that it is recommended to avoid using _**arguments.callee**_.
Explained reasons for this should be found [here](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Strict_mode?redirectlocale=en-US&redirectslug=JavaScript%2FStrict_mode), within the item "**Making eval and arguments simpler**". 

## Content

The user interaction part could look like the content as seen below by starting "**index.html**" in a web browser and interacting with its features.

![ERROR: No image found!](https://github.com/Incrementis/Javascript-recursion-with-arguments.callee-/blob/master/wiki_images/Figure1.gif)


* The input field expect a number value which should represent the length of the Fibonnacci sequence
* 🅱️ utton "_CALCULATE_" starts calculating the sequence
* After pressing "_CALCULATE_" the result should be shown


To use the project just download the files and execute "**index.html**". Note that all files(folder "**wiki_images**" excluded) should be placed in the same folder so that the functionality of the code is guaranteed.