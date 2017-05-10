The abbyy_logic_library is an easy to understand, easy to use library for my workplace's utilization of ABBYY Flexicapture. The business logic contained within consists of general use cases that can apply to most other businesses, but is also tailored to our specific input needs. While it is entirely possible to write out all of these methods in the ABBYY script window, having this custom library serves several purposes, two of which are generally important: it creates a solid level of abstraction and results in cleaner and far less verbose code. It may be a small library, but these two purposes make it worth it.  

All of the methods provided are static, and are accessed with WKFCLogic.[method]

There is one external dependency for this library, [Json.NET](http://www.newtonsoft.com/json). I don't think that a library as maintained as Json.NET is going to have its own PadLeft apocalypse, but it should be noted regardless. I don't think anyone is actually going to utilize this library except my team, but on the off chance that someone is able to utilize it, be aware that you'll have to include Json.NET as well.

Click on a method in the sidebar for more information, or see the list below.  

- [AdjustProtectionClass](https://github.com/jmarkman/abbyy_logic_library/wiki/AdjustProtectionClass)
- [AdjustYearBuilt](https://github.com/jmarkman/abbyy_logic_library/wiki/AdjustYearBuilt)
- [ConvertConstrTypeToInteger](https://github.com/jmarkman/abbyy_logic_library/wiki/ConvertConstrTypeToInteger)
- [GetControlNumber](https://github.com/jmarkman/abbyy_logic_library/wiki/GetControlNumber)
- [GetFirstBuildingNumber](https://github.com/jmarkman/abbyy_logic_library/wiki/GetFirstBuildingNumber)
- [GetEntireBuildingNumber](https://github.com/jmarkman/abbyy_logic_library/wiki/GetEntireBuildingNumber)
- [ParseAddress](https://github.com/jmarkman/abbyy_logic_library/wiki/ParseAddress)
- [RemoveCountySuffix](https://github.com/jmarkman/abbyy_logic_library/wiki/RemoveCountySuffix)
- [sumTIV](https://github.com/jmarkman/abbyy_logic_library/wiki/sumTIV)