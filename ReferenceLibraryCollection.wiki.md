namespace com.google.devtools.simple.runtime.collections  
## **Collection**
A collection is an ordered set of items. Unlike arrays where all members must have the same data type, collections do not have that restriction.  

Add  

_Adds a new item to the collection. Clear Removes all items from the collection. Contains Checks whether an item is already part of the collection. Count Returns the number of items in the collection. Item Returns the item at the specified position. Remove Removes an item from the collection._  

### **Clear**  
`Sub Clear()`  
_Removes all items from the collection._  

### **Add**  
`Sub Add(item As Variant)`  
_Adds a new item to the collection._  
_Parameters:_  
_item - item to be added_  

### **Item**  
`Function Item(index As Integer) As Variant`  
_Returns the item at the specified position._  
_Parameters:_  
_index - item position_  
_Returns:_  
_item_

### **Count**  
`Property Count As Integer`  
_Returns the number of items in the collection. This is a read-only property._  

### **Contains**  
`Function Contains(item As Variant) As Boolean`  
_Checks whether an item is already part of the collection._  
_Parameters:_  
_item - item to look for_  
_Returns:_  
_True if the item is already in the collection_  

### **Remove**  
`Sub Remove(item As Variant)`  
_Removes an item from the collection._  
_Parameters:_  
_item - item to remove_  