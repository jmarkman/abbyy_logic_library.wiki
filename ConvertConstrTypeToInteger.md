## ConvertConstrTypeToInteger(string userInputConstrtype)  
**Parameter**: _userInputConstrtype_, a string version of the [construction type](http://www.amrisc.com/Amrisc%20pdfs/CompleteSOV/ISOTypesDescriptions.pdf) provided via OCR  
**Returns**: the construction type as a single digit, returned as a string  

[Construction type](http://www.amrisc.com/Amrisc%20pdfs/CompleteSOV/ISOTypesDescriptions.pdf) is a description of how a building's structure is supported. The company proprietary database has its own identification numbers for these types for some reason, so in order to maintain consistency, the method returns an integer between 1 and 6 that our database represents the construction type as.

```csharp
using WKFCBusinessRules;

string constrType = Context.Text;
Context.Text = WKFCLogic.ConvertConstrTypeToInteger(constrType);
```