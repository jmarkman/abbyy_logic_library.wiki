## sumTIV(string buildingValue, string personalProperty, string businessIncome)
**Parameters**: _buildingValue_, _personalProperty_, and _businessIncome_ are string representations of those three location monetary values  
**Returns**: their sum as a string  

A little automatic addition goes a long way to saving time.

```csharp
using WKFCBusinessRules;

string bldgVal = Context.Field("Building Value").Text;
string persProp = Context.Field("Business Personal Property").Text;
string busInc = Context.Field("Business Income").Text;

Context.Field("TIV").Text = WKFCLogic.sumTIV(bldgVal, persProp, busInc);
```