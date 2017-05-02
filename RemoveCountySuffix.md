## RemoveCountySuffix(string userInputCounty)
**Parameter**: _userInputCounty_, a string version of the county provided via OCR  
**Returns**: the input minus "county," as ordained by company business logic, returned as a string

No matter what, if a county name actually ends in county, it should be removed to conform with how the data entry has worked over the years.

```csharp
using WKFCBusinessRules;

string theCounty = Context.Text;
Context.Text = WKFCLogic.RemoveCountySuffix(theCounty);
```  
