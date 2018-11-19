namespace com.google.devtools.simple.runtime  
## **Conversions**  
Various conversion related runtime functions.  
Asc  
_Returns the unicode value of the first character of the given string. Chr Returns a string for the given unicode value. Hex Returns a string containing the hexadecimal value for the given value._  

### **Asc**  
`Static Function Asc(str As String) As Integer`  
_Returns the unicode value of the first character of the given string._  
_Parameters:_  
_str - string to convert first character of_  
_Returns:_  
_unicode value of first character of str_  

### **Chr**  
`Static Function Chr(value As Integer) As String`  
_Returns a string for the given unicode value._  
_Parameters:_  
_value - unicode value to convert into a string_  
_Returns:_  
_string consisting of given unicode value_  

### **Hex**  
`Static Function Hex(v As Variant) As String`  
_Returns a string containing the hexadecimal value for the given value. If the given value is not w whole number then its integer part will be used._  
_Parameters:_  
_v - value_  
_Returns:_  
_string with hexadecimal value of v_  