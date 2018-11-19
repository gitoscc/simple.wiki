namespace com.google.devtools.simple.runtime.components
## **Timer**  
Component providing timer functionality.  
Events  
Initialize  
_Initialization event. Timer Timer expiration event._  
Properties  
Enabled  
_Enabled property. Interval Timer interval property._  
### **Initialize**  
`Event Initialize()`  
_Event raised upon component initialization._  
### **Timer**  
`Event Timer()`  
_Event raised upon Timer expiration. After completing an event handler for this event, the timer will be reset to the current interval value and restarted (unless it was disabled)._  
### **Enabled**  
`Property Enabled As Boolean`  
_Reading from the Enabled property indicates whether the timer is running and will be restarted after interval expiration. Writing to the Enabled property will turn timer on or off._  
_The timer is enabled by default._  
### **Interval**  
`Property Interval As Integer`  
_Reading from the Interval property returns the number of milliseconds between timer events. Writing to the Interval property will changed the length of the interval between timer events. If the timer is enabled and the interval is being changed then the current timer run is aborted and the timer is immediately restarted with the new interval._  
_The default interval is 1000 ms._
