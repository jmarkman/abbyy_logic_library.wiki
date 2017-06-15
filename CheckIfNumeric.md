### CheckIfNumeric(string userInputNumber)
**Parameters**: _userInputNumber_ are string representations of those four location monetary values  
**Returns**: the input number as a string  

This shouldn't really be its own method but I've had to check if what a broker wrote on an Acord is an actual number enough that I'm not going to write out a TryParse code block in the scripting module for every field. Consider the following:  

Say a broker sends in an application form and lists a building as being at location 1, building number "3B." To our input system, there is no 3B. There's location 1, building _4_, but not 3B.  

```csharp
using WKFCBusinessRules;

Context.Text = WKFCLogic.CheckIfNumeric(Context.Text);
```
If TryParse returns false, the method will return null and allow the verification to proceed uninhibited.