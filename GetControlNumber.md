## GetControlNumber(string subjectLine)
**Parameter**: _subjectLine_, the subject line of the email containing the documents to be read via OCR as a string  
**Returns**: the company-specific identification number for the account in our database as a string  

Our workflow process involves users sending emails to an inbox that ABBYY listens to. In these emails contains the proprietary ID number associated with the insurance business account wrapped in brackets, parentheses, or curly braces (don't tell anyone about the latter two until they find out!). This method will seek out those enclosures, extract the identification number from them, and return it.

```csharp
using WKFCBusinessRules;

string controlNumber = Context.Text;
Context.Text = WKFCLogic.GetControlNumber(controlNumber);
``` 