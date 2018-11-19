namespace com.google.devtools.simple.runtime

## **Dates**  
Various date and time related runtime functions.  

DATE_YEAR DATE_MONTH DATE_DAY DATE_WEEK DATE_HOUR DATE_MINUTE DATE_SECOND  

_Date/time interval kind constants._  

DATE_JANUARY DATE_FEBRUARY DATE_MARCH DATE_APRIL DATE_MAY DATE_JUNE DATE_JULY DATE_AUGUST DATE_SEPTEMBER DATE_OCTOBER DATE_NOVEMBER DATE_DECEMBER  

_Month constants._  

DATE_MONDAY DATE_TUESDAY DATE_WEDNESDAY DATE_THURSDAY DATE_FRIDAY DATE_SATURDAY DATE_SUNDAY  

_Weekday constant._  

DateAdd  

_Adds a time interval to the given date. DateValue Creates a date from the given string. Day Returns the day of the month for the given date. FormatDate Converts and formats the given date into a string. Hour Returns the hours for the given date. Minute Returns the minutes for the given date. Month Returns the month of the given date. MonthName Returns the name of the month for the given date. Now Returns the current date and time. Second Returns the seconds for the given date. Timer Returns the current system time in milliseconds. Weekday Returns the weekday for the given date. WeekdayName Returns the name of the weekday for the given date. Year Returns the year of the given date._  
**DATE_YEAR**  
**DATE_MONTH**  
**DATE_DAY**  
**DATE_WEEK**  
**DATE_HOUR**  
**DATE_MINUTE**  
**DATE_SECOND**  

`Const DATE_YEAR As Integer Const DATE_MONTH As Integer`

`Const DATE_DAY As Integer`

`Const DATE_WEEK As Integer`

`Const DATE_HOUR As Integer`

`Const DATE_MINUTE As Integer`

`Const DATE_SECOND As Integer`

Date/time interval kind constants.

***

**ATE_JANUARY**

**DATE_FEBRUARY**

**DATE_MARCH**

**DATE_APRIL**

**DATE_MAY**

**DATE_JUNE**

**DATE_JULY**

**DATE_AUGUST**

**DATE_SEPTEMBER**

**DATE_OCTOBER**

**DATE_NOVEMBER**

**DATE_DECEMBER**

`Const DATE_JANUARY As Integer`

`Const DATE_FEBRUARY As Integer Const DATE_MARCH As Integer Const DATE_APRIL As Integer Const DATE_MAY As Integer`

`Const DATE_JUNE As Integer Const DATE_JULY As Integer Const DATE_AUGUST As Integer Const DATE_SEPTEMBER As Integer`

`Const DATE_OCTOBER As Integer Const DATE_NOVEMBER As Integer Const DATE_DECEMBER As Integer` Month constants.

***

**DATE_MONDAY**

**DATE_TUESDAY**

**DATE_WEDNESDAY**

**DATE_THURSDAY**

**DATE_FRIDAY**

**DATE_SATURDAY**

**DATE_SUNDAY**

`Const DATE_MONDAY As Integer Const DATE_TUESDAY As Integer Const DATE_WEDNESDAY As Integer Const DATE_THURSDAY As Integer Const DATE_FRIDAY As Integer Const DATE_SATURDAY As Integer`

`Const DATE_SUNDAY As Integer` Weekday constant.

***

## **DateAdd**

_Static Sub DateAdd(date As Date, intervalKind As Integer, interval As Integer)_

_Adds a time interval to the given date._

_Parameters:_

_date - date to add to intervalKind - kind of interval (one of DATE_YEAR, DATE_MONTH, DATE_DAY, DATE_WEEK, DATE_HOUR, DATE_MINUTE or DATE_SECOND) interval - units to add_

***

## **DateValue**

`Static Function DateValue(value As String) As Date`

_Creates a date from the given string._

_Dates must be formatted as follows: MM/DD/YYYY hh:mm:ss or MM/DD/YYYY where MM is the month (01-12), DD the day (01-31), YYYY the year (0000-9999), hh the hours (00-23), mm the minutes (00-59) and ss the seconds (00-59)._

_Parameters:_

_value - string to convert_

_Returns:_

_date_

***

## **Day**

`Static Function Day(date As Date) As Integer`

_Returns the day of the month for the given date._

_Parameters:_

_date - date to get day of

_Returns:_

_day (range 1 - 31)_


***

## **FormatDate**

`Static Function FormatDate(date As Date) As String`

_Converts and formats the given date into a string._

_Parameters:_

_date - date to format_

_Returns:_

_formatted date_

***

## **Hour**

`Static Function Hour(date As Date) As Integer`

_Returns the hours for the given date._

_Parameters:_

_date - date to use hours of_

_Returns:_

_hours (range 0 - 23)_

***

## **Minute**

`Static Function Minute(date As Date) As Integer`

_Returns the minutes for the given date._

_Parameters:_

_date - date to use minutes of_

_Returns:_

_minutes (range 0 - 59)_

***

## **Month**
`Static Function Month(date As Date) As Integer`

_Returns the month of the given date._

_Parameters:_

_date - date to use month of_
_Returns:_

_month: DATE_JANUARY, DATE_FEBRUARY, DATE_MARCH, DATE_APRIL, DATE_MAY, DATE_JUNE, DATE_JULY, DATE_AUGUST, DATE_SEPTEMBER, DATE_OCTOBER, DATE_NOVEMBER, DATE_DECEMBER_

***

## **MonthName**

`Static Function MonthName(date As Date) As String`

_Returns the name of the month for the given date._

_Parameters:_

_date - date to use month of_

_Returns:_

_name of month_

***

## **Now**

`Static Function Now() As Date`

_Returns the current date and time._

_Returns:_

_current date and time_

***

## **Second**
`Static Function Second(date As Date) As Integer`

_Returns the seconds for the given date._

_Parameters:_

_date - date to use seconds of_

_Returns:_

_seconds (range 0 - 59)_

***

## **Timer**

`Static Timer() As Long`

_Returns the current system time in milliseconds._

_Returns:_

_current system time in milliseconds_

***

## **Weekday**

`Static Function Weekday(date As Date) As Integer`

_Returns the weekday for the given date._

_Parameters:_

_date - date to use weekday of_

_Returns:_

_weekday: DATE_SUNDAY, DATE_MONDAY, DATE_TUESDAY, DATE_WEDNESDAY, DATE_THURSDAY, DATE_FRIDAY, DATE_SATURDAY_

***

## **WeekdayName**

`Static Function WeekdayName(date As Date) As String`

_Returns the name of the weekday for the given date._

_Parameters:_

_date - date to use weekday of_

_Returns:_

_name of weekday_

***

## **Year**

`Static Function Year(date As Date) As Integer`

_Returns the year of the given date._

_Parameters:_

_date - date to use year of_

_Returns:_

_year_