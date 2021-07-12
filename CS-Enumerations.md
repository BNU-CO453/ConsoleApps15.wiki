This page summarises joint work between Derek Peacock and Andrei Cruceru
## C# Enumerations - Alternative Values
By default each enumeration value is an **int**, with the first value being 0, and the second value 1, and so on.  Displaying them as their name is is straight forward.  If however you want to display them as a different value it is more difficult, although giving them different integer values is easy.

~~~csharp
    public enum MyEnum
    {
        FirstValue = 2,
        SecondValue = 4,
        ThirdValue = 6
    }
~~~
## Extending a single enumeration
If you would like to display the values in a more user friendly way e.g. "First Value", then one way is to create an **extension** method.  You cannot add methods and values to the enumeration in the way java can.  Extension methods can be added to classes and enumerations in C# without modifying the orginal class or enumeration.  However this way an extension method is needed for each different enumeration.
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
## Data Annotations
One of the strengths of ASP.NET is the ability to add annotations to data types and values.  You can easily add annotations to an enumeration but you must use System.ComponentModel and System.ComponentModel.DataAnnotations as shown below:-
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
## EnumHelper Class
The following EnumHelper class can be copied and added to your Helpers folder in your Console application or your Web Project.  It can be used as illustrated in the next section (Using EnumHelper).
~~~csharp
using System.ComponentModel;
using System.ComponentModel.DataAnnotations;
using System.Reflection;

namespace ConsoleAppProject.Helpers
{
    public static class EnumHelper<T>
    {
        public static string GetDescription(Enum @enum)
        {
            if (@enum == null)
                return null;

            string description = @enum.ToString();

            try
            {
                FieldInfo fi = @enum.GetType().GetField(@enum.ToString());

                DescriptionAttribute[] attributes = (DescriptionAttribute[])fi.GetCustomAttributes(typeof(DescriptionAttribute), false);

                if (attributes.Length > 0)
                    description = attributes[0].Description;
            }
            catch
            {
            }

            return description;
        }

        public static string GetName(T value)
        {
            var fieldInfo = value.GetType().GetField(value.ToString());

            var descriptionAttributes = fieldInfo.GetCustomAttributes(
                typeof(DisplayAttribute), false) as DisplayAttribute[];

            if (descriptionAttributes == null) return string.Empty;
            return (descriptionAttributes.Length > 0) ? descriptionAttributes[0].Name : value.ToString();
        }
    }
}
~~~
## Using EnumHelper
To use the EnumHelper you must have the following using list:-
~~~csharp
using System.ComponentModel;
using System.ComponentModel.DataAnnotations;
using ConsoleAppProject.Helpers;
~~~
You can then use the helper to access a name or a description associated with each enumeration value
~~~csharp
    var testDescription = EnumHelper<Grades>.GetDescription(grade);
    var testName = EnumHelper<Grades>.GetName(grade);
~~~
string can be used instead of var, if var is used the system will work out what type of data the variables are (like in JavaScript)
## Alternative Extension Method (Andrei)
Another way is to add another Extension method to the ExtensionsMethods class
~~~csharp
using System;
using System.Linq;
using System.Reflection;

namespace ConsoleAppProject.Helpers
{
    public static class ExtensionMethods
    {

        /// <summary>
        /// Discovered by Andrei Cruceru Where ??
        /// Much better as it works for any enumeration but needs
        /// using System.ComponentModel;
        /// using System.ComponentModel.DataAnnotations;
        /// When used.
        /// </summary>

        public static TAttribute GetAttribute<TAttribute>(this Enum enumValue)
            where TAttribute : Attribute
        {
            return enumValue.GetType()
                .GetMember(enumValue.ToString())
                .First()
                .GetCustomAttribute<TAttribute>();
        }

~~~
## Using the GetAttribute() extension method
~~~csharp
            Console.WriteLine("\nDiscovered by Andrei!\n");
            var gradeName = grade.GetAttribute<DisplayAttribute>().Name;
            Console.WriteLine($"Grade Name = {gradeName}");

            var gradeDescription = grade.GetAttribute<DescriptionAttribute>().Description;
            Console.WriteLine($"Grade Description = {gradeDescription}");
~~~