namespace com.google.devtools.simple.runtime  
## **Arrays**  
Various array related runtime functions.  
Filter  
_Filters the contents of an array. Join Appends array elements to a become a single string. Split Splits up the given string where a separator is being found. UBound Return the size of an array dimension._

### **Filter**
`Static Function Filter(array As String(), str As String, include As Boolean) As String()`  
_Filters the contents of an array._  
_Parameters:_  
_array - array to search in str - substring to search for in the array include - if true then include matching strings in the result, otherwise exclude them_  
_Returns:_  
_array containing (non-)matching array entries_  

### **Join**  
`Static Function Join(array As String(), separator As String) As String`  
_Appends array elements to a become a single string._  
_Parameters:_  
_array - array containing strings to be appended separator - string append between array elements_  
_Returns:_  
_string containing appended array elements_  

### **Split**  
`Static Function Split(str As String, separator As String, count As Integer) As String()`  
_Splits up the given string where a separator is being found._  
_Parameters:_  
_str - string to be split up separator - separator to look for count - number of times_  
_Returns:_  
_array containing split string_  

### **UBound**  
`Static Function UBound(array As Variant, dim As Integer) As Intege`  
_Return the size of an array dimension._  
_Parameters:_  
_array - array whose size is requested dim - dimension (1 for the first dimension, and so on)_  
_Returns:_  
_size of the array dimension_  