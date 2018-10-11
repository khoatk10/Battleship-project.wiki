## Coding Standard for battleship 
Coding standard and convention is important in a team to give the useful purposes:
*  Creating a coherent look to the code, it can focus on the content
*  It can help other team members to understand the code quickly and speed up the overall development process
* It has the capability of modifying and maintaining the code before and after production
* It can give a chance to practice C# best practices 
### Do

* PascalCasing for class names and method names (e.g PlayerActivity, PlayerStistics) 
* camelCasing for method arguments and local variables (e.g currentturn, hitCoordinate)
* Predefined type names from system type names (e.g Int16, Single, UInt64)
* Noun or noun phrases to name a class (e.g Player, Submarine, Ship)
* Interface names are noun or adjectives (e.g IShipCollection)
* Curly brackets vertically aligned
* All member variables declared at the top of a class, sometimes it is static variables 
* Singular names used for enums
### Do Not / Avoid
* Hungarian notation or any other type identification in identifiers (e.g. iCounter, strName)
* Screaming Caps for constants or readonly variables (e.g. SHIPTYPE, SHIPCOUNT)
* Abbreviations, with exceptions to abbreviations commonly used as names
* Underscores in identifiers, with exceptions to private static variables
* Explicitly specify a type of an enum or values of enums *suffix enum names with Enum
More details, the documentation and more information of naming convention can be found here:

https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/inside-a-program/coding-conventions

