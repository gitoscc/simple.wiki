namespace com.google.devtools.simple.runtime.components  
## **Phone**  
Component providing phone-related functionality. There should be only one phone component per form.  
Events  
Initialize  
_Initialization event._  
Properties  
Available  
_Available property (read-only property)._  
Functions  
Call  
_Places a call to the given phone number. Vibrate Vibrates the phone._  
### **Initialize**  
`Event Initialize()`  
_Event raised upon component initialization._  
### **Available**
`Property Available As Boolean`  
_This property indicates whether the sensor is available on the device running the application. This property is read-only._  
### **Call**  
`Sub Call(phoneNumber As String)`
_Places a call to the given phone number._  
_Parameters:_  
_phoneNumber - phone number in the form of numbers only (no spaces, no dashes etc.)_  
### **Vibrate**  
`Sub Vibrate(duration As Integer)`  
_Vibrates the phone._  
_Parameters:_  
_duration - duration in milliseconds_