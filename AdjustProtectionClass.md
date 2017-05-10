## AdjustProtectionClass(string userInputProtCl)
**Parameter**: _userInputProtCl_, a string version of the [protection class](http://www.namic.org/learn/Und_guide/Chapter2_3/2_12.htm) provided via OCR  
**Returns**: the protection class as a single digit, returned as a string  

[Protection class](http://www.thetruthaboutinsurance.com/what-is-a-homeowners-insurance-protection-class/) is a rating that says how well or poorly protected a given location is from a fire. Our company has all protection class codes 1-9 listed as singular digits, but sometimes they come in from insurance brokers as "01". This method will resolve that.

```csharp
using WKFCBusinessRules;

string protCl = Context.Text;
Context.Text = WKFCLogic.AdjustProtectionClass(protCl);
```  