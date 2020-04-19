


# BaseList -  [![version](https://img.shields.io/badge/version-1.0.1-yellow.svg)](https://semver.org)


BaseList is a cloneable extension of [ArrayList]([https://developer.android.com/reference/java/util/ArrayList](https://developer.android.com/reference/java/util/ArrayList)).

## Constructors

You have all ArrayList [constructors]([https://developer.android.com/reference/java/util/ArrayList#public-constructors_1](https://developer.android.com/reference/java/util/ArrayList#public-constructors_1)) and:

* `` BaseList(T[] t) ``
	* Create and add all items from array
	* Parameters:
		* `` T[] t `` - Array of items with the same type of List 
	* Example:
		````
		String[] exampleArray = new String[] { "1", "2", "3" };
		BaseList<String> exampleStringList = new BaseList<>(exampleArray);
		````
* `` BaseList(String json) ``
	* Create and  add all items from json string with gson
	 * Parameters:
		* `` String json `` - json String of Array of items with the same type of List
	* Example:
		````
		String exampleJson = "[1, 2, 3]";
		BaseList<Integer> exampleIntegerList = new BaseList<>(exampleArray);
		````

* `` BaseList(int repeat, AddALL<T> a) ``
	* Create and add items using a [`` AddALL<T> ``]() interface
	*  Parameters:
		* `` int repeat `` - how many times execulte:  ``a.add(int index)``
		* `` AddALL<T> a `` - inteface with `` add(int index) `` method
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
  
You have all [ArrayList]([https://developer.android.com/reference/java/util/ArrayList#public-methods_1](https://developer.android.com/reference/java/util/ArrayList#public-methods_1)) methods and:

* ``addAll(int repeat, AddAll<T> a)``
	* add all items using a [`` AddALL<T> ``]() interface
	*  Parameters:
		* `` int repeat `` - how many times execulte:  ``a.add(int index)``
		* `` AddALL<T> a `` - inteface with `` add(int index) `` method
	* Example:
		````
		// in this example I will create a list and add this strings
		// "0", "3", "6", "9", "12"
		// but using lambda
		BaseList<String> exampleList = new BaseList<>();
		exampleList.addAll(5, index -> String.valueOf(index*3));
		 ````

* ``addAll(int startPosition, int repeat, AddAll<T> a)``
	* add all items using a [`` AddALL<T> ``]() interface in specific position
	*  Parameters:
		* `` int startPosition ``  - position to add the items
		* `` int repeat `` - how many times execulte:  ``a.add(int index)``
		* `` AddALL<T> a `` - inteface with `` add() `` methods
	* Example:
		````
		// in this example I will get a list and put  3 new items on 2 position
		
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
	* add all items from a json String 
	*  Parameters:
		* `` String json `` - json String of Array of items with the same type of List
	* Example:
		````
		//in this example I will add all this items on exampleJson to the list
		String exampleJson = "[1, 2, 3]";
		
		BaseList<Integer> exampleIntegerList = new BaseList<>();
		exampleIntegerList.addAll(exampleJson);

		//now  the list is -> 1, 2, 3
		````

* ``addAll(T[] ts)``
	* add all items from array
	* Parameters:
		* `` T[] t `` - Array of items with the same type of List 
	* Example:
		````
		//in this example I will add all items from this array to the list
		String[] exampleArray = new String[] { "1", "2", "3" };
		
		BaseList<String> exampleStringList = new BaseList<>();
		exampleStringList.addAll(exampleArray);

		//now the list is -> "1", "2", "3"
		````

* ``addAll(int startPosition, staT[] ts)``
	* add all items from array in specific position
	* Parameters:
		* `` int startPosition `` - position to add the items
		* `` T[] t `` - Array of items with the same type of List 
	* Example:
		````
		// in this example I will get a list and put 3 new items on 2 position 
		
		//in this list I have this 3 Strings
		// "1", "2", "3" 
		
		BaseList<String> exampleList = new BaseList<>(new String[] { "1", "2", "3" }); 
		
		// now I will put "6" and "9" on 2 position 
		exampleList.addAll(2, new String[] { "6", "9" });
		
		//now the list is -> "1", "6", "9", "2", "3"
		````

* ``addAllAbsent(Collection<T> ts) : BaseList<Boolean>``
	* add all absents items from a Collection
	* Parameters:
		* `` Collection<T> ts `` - Collection with the same type of list
	* Return
		* return a  `` BaseList<Boolean> `` with the same size of `` ts `` where each item is **true** if the item was added otherwise **false**
	* Example:
		````
		// in this example I will get a list and try to add 3 items,
		// but 2 of this item is already in the list
		
		//in this list I have this 3 Strings
		// "1", "2", "3" 
		
		BaseList<String> exampleList = new BaseList<>(new String[] { "1", "2", "3" }); 
		
		// now I will add "1", "5", "3"
		BaseList<Boolean> r = exampleList.addAllAbsent(new BaseList<>(new String[] { "1", "5", "3" }));
		
		//now the list is -> "1", "2", "3", "5"
		//and the r list is -> false, true, false
		````
* ``addAllAbsent(int repeat, AddAll<T> a) : BaseList<Boolean>``
	* add all Absent items using a [`` AddALL<T> ``]() interface
	*  Parameters:
		* `` int repeat `` - how many times execulte:  ``a.add(int index)``
		* `` AddALL<T> a `` - inteface with `` add(int index) `` method
	* Return
		* return a  `` BaseList<Boolean> `` with the same size of `` repeat `` where each item is **true** if the item was added otherwise **false**
	* Example:
		````
		// in this example I will get a list and try to add 3 items,
		// but 2 of this item is already in the list
		
		//in this list I have this 3 Strings
		// "1", "5", "3" 
		
		BaseList<String> exampleList = new BaseList<>(new String[] { "1", "5", "3" }); 
		
		// now I will add "1", "2", "3"
		BaseList<Boolean> r = exampleList.addAllAbsent(3, index ->
			String.valueof(index)
		);
		
		//now the list is -> "1", "5", "3", "2"
		//and the r list is -> false, true, false
		````
		
* ``addAllAbsent(int startPosition, Collection<T> ts) : BaseList<Boolean>``
	* add all absents items from a Collection in a specific position
	* Parameters:
		* `` int startPosition `` - Position to add the items
		* `` Collection<T> ts `` - Collection with the same type of list
	* Return
		* return a  `` BaseList<Boolean> `` with the same size of `` ts `` where each item is **true** if the item was added otherwise **false**
	* Example:
		````
		// in this example I will get a list and try to add 3 items
		// in 2 position, but 2 of this item is already in the list
		
		//in this list I have this 3 Strings
		// "1", "2", "3" 
		
		BaseList<String> exampleList = new BaseList<>(new String[] { "1", "2", "3" }); 
		
		// now I will add "1", "5", "3"
		BaseList<Boolean> r = exampleList.addAllAbsent(2, new BaseList<>(new String[] { "1", "5", "3" }));
		
		//now the list is -> "1", "2", "5", "3"
		//and the r list is -> false, true, false
		````
		
* ``addAllAbsent(int startPosition, int repeat, AddAll<T> a) : BaseList<Boolean>``
	* add all Absent items using a [`` AddALL<T> ``]() interface  in a specific position 
	*  Parameters:
		* `` int startPosition `` - Position to add the items
		* `` int repeat `` - how many times execulte:  ``a.add(int index)``
		* `` AddALL<T> a `` - inteface with `` add(int index) `` method
	* Return
		* return a  `` BaseList<Boolean> `` with the same size of `` repeat `` where each item is **true** if the item was added otherwise **false**
	* Example:
		````
		// in this example I will get a list and try to add 3 items,
		// in 2 position, but 2 of this item is already in the list
		
		//in this list I have this 3 Strings
		// "1", "5", "3" 
		
		BaseList<String> exampleList = new BaseList<>(new String[] { "1", "5", "3" }); 
		
		// now I will add "1", "2", "3"
		BaseList<Boolean> r = exampleList.addAllAbsent(2, 3, index ->
			String.valueof(index)
		);
		
		//now the list is -> "1", "5", "2", "3",
		//and the r list is -> false, true, false
		````
		
* ``addAllAbsent(int startPosition, String json) : BaseList<Boolean>``
	* add all absents items from a json String in a specific position
	* Parameters:
		* `` int startPosition `` - Position to add the items
		* `` String json `` - json String of Array of items with the same type of List
	* Return
		* return a  `` BaseList<Boolean> `` where each item is **true** if the item was added otherwise **false**
	* Example:
		````
		// in this example I will get a list and try to add 3 items
		// in 2 position, but 2 of this item is already in the list
		
		//in this list I have this 3 Integers
		// 1, 2, 3 
		
		BaseList<Integer> exampleList = new BaseList<>(new Integer[] { 1, 2, 3 }); 
		
		// now I will add 1, 5, 3
		BaseList<Boolean> r = exampleList.addAllAbsent(2, "[1, 5, 3]");
		
		//now the list is -> 1, 2, 5, 3
		//and the r list is -> false, true, false
		````

* ``addAllAbsent(int startPosition, T[] ts) : BaseList<Boolean>``
	* add all absents items from a Array in a specific position
	* Parameters:
		* `` int startPosition `` - Position to add the items
		* `` T[] ts `` - Array with the same type of list
	* Return
		* return a  `` BaseList<Boolean> `` with the same size of `` ts `` where each item is **true** if the item was added otherwise **false**
	* Example:
		````
		// in this example I will get a list and try to add 3 items
		// in 2 position, but 2 of this item is already in the list
		
		//in this list I have this 3 Strings
		// "1", "2", "3" 
		
		BaseList<String> exampleList = new BaseList<>(new String[] { "1", "2", "3" }); 
		
		// now I will add "1", "5", "3"
		BaseList<Boolean> r = exampleList.addAllAbsent(2, new String[] { "1", "5", "3" });
		
		//now the list is -> "1", "2", "5", "3"
		//and the r list is -> false, true, false
		````

* ``addAllAbsent(String json) : BaseList<Boolean>``
	* add all absents items from a json String in a specific position
	* Parameters:
		* `` String json `` - json String of Array of items with the same type of List
	* Return
		* return a  `` BaseList<Boolean> `` where each item is **true** if the item was added otherwise **false**
	* Example:
		````
		// in this example I will get a list and try to add 3 items,
		// but 2 of this item is already in the list
		
		//in this list I have this 3 Integers
		// 1, 2, 3 
		
		BaseList<Integer> exampleList = new BaseList<>(new Integer[] { 1, 2, 3 }); 
		
		// now I will add 1, 5, 3
		BaseList<Boolean> r = exampleList.addAllAbsent("[1, 5, 3]");
		
		//now the list is -> 1, 2, 3, 5
		//and the r list is -> false, true, false
		````


* ``addAllAbsent(T[] ts) : BaseList<Boolean>``
	* add all absents items from a Array in a specific position
	* Parameters:
		* `` T[] ts `` - Array with the same type of list
	* Return
		* return a  `` BaseList<Boolean> `` with the same size of `` ts `` where each item is **true** if the item was added otherwise **false**
	* Example:
		````
		// in this example I will get a list and try to add 3 items,
		// but 2 of this item is already in the list
		
		//in this list I have this 3 Strings
		// "1", "2", "3" 
		
		BaseList<String> exampleList = new BaseList<>(new String[] { "1", "2", "3" }); 
		
		// now I will add "1", "5", "3"
		BaseList<Boolean> r = exampleList.addAllAbsent(new String[] { "1", "5", "3" });
		
		//now the list is -> "1", "2", "3", "5"
		//and the r list is -> false, true, false
		````

* ``addIfAbsent(int index, T t) : boolean``
	* add if the item is absents in a specific position 
	* Parameters:
		* `` int index `` - Position to add the item
		* `` T t `` - The object to be added If is Absent
	* Return
		* return  **true** if the item was added otherwise **false**
	* Example:
		````
		// in this example I will get a list and try to add 2 items
		// in 2 posotion, but 1 of this item is already in the list
		
		//in this list I have this 3 Integers
		// 1, 2, 3 
		
		BaseList<Integer> exampleList = new BaseList<>(new Integer[] { 1, 2, 3 }); 
		
		// now I will add 1
		exampleList.addIfAbsent(2, 1); // return false
		
		// now I will add 1
		exampleList.addIfAbsent(2, 5); // return true
		
		//now the list is -> 1, 2, 5, 3
		````

* ``addIfAbsent(T t) : boolean``
	* add if the item is absents
	* Parameters:
		* `` T t `` - The object to be added If is Absent
	* Return
		* return  **true** if the item was added otherwise **false**
	* Example:
		````
		// in this example I will get a list and try to add 2 items,
		// but 1 of this item is already in the list
		
		//in this list I have this 3 Integers
		// 1, 2, 3 
		
		BaseList<Integer> exampleList = new BaseList<>(new Integer[] { 1, 2, 3 }); 
		
		// now I will add 1
		exampleList.addIfAbsent(1); // return false
		
		// now I will add 1
		exampleList.addIfAbsent(5); // return true
		
		//now the list is -> 1, 2, 3, 5
		````
	
*  ``countIf(Count<T> c) : int``
	* Count items using [``Count<T>``]() interface
	* Parameters:
		* `` Count<T> c `` -  Count interface with `` count(int index, T t, int count) : boolean ``
	* Return
		* return a count of itens for each true in [`` Count<T> ``]() interface
	* Example:
		* Using this object:
			````
			public class Item {
				public String Value;
				
				public Item(String v)  {
					this.Value = v;
				}
			}
			````
		* I want to count how many items `` Value `` contais `` "word" ``
			````
			BaseList<Item> example = new BaseList<>();
			
			example.add(new Item("this isn't contais word"));
			example.add(new Item("Banana"));
			example.add(new Item("aword"));
			example.add(new Item("IDK"));
			
			int containsWord = example.countIf((index, item, count) ->
				item.Value.contains("word")
			);
			// now containsWord is 2
			````
* `` extract(ExtractList<T, O> e) : BaseList<O> ``
	* Create a list using [``ExtractList<T, O>``]() interface
	* Parameters:
		* `` ExtractList<T, O> e `` -  Extract interface with `` extract(int index, T t, int count) : O ``
	* Return
		* return a list of items for each not null item returned in [`` ExtractList<T, O> ``]() interface
	* Example:
		* Using this object:
			````
			public class Item {
				public String Value;
				
				public Item(String v)  {
					this.Value = v;
				}
			}
			````
		* I want to create a list of Strings where each item is ``Item.Value``, but just the values contains ``"word" ``
			````
			BaseList<Item> example = new BaseList<>();
			
			example.add(new Item("this isn't contais word"));
			example.add(new Item("Banana"));
			example.add(new Item("aword"));
			example.add(new Item("IDK"));
	
			BaseList<String> wordList = example.extract((index, item, int count) -> {
				if (item.Value.contains("word")) {
					return item.Value;
				} else {
					return null;
				}
			});
			// now wordList is -> "this isn't contais word", "aword"
			````
				
* `` extractMap(ExtractListToMap<K, T, O> e) : BaseMap<K, O>``
	* Map a list using [``ExtractListToMap<K, T, O>``]() inteface
	* Parameters:
		* `` ExtractListToMap<K, T, O> e `` - ExtractListToMap interface with `` map(int index, T t, int count) : Entry<K, O> ``
	* Return
		* return a `` BaseMap<K, O> ``  using not null item returned Entry in  [``ExtractListToMap<K, T, O>``]() interface
	* Example:
		* Using this object:
			````
			public class Item {
				public String Value;
				
				public Item(String v)  {
					this.Value = v;
				}
			}
			````
		* I want to create a  `` BaseMap<Integer, String> ``  from a `` Baselist<Item> `` where  String is value and Integer is intem index on list
			````
			BaseList<Item> example = new BaseList<>();
			
			example.add(new Item("this isn't contais word"));
			example.add(new Item("Banana"));
			example.add(new Item("aword"));
			example.add(new Item("IDK"));
	
			BaseMap<Integer, String> myMap = example.extractMap((index, item, int count) -> {
				return new BaseEntry<>(index, item.Value);
			});
			/* now myMap is 
				0 -> "this isn't contais word"
				1 -> "Banana"
				2 -> "aword"
				3 -> "IDK"
			*/
			````
				
* `` forEach(Each<T> e) ``
	*  Run `` each(int index , T t) `` from [``Each<T>``]() interface for each item in list
	* Parameters:
		* `` Each<T, O> e `` -  Each interface with `` each(int index, T t) ``
	* Example:
		````
		// in this example I will print a list of String
		BaseList<String> example = new BaseList<>();
		 
		example.add("this isn't contais word");
		example.add("Banana"); 
		example.add("aword");
		example.add("IDK");
		 
		example.forEach((index, string) ->
			System.ot.println(string);
		);

		/*Thre output will be ->
			this isn't contais word
			Banana
			aword
			IDK
		*/
		````

* `` getRandom() : T ``
	* Get random item from list
	* Return
		* return a random item from list or **null** if the list is empty

* `` map(MapList<K, T> m) : BaseMap<K, T> ``
	* Map a List using  `` getKey(int index, T t) : K `` returned keys from  [``MapList<K, T>``]() interface
	* Parameters:
		* ``MapList<K, T> m`` - MapList interface with `` getKey(int index, T t) : K ``
	* Example:
		* Using this object:
			````
			public class Item {
				public String Value;
				
				public Item(String v)  {
					this.Value = v;
				}
			}
			````
		* I want to create a  `` BaseMap<Integer, Item> ``  from a `` Baselist<Item> `` where Integer is item index on list
			````
			BaseList<Item> example = new BaseList<>();
			
			example.add(new Item("this isn't contais word"));
			example.add(new Item("Banana"));
			example.add(new Item("aword"));
			example.add(new Item("IDK"));
	
			BaseMap<Integer, Item> myMap = example.map((index, item ) -> {
				return index;
			});
			/* now myMap is 
				0 -> Item {Value: "this isn't contais word"}
				1 -> Item {Value: "Banana"}
				2 -> Item {Value: "aword"}
				3 -> Item {Value: "IDK"}
			*/
			```` 
			
* `` removeAllIf(RemoveIf<T> r) : BaseList<T> ``
	*  Remove 
# WIP