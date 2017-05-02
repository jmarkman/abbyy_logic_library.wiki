## GetFirstBuildingNumber(string userInputStreet)
**Parameter**: _userInputStreet_, a string representation of the street  
**Returns**: the street number contained within, represented as a string  

This code block is used often enough to warrant its own method. It should only be used with a street, not a complete address. That is:  

    123 Baseball Way, Somewhere, NY, 12345  

should be  

    123 Baseball Way  

We have this kind of setup with ABBYY Flexicapture due to how we import information into our proprietary database system. It should work on either of the two above examples, but I suggest using it with just streets lest someone provide the correct info out of order on the Acord sheet. Honestly, that's the motivation for most of these methods.

```csharp
using WKFCBusinessRules;

string street1 = Context.Text;
Context.Text = WKFCLogic.GetFirstBuildingNumber(street1);
``` 