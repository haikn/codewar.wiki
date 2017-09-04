````function multiMax(multi){ ````
  ````// Make an array of all but the first argument ````
  ````var allButFirst = [].slice.call(arguments);````
  ````allButFirst.shift();````
  ````// Find the largest number in that array of arguments ````
  ````var largestAllButFirst = allButFirst.reduce(function(a,b) {````
	  ````return (a > b)?a:b;````
  ````},0);````
  
  ````// Return the multiplied result ````
  ````return multi * largestAllButFirst; ````
````}````

````console.log(multiMax(3,12,3,4));````