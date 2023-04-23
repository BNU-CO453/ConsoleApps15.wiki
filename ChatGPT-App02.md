# ChatGPT version of App02
You might want to view this video that shows how ChatGPT can help you learn a programming language such as Python.

[How to learn to code FAST using ChatGPT (it's a game changer seriously)](https://www.youtube.com/watch?v=VznoKyh6AXs&t=1003s&ab_channel=TinaHuang)

## My question to ChatGPT
![ChatGPT](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/ChatGPT_BMI.jpg)

## Full Code Produced
~~~cs
using System;

namespace BMICalculator
{
    class Program
    {
        static void Main(string[] args)
        {
            // Ask user for weight in kilograms
            Console.Write("Enter your weight in kilograms: ");
            double weight = Convert.ToDouble(Console.ReadLine());

            // Ask user for height in meters
            Console.Write("Enter your height in meters: ");
            double height = Convert.ToDouble(Console.ReadLine());

            // Calculate BMI
            double bmi = CalculateBMI(weight, height);

            // Display BMI
            Console.WriteLine("Your BMI is: " + bmi.ToString("F2"));

            // Check BMI category
            string bmiCategory = GetBMICategory(bmi);
            Console.WriteLine("BMI Category: " + bmiCategory);

            Console.ReadLine();
        }

        // Method to calculate BMI
        static double CalculateBMI(double weight, double height)
        {
            // BMI formula: weight / (height * height)
            double bmi = weight / (height * height);
            return bmi;
        }

        // Method to get BMI category
        static string GetBMICategory(double bmi)
        {
            string bmiCategory;

            if (bmi < 18.5)
            {
                bmiCategory = "Underweight";
            }
            else if (bmi >= 18.5 && bmi < 24.9)
            {
                bmiCategory = "Normal weight";
            }
            else if (bmi >= 25 && bmi < 29.9)
            {
                bmiCategory = "Overweight";
            }
            else if (bmi >= 30)
            {
                bmiCategory = "Obese";
            }
            else
            {
                bmiCategory = "Unknown";
            }

            return bmiCategory;
        }
    }
}
~~~

[ChatGPT4 and Blazor Web Assembly Apps](https://www.youtube.com/watch?v=fFMr3lFW81Q&ab_channel=PatrickGod)