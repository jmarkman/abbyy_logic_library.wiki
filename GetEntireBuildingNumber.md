## GetEntireBuildingNumber(string userInputStreet)
**Parameter**: _userInputStreet_, a string representation of the street  
**Returns**: the street number contained within, represented as a string  

This code block is also used often enough to warrant its own method apart from GetFirstBuildingNumber. Like GetFirstBuildingNumber, it should only be used with a street, not a complete address. That is, the following input:  

    123-145 Baseball Way, Somewhere, NY, 12345  

should be:  

    123-145 Baseball Way  

for accuracy. We have this kind of setup with ABBYY Flexicapture due to how we import information into our proprietary database system. It should work on either of the two above examples, but I suggest using it with just streets lest someone provide the correct info out of order on the Acord sheet. Honestly, that's the motivation for most of these methods.

As opposed to the previous method, this will return "123-145". 

```csharp
using WKFCBusinessRules;

string street1 = Context.Text;
Context.Text = WKFCLogic.GetEntireBuildingNumber(street1);
``` 