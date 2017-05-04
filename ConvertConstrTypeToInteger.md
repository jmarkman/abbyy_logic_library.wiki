## ConvertConstrTypeToInteger(string userInputConstrtype, bool isUsingIMS)  
**Parameter**: _userInputConstrtype_, a string version of the [construction type]
(http://www.amrisc.com/Amrisc%20pdfs/CompleteSOV/ISOTypesDescriptions.pdf) provided via OCR and _isUsingIMS_, a boolean true/false that decides which internal dictionary to use
**Returns**: the construction type as a single digit, returned as a string  

[Construction type](http://www.amrisc.com/Amrisc%20pdfs/CompleteSOV/ISOTypesDescriptions.pdf) is a description of how a building's structure is supported. The method will return an integer between 1 and 6 that represents the name of the construction type. The _isUsingIMS_ parameter specifies which dictionary the method should use for conversion: the company proprietary database has its own identification numbers for these types for some reason, so in order to support both regular types and our types, the method also returns an integer between 1 and 6 that our database represents the construction type as when _isUsingIMS_ is set to true.  

```csharp
using WKFCBusinessRules;

string constrType = Context.Text;
Context.Text = WKFCLogic.ConvertConstrTypeToInteger(constrType, false); // Using regular ISO conversion
// Context.Text = WKFCLogic.ConvertConstrTypeToInteger(constrType, true); <--- Using the IMS representation conversion
```