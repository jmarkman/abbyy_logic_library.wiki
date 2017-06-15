## AdjustYearBuilt(string userInputYear)
**Parameter**: _userInputYear_, a string version of the year provided via the OCR  
**Returns**: the expanded version of the year as a string

AdjustYearBuilt handles input years that end in dates like "76" and "07" via [CultureInfo.Calendar](https://msdn.microsoft.com/en-us/library/system.globalization.calendar.tofourdigityear(v=vs.110).aspx)'s method.  

```csharp
using WKFCBusinessRules;

string twoDigitYear = Context.Text;
Context.Text = WKFCLogic.AdjustYearBuilt(twoDigitYear);  
```  
The above can also be written similar to:  
```csharp
using WKFCBusinessRules;

Context.Text = WKFCLogic.AdjustYearBuilt(Context.Field("Year Built").Text);
```  