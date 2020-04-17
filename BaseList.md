

# BaseList -  [![version](https://img.shields.io/badge/version-1.0.1-yellow.svg)](https://semver.org)


BaseList is a cloneable extention of ArrayList.

## Constructors

You have all ArrayList constructors and:

* `` BaseList(T[] t) ``
	* Create and add all itens from array
	* Parameters:
		* `` T[] t `` - Array of itens with the same type of List 
	* Example:
		````
		String[] exampleArray = new String[] { "1", "2", "3" };
		BaseList<String> exampleStringList = new BaseList<>(exempleArray);
		````
* `` BaseList(String json) ``
	* Create and  add all itens from json string with gson
	 * Parameters:
		* `` String json `` - json String of Array of itens with the same type of List
	* Example:
		````
		String exampleJson = "[1, 2, 3]";
		BaseList<Integer> exampleIntegerList = new BaseList<>(exempleArray);
		````

* `` BaseList(int repeat, AddALL<T> a) ``
	* Create and add itens using a interface
	*  Parameters:
		* `` int repeat `` - how many times execulte:  ``a.add(int index)``
		* `` AddALL<T> a `` - inteface with `` add() `` methods
	* Example:
		````
		// in this example I will create a list with this strings
		// "0", "2", "4", "6", "8"
		BaseList.AddAll<String> example = new BaseList.AddAll<String>() {  
			@Override  
			public String add(int index) {  
				return String.valueOf(index*2);  
			}  
		};  

		BaseList<String> exampleList = new BaseList<>(5, example);

		// this is how to do this with lambda expression
		BaseList<String> exampleLambdaList = new BaseList<>(5, index -> 
			String.valueOf(index*2)
		);
		 ````
  ## Methods
  
You have all ArrayList methods and:

* ``addAll(int repeat, AddAll<T> a)``
	* add all itens using a interface
	*  Parameters:
		* `` int repeat `` - how many times execulte:  ``a.add(int index)``
		* `` AddALL<T> a `` - inteface with `` add() `` methods
	* Example:
		````
		// in this example I will create a list and add this strings
		// "0", "3", "6", "9", "12"
		// but using lambda
		BaseList<String> exampleList = new BaseList<>();
		exampleList.addAll(5, index -> String.valueOf(index*3));
		 ````

* ``addAll(int startPosition, int repeat, AddAll<T> a)``
	* add all itens using a interface in specific position
	*  Parameters:
		* `` int startPosition ``  - position to add the itens
		* `` int repeat `` - how many times execulte:  ``a.add(int index)``
		* `` AddALL<T> a `` - inteface with `` add() `` methods
	* Example:
		````
		// in this example I will get a list and put  3 new itens on 2 position
		
		//in this list I have this 3 Strings
		// "1", "2", "3"
		BaseList<String> exampleList = new BaseList<>(new String[] { "1", "2", "3" });
		
		// now I will put "6" and "9" on 2 position
		exampleList.addAll(2, 2, index -> 
			if (index == 0)
				return "6";
			else
				return "9";
		);
		
		//now the list is -> "1", "6", "9", "2", "3"
		````
* `` addAll(String json) ``
	* add all itens from a json String 
	*  Parameters:
		* `` String json `` - json String of Array of itens with the same type of List
	* Example:
		````
		//in this example I will add all this itens on exampleJson to the list
		String exampleJson = "[1, 2, 3]";
		
		BaseList<Integer> exampleIntegerList = new BaseList<>();
		exampleIntegerList.addAll(exampleJson);

		//now  the list is -> 1, 2, 3
		````

* ``addAll(T[] ts)``
	* and add all itens from array
	* Parameters:
		* `` T[] t `` - Array of itens with the same type of List 
	* Example:
		````
		//in this example I will add all itens from this array to the list
		String[] exampleArray = new String[] { "1", "2", "3" };
		
		BaseList<String> exampleStringList = new BaseList<>();
		exampleStringList.addAll(exampleArray);

		//now the list is -> "1", "2", "3"
		````

* ``addAll(int startPosition, staT[] ts)``
	* and add all itens from array in specific position
	* Parameters:
		* `` int startPosition `` - position to add the itens
		* `` T[] t `` - Array of itens with the same type of List 
	* Example:
		````
		// in this example I will get a list and put 3 new itens on 2 position 
		
		//in this list I have this 3 Strings
		// "1", "2", "3" 
		
		BaseList<String> exampleList = new BaseList<>(new String[] { "1", "2", "3" }); 
		
		// now I will put "6" and "9" on 2 position 
		exampleList.addAll(2, new String[] { "6", "9" });
		
		//now the list is -> "1", "6", "9", "2", "3"
		````
		