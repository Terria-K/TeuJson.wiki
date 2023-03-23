## Installation

Install these two required packages and restore your project.

```console
dotnet add package TeuJson --version 2.1.0
dotnet add package TeuJson.Generator --version 2.1.0
```

## Creating your first class with Json

```C#
// Unlike most libraries, TeuJson uses interfaces instead of an attribute on a type.
// This is much cleaner way to specify the type if it can serialized or deserialized.
public partial class Person : IDeserialize, ISerialize
{
    [Name("name")]
    public string Name { get; set; }
    public int Age { get; set; }
    [Ignore]
    public string Location { get; set; }
    [TeuObject]
    public string City;
}
```

## Serializing your class into Json object
```c#
var person = new Person { 
  Name = "John Anthony",
  Age = 32,
  Location = "North Pole",
  City = "Santa's City"
};
JsonValue serialized = JsonConvert.Serialize(person);
JsonTextWriter.WriteToFile("person.json", person);
```

## Deserializing a Json object into your class
```c#
JsonValue johnJson = JsonTextReader.FromFile("person.json");
Person john = JsonConvert.Deserialize<Person>(johnJson);
```

## Turning Json object into a string
It was fairly simple, just use `ToString()`
```c#
JsonValue johnJson = JsonTextReader.FromFile("person.json");
string text = johnJson.ToString();
```

**The output text will be:**
```json
{
  "name": "John Anthony",
  "Age": 32,
  "City": "Santa's City"
}
```

**Why it's missing a `Location`, we defined that in the class?**

Because we marked it with `[TeuIgnore]`, that means, it is completely ignored when it is being serialized or deserialized.

**Why the `name` is not capitalized or in PascalCase like in the class?**

Because we marked it with `[Name("name")]`, that means if we deserialized or serialized that variable, it is recognized with that name.