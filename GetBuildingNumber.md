## GetFirstBuildingNumber(string userInputStreet, bool getFirst)
**Parameter**: _userInputStreet_, a string representation of the street and _getFirst_, a boolean value
**Returns**: the street number contained within, represented as a string  

This method extracts the building number from the street name. With a true/false boolean parameter, the user can specify whether or not they want only the first building number or the whole number range. This method should primarily be used with a street, not a complete address. That is:  

    123 Baseball Way, Somewhere, NY, 12345  
    345-367 Football Lane, Somewhere, NY, 12345

should be  

    123 Baseball Way  
    345-367 Football Lane  

and should return  

    123  
    345-367  

We have this kind of setup with ABBYY Flexicapture due to how we import information into our proprietary database system. It should work on either of the two above examples, but I suggest using it with just streets lest someone provide the correct info out of order on the Acord sheet. Honestly, that's the motivation for most of these methods.

```csharp
using WKFCBusinessRules;

string street1 = Context.Text;
Context.Field("singleBldg").Text = WKFCLogic.GetBuildingNumber(street1, true);
Context.Field("physBldg").Text = WKFCLogic.GetBuildingNumber(street1, false);
``` 