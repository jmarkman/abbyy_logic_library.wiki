The abbyy_logic_library is an easy to understand, easy to use library for my workplace's utilization of ABBYY Flexicapture. The business logic contained within consists of general use cases that can apply to most other businesses, but is also tailored to our specific input needs. While it is entirely possible to write out all of these methods in the ABBYY script window, having this custom library serves several purposes, two of which are generally important: it creates a solid level of abstraction and results in cleaner and far less verbose code. It may be a small library, but these two purposes make it worth it.  

All of the methods provided are static, and are accessed with WKFCLogic.[method]

## AdjustYearBuilt(string userInputYear)
**Parameter**: _userInputYear_, a string version of the year provided via the OCR  
**Returns**: the expanded version of the year as a string

AdjustYearBuilt handles input years that end in dates like "76" and "07" via CultureInfo.Calendar's method.  

```csharp
string twoDigitYear = Context.Text;
Context.Text = WKFCLogic.AdjustYearBuilt(twoDigitYear);
```

## RemoveCountySuffix(string userInputCounty)
**Parameter**: _userInputCounty_, a string version of the county provided via OCR  
**Returns**: the input minus "county," as ordained by company business logic, returned as a string

No matter what, if a county name actually ends in county, it should be removed to conform with how the data entry has worked over the years.

    string theCounty = Context.Text;
    Context.Text = WKFCLogic.RemoveCountySuffix(theCounty);
  

## AdjustProtectionClass(string userInputProtCl)
**Parameter**: _userInputProtCl_, a string version of the [protection class](http://www.namic.org/learn/Und_guide/Chapter2_3/2_12.htm) provided via OCR  
**Returns**: the protection class as a single digit, returned as a string  

[Protection class](http://www.namic.org/learn/Und_guide/Chapter2_3/2_12.htm) is a rating that says how well or poorly protected a given location is from a fire. Our company has all protection class codes 1-9 listed as singular digits, but sometimes they come in from insurance brokers as "01". This method will resolve that.

    string protCl = Context.Text;
    Context.Text = WKFCLogic.AdjustProtectionClass(protCl);
  
## GetControlNumber(string subjectLine)
**Parameter**: _subjectLine_, the subject line of the email containing the documents to be read via OCR as a string  
**Returns**: the company-specific identification number for the account in our database as a string  

Our workflow process involves users sending emails to an inbox that ABBYY listens to. In these emails contains the proprietary ID number associated with the insurance business account wrapped in brackets, parentheses, or curly braces (don't tell anyone about the latter two until they find out!). This method will seek out those enclosures, extract the identification number from them, and return it.

    string controlNumber = Context.Text;
    Context.Text = WKFCLogic.GetControlNumber(controlNumber);
  
## ConvertConstrTypeToInteger(string userInputConstrtype)
