# C# Enumerations - Alternative Values
By default each enumeration value is an **int**, with the first value being 0, and the second value 1, and so on.  Displaying them as their name is is straight forward.  If however you want to display them as a different value it is more difficult, although giving them different integer values is easy.

~~~csharp
    public enum MyEnum
    {
        FirstValue = 2,
        SecondValue = 4,
        ThirdValue = 6
    }
~~~
If you would like to display the values in a more user friendly way e.g. "First Value", then one way is to create an **extension** method.  You cannot add methods and values to the enumeration in the way java can.  Extension methods can be added to classes and enumerations in C# without modifying the orginal class or enumeration.
~~~csharp
    public static class ExtensionMethods
    {
        public static string GetEnumDescription(this MyEnum e)
        {
            switch (e)
            {
                case MyEnum.FirstValue:
                    return "First Friendly Value";

                case MyEnum.SecondValue:
                    return "Second Friendly Value";

                case MyEnum.ThirdValue:
                    return "Third Friendly Value";
            }
            return "No description found!!";
        }
~~~
The description or alternative name can then be accessed e.g.
~~~csharp
    private MyEnum enum= MyEnum.FirstValue;
    ...
    Console.WriteLine(enum.GetEnumDescription());
~~~
# Data Annotations
One of the strengths of ASP.NET is the ability to add annotations to data types and values.  You can easily annotate an enumeration, but I could not get the associated methods I found in StackOverflow to work.  If you find a way please let me know
~~~csharp
using System.ComponentModel;
using System.ComponentModel.DataAnnotations;

namespace ConsoleAppProject.Helpers
{    
    public enum MyEnum
    {
        [Display(Name = "First Value")]
        [Description("This is the First Value")]
        FirstValue = 2,
        
        [Description("This is the Second Value")]
        [Display(Name = "Second Value")]
        SecondValue = 4,
        
        [Description("This is the Third Value")]
        [Display(Name = "Third Value")]
        ThirdValue = 6
    }
}
~~~