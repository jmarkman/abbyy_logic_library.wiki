## ParseAddress(string userInputAddress)
**Parameter**: _userInputAddress_, the address of the property as a string  
**Returns**: A custom object called ABBYYLocation, which is simply a collection of strings

Since we don't actually process more than ~1500 locations/day, Google's Geocoding API service free tier fits this project like a glove for now. The method accepts an address as a string, passes it to the API, and receives a custom object in return that contains the results from the JSON provided by the Geocoding API. The object follows our in-house naming consistency:

singleBldg = Building Number  
st1 = Street  
st2 = Suite/Building number  
city, county, state, and zip are self-explanatory  

```csharp
using WKFCBusinessRules;

string address = Context.Text;
var location = WKFCLogic.ParseAddress(address);

Context.Field("Single Physical Building #").Text = location.singleBldg;
Context.Field("Street 1").Text = location.st1;
Context.Field("Street 2").Text = location.st2;
Context.Field("City").Text = location.city;
Context.Field("County").Text = location.county;
Context.Field("State").Text = location.state;
Context.Field("Zip").Text = location.zip;
```