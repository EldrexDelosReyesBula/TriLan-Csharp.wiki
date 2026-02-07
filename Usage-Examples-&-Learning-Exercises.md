# 📚 **Usage Examples & Learning Exercises**

## 🚀 **Beginner Examples**

### **1. Hello World & Basic Output**
```csharp
using System;

class Program
{
    static void Main()
    {
        Console.WriteLine("Hello, TriLan C#!");
        Console.WriteLine($"Current time: {DateTime.Now}");
        Console.WriteLine($"Date: {DateTime.Today:yyyy-MM-dd}");
        Console.WriteLine($"Day of week: {DateTime.Now.DayOfWeek}");
    }
}
```

### **2. Variables and Data Types**
```csharp
using System;

class VariablesDemo
{
    static void Main()
    {
        // Different data types
        int age = 25;
        double price = 19.99;
        string name = "Alice";
        bool isStudent = true;
        char grade = 'A';
        
        Console.WriteLine($"Name: {name}");
        Console.WriteLine($"Age: {age}");
        Console.WriteLine($"Price: ${price:F2}");
        Console.WriteLine($"Student: {isStudent}");
        Console.WriteLine($"Grade: {grade}");
        
        // Type conversion
        string input = "42";
        int number = int.Parse(input);
        Console.WriteLine($"Parsed number: {number}");
    }
}
```

### **3. Simple Calculator (Enhanced)**
```csharp
using System;

class Calculator
{
    static void Main()
    {
        Console.WriteLine("=== Simple Calculator ===");
        
        Console.Write("Enter first number: ");
        double num1 = Convert.ToDouble(Console.ReadLine());
        
        Console.Write("Enter operation (+, -, *, /, %): ");
        char operation = Console.ReadKey().KeyChar;
        Console.WriteLine();
        
        Console.Write("Enter second number: ");
        double num2 = Convert.ToDouble(Console.ReadLine());
        
        double result = operation switch
        {
            '+' => num1 + num2,
            '-' => num1 - num2,
            '*' => num1 * num2,
            '/' => num2 != 0 ? num1 / num2 : throw new DivideByZeroException(),
            '%' => num1 % num2,
            _ => throw new InvalidOperationException("Invalid operation");
        };
        
        Console.WriteLine($"\n{num1} {operation} {num2} = {result:F2}");
        Console.WriteLine($"Result in different formats:");
        Console.WriteLine($"  Decimal: {result:F2}");
        Console.WriteLine($"  Scientific: {result:E2}");
        Console.WriteLine($"  Currency: ${result:F2}");
    }
}
```

### **4. Temperature Converter**
```csharp
using System;

class TemperatureConverter
{
    static void Main()
    {
        Console.WriteLine("=== Temperature Converter ===");
        Console.WriteLine("1. Celsius to Fahrenheit");
        Console.WriteLine("2. Fahrenheit to Celsius");
        Console.Write("Choose conversion (1 or 2): ");
        
        int choice = int.Parse(Console.ReadLine());
        
        if (choice == 1)
        {
            Console.Write("Enter Celsius: ");
            double celsius = double.Parse(Console.ReadLine());
            double fahrenheit = (celsius * 9/5) + 32;
            Console.WriteLine($"{celsius}°C = {fahrenheit:F1}°F");
        }
        else if (choice == 2)
        {
            Console.Write("Enter Fahrenheit: ");
            double fahrenheit = double.Parse(Console.ReadLine());
            double celsius = (fahrenheit - 32) * 5/9;
            Console.WriteLine($"{fahrenheit}°F = {celsius:F1}°C");
        }
        else
        {
            Console.WriteLine("Invalid choice!");
        }
        
        // Bonus: Display comparison
        Console.WriteLine("\nCommon temperature comparisons:");
        Console.WriteLine("Water freezes at: 0°C = 32°F");
        Console.WriteLine("Room temperature: 20°C = 68°F");
        Console.WriteLine("Human body temp: 37°C = 98.6°F");
        Console.WriteLine("Water boils at: 100°C = 212°F");
    }
}
```

## 🔢 **Control Flow Examples**

### **5. Number Guessing Game**
```csharp
using System;

class GuessingGame
{
    static void Main()
    {
        Random random = new Random();
        int secretNumber = random.Next(1, 101);
        int attempts = 0;
        int maxAttempts = 7;
        
        Console.WriteLine("=== Number Guessing Game ===");
        Console.WriteLine($"I'm thinking of a number between 1 and 100.");
        Console.WriteLine($"Can you guess it in {maxAttempts} attempts or less?");
        
        while (attempts < maxAttempts)
        {
            attempts++;
            Console.Write($"\nAttempt #{attempts}: Enter your guess: ");
            
            if (int.TryParse(Console.ReadLine(), out int guess))
            {
                if (guess == secretNumber)
                {
                    Console.WriteLine($"🎉 Congratulations! You guessed it in {attempts} attempts!");
                    return;
                }
                else if (guess < secretNumber)
                {
                    Console.WriteLine("Too low! Try a higher number.");
                }
                else
                {
                    Console.WriteLine("Too high! Try a lower number.");
                }
                
                Console.WriteLine($"Attempts left: {maxAttempts - attempts}");
            }
            else
            {
                Console.WriteLine("Invalid input! Please enter a number.");
                attempts--; // Don't count invalid attempts
            }
        }
        
        Console.WriteLine($"\n💔 Game over! The number was {secretNumber}.");
        Console.WriteLine("Better luck next time!");
    }
}
```

### **6. FizzBuzz Challenge**
```csharp
using System;

class FizzBuzz
{
    static void Main()
    {
        Console.WriteLine("=== FizzBuzz Challenge ===");
        Console.Write("Enter maximum number: ");
        int max = int.Parse(Console.ReadLine());
        
        Console.WriteLine("\nResults:");
        for (int i = 1; i <= max; i++)
        {
            if (i % 15 == 0)
                Console.WriteLine("FizzBuzz");
            else if (i % 3 == 0)
                Console.WriteLine("Fizz");
            else if (i % 5 == 0)
                Console.WriteLine("Buzz");
            else
                Console.WriteLine(i);
        }
        
        // Alternative using switch expression (C# 8+)
        Console.WriteLine("\nAlternative implementation:");
        for (int i = 1; i <= Math.Min(max, 20); i++) // Show first 20
        {
            string output = (i % 3, i % 5) switch
            {
                (0, 0) => "FizzBuzz",
                (0, _) => "Fizz",
                (_, 0) => "Buzz",
                _ => i.ToString()
            };
            Console.WriteLine(output);
        }
    }
}
```

## 📊 **Arrays & Collections**

### **7. Student Grade Calculator**
```csharp
using System;
using System.Collections.Generic;
using System.Linq;

class GradeCalculator
{
    static void Main()
    {
        Console.WriteLine("=== Student Grade Calculator ===");
        
        List<double> grades = new List<double>();
        
        // Input grades
        while (true)
        {
            Console.Write("Enter a grade (0-100) or 'done' to finish: ");
            string input = Console.ReadLine();
            
            if (input.ToLower() == "done")
                break;
            
            if (double.TryParse(input, out double grade) && grade >= 0 && grade <= 100)
            {
                grades.Add(grade);
                Console.WriteLine($"Grade {grade} added. Total: {grades.Count}");
            }
            else
            {
                Console.WriteLine("Invalid grade! Please enter 0-100 or 'done'.");
            }
        }
        
        if (grades.Count == 0)
        {
            Console.WriteLine("No grades entered.");
            return;
        }
        
        // Calculations
        double average = grades.Average();
        double highest = grades.Max();
        double lowest = grades.Min();
        
        // Letter grade
        string letterGrade = average switch
        {
            >= 90 => "A",
            >= 80 => "B",
            >= 70 => "C",
            >= 60 => "D",
            _ => "F"
        };
        
        // Display results
        Console.WriteLine("\n=== Grade Report ===");
        Console.WriteLine($"Number of grades: {grades.Count}");
        Console.WriteLine($"Grades: {string.Join(", ", grades)}");
        Console.WriteLine($"Average: {average:F2}");
        Console.WriteLine($"Highest: {highest:F2}");
        Console.WriteLine($"Lowest: {lowest:F2}");
        Console.WriteLine($"Letter Grade: {letterGrade}");
        
        // Grade distribution
        Console.WriteLine("\nGrade Distribution:");
        var groups = grades.GroupBy(g => g / 10)
                          .Select(g => new { Range = $"{g.Key * 10}-{g.Key * 10 + 9}", Count = g.Count() })
                          .OrderBy(g => g.Range);
        
        foreach (var group in groups)
        {
            Console.WriteLine($"  {group.Range}: {group.Count} student(s)");
        }
    }
}
```

### **8. Fibonacci Sequence Generator**
```csharp
using System;
using System.Collections.Generic;

class FibonacciGenerator
{
    static void Main()
    {
        Console.WriteLine("=== Fibonacci Sequence Generator ===");
        Console.Write("Enter number of terms (1-50): ");
        
        if (int.TryParse(Console.ReadLine(), out int n) && n > 0 && n <= 50)
        {
            Console.WriteLine($"\nFirst {n} Fibonacci numbers:");
            
            List<long> fibonacci = new List<long>();
            
            for (int i = 0; i < n; i++)
            {
                if (i <= 1)
                {
                    fibonacci.Add(i);
                }
                else
                {
                    fibonacci.Add(fibonacci[i-1] + fibonacci[i-2]);
                }
                
                Console.Write($"{fibonacci[i]} ");
                
                // Formatting for readability
                if ((i + 1) % 10 == 0)
                    Console.WriteLine();
            }
            
            // Additional statistics
            Console.WriteLine($"\n\nStatistics:");
            Console.WriteLine($"Sum of first {n} terms: {fibonacci.Sum()}");
            Console.WriteLine($"Average: {(double)fibonacci.Sum() / n:F2}");
            
            if (n >= 2)
            {
                double goldenRatio = (double)fibonacci[^1] / fibonacci[^2];
                Console.WriteLine($"Ratio of last two terms: {goldenRatio:F6}");
                Console.WriteLine($"Golden Ratio (φ): {1.618033988749:F6}");
                Console.WriteLine($"Difference: {Math.Abs(goldenRatio - 1.618033988749):E6}");
            }
        }
        else
        {
            Console.WriteLine("Invalid input! Please enter a number between 1 and 50.");
        }
    }
}
```

## 🏗️ **Object-Oriented Programming**

### **9. Bank Account System**
```csharp
using System;
using System.Collections.Generic;

// Base Account class
public abstract class Account
{
    public string AccountNumber { get; protected set; }
    public string Owner { get; set; }
    public decimal Balance { get; protected set; }
    
    public Account(string accountNumber, string owner, decimal initialBalance)
    {
        AccountNumber = accountNumber;
        Owner = owner;
        Balance = initialBalance;
    }
    
    public virtual void Deposit(decimal amount)
    {
        if (amount > 0)
        {
            Balance += amount;
            Console.WriteLine($"Deposited ${amount:F2}. New balance: ${Balance:F2}");
        }
        else
        {
            Console.WriteLine("Deposit amount must be positive.");
        }
    }
    
    public abstract void Withdraw(decimal amount);
    
    public virtual void DisplayInfo()
    {
        Console.WriteLine($"Account: {AccountNumber}");
        Console.WriteLine($"Owner: {Owner}");
        Console.WriteLine($"Balance: ${Balance:F2}");
    }
}

// Savings Account
public class SavingsAccount : Account
{
    public decimal InterestRate { get; private set; }
    
    public SavingsAccount(string accountNumber, string owner, decimal initialBalance, decimal interestRate)
        : base(accountNumber, owner, initialBalance)
    {
        InterestRate = interestRate;
    }
    
    public override void Withdraw(decimal amount)
    {
        if (amount > 0 && amount <= Balance)
        {
            Balance -= amount;
            Console.WriteLine($"Withdrew ${amount:F2}. New balance: ${Balance:F2}");
        }
        else
        {
            Console.WriteLine("Insufficient funds or invalid amount.");
        }
    }
    
    public void ApplyInterest()
    {
        decimal interest = Balance * InterestRate / 100;
        Balance += interest;
        Console.WriteLine($"Applied interest: ${interest:F2}. New balance: ${Balance:F2}");
    }
    
    public override void DisplayInfo()
    {
        base.DisplayInfo();
        Console.WriteLine($"Interest Rate: {InterestRate}%");
        Console.WriteLine($"Type: Savings Account");
    }
}

// Checking Account
public class CheckingAccount : Account
{
    public decimal OverdraftLimit { get; private set; }
    
    public CheckingAccount(string accountNumber, string owner, decimal initialBalance, decimal overdraftLimit)
        : base(accountNumber, owner, initialBalance)
    {
        OverdraftLimit = overdraftLimit;
    }
    
    public override void Withdraw(decimal amount)
    {
        if (amount > 0 && amount <= Balance + OverdraftLimit)
        {
            Balance -= amount;
            Console.WriteLine($"Withdrew ${amount:F2}. New balance: ${Balance:F2}");
        }
        else
        {
            Console.WriteLine("Exceeds overdraft limit or invalid amount.");
        }
    }
    
    public override void DisplayInfo()
    {
        base.DisplayInfo();
        Console.WriteLine($"Overdraft Limit: ${OverdraftLimit:F2}");
        Console.WriteLine($"Type: Checking Account");
    }
}

// Bank System Demo
class BankSystemDemo
{
    static void Main()
    {
        Console.WriteLine("=== Bank Account System ===\n");
        
        // Create accounts
        SavingsAccount savings = new SavingsAccount("SAV001", "Alice Johnson", 1000.00m, 2.5m);
        CheckingAccount checking = new CheckingAccount("CHK001", "Bob Smith", 500.00m, 200.00m);
        
        // Display initial info
        Console.WriteLine("Initial Account Information:");
        savings.DisplayInfo();
        Console.WriteLine();
        checking.DisplayInfo();
        Console.WriteLine();
        
        // Perform transactions
        Console.WriteLine("\n=== Transactions ===");
        savings.Deposit(200.00m);
        savings.Withdraw(50.00m);
        savings.ApplyInterest();
        
        Console.WriteLine();
        
        checking.Deposit(100.00m);
        checking.Withdraw(650.00m); // Should use overdraft
        checking.Withdraw(100.00m); // Should fail
        
        // Final display
        Console.WriteLine("\n=== Final Account Information ===");
        savings.DisplayInfo();
        Console.WriteLine();
        checking.DisplayInfo();
    }
}
```

### **10. Shape Hierarchy (Polymorphism)**
```csharp
using System;
using System.Collections.Generic;

// Base abstract class
public abstract class Shape
{
    public string Name { get; set; }
    public ConsoleColor Color { get; set; }
    
    public Shape(string name, ConsoleColor color = ConsoleColor.White)
    {
        Name = name;
        Color = color;
    }
    
    public abstract double CalculateArea();
    public abstract double CalculatePerimeter();
    
    public virtual void DisplayInfo()
    {
        Console.ForegroundColor = Color;
        Console.WriteLine($"\nShape: {Name}");
        Console.WriteLine($"Area: {CalculateArea():F2}");
        Console.WriteLine($"Perimeter: {CalculatePerimeter():F2}");
        Console.ResetColor();
    }
}

// Derived classes
public class Circle : Shape
{
    public double Radius { get; set; }
    
    public Circle(double radius, ConsoleColor color = ConsoleColor.Cyan) 
        : base("Circle", color);
    {
        Radius = radius;
    }
    
    public override double CalculateArea()
    {
        return Math.PI * Radius * Radius;
    }
    
    public override double CalculatePerimeter()
    {
        return 2 * Math.PI * Radius;
    }
    
    public override void DisplayInfo()
    {
        base.DisplayInfo();
        Console.WriteLine($"Radius: {Radius:F2}");
        Console.WriteLine($"Diameter: {Radius * 2:F2}");
    }
}

public class Rectangle : Shape
{
    public double Width { get; set; }
    public double Height { get; set; }
    
    public Rectangle(double width, double height, ConsoleColor color = ConsoleColor.Green)
        : base("Rectangle", color);
    {
        Width = width;
        Height = height;
    }
    
    public override double CalculateArea()
    {
        return Width * Height;
    }
    
    public override double CalculatePerimeter()
    {
        return 2 * (Width + Height);
    }
    
    public override void DisplayInfo()
    {
        base.DisplayInfo();
        Console.WriteLine($"Width: {Width:F2}");
        Console.WriteLine($"Height: {Height:F2}");
        Console.WriteLine($"Is Square: {Width == Height}");
    }
}

public class Triangle : Shape
{
    public double SideA { get; set; }
    public double SideB { get; set; }
    public double SideC { get; set; }
    
    public Triangle(double a, double b, double c, ConsoleColor color = ConsoleColor.Yellow)
        : base("Triangle", color);
    {
        SideA = a;
        SideB = b;
        SideC = c;
    }
    
    public override double CalculateArea()
    {
        // Using Heron's formula
        double s = (SideA + SideB + SideC) / 2;
        return Math.Sqrt(s * (s - SideA) * (s - SideB) * (s - SideC));
    }
    
    public override double CalculatePerimeter()
    {
        return SideA + SideB + SideC;
    }
    
    public bool IsRightTriangle()
    {
        double[] sides = { SideA, SideB, SideC };
        Array.Sort(sides);
        return Math.Abs(sides[2] * sides[2] - (sides[0] * sides[0] + sides[1] * sides[1])) < 0.0001;
    }
    
    public override void DisplayInfo()
    {
        base.DisplayInfo();
        Console.WriteLine($"Side A: {SideA:F2}");
        Console.WriteLine($"Side B: {SideB:F2}");
        Console.WriteLine($"Side C: {SideC:F2}");
        Console.WriteLine($"Is Right Triangle: {IsRightTriangle()}");
        Console.WriteLine($"Triangle Type: {GetTriangleType()}");
    }
    
    private string GetTriangleType()
    {
        if (SideA == SideB && SideB == SideC) return "Equilateral";
        if (SideA == SideB || SideB == SideC || SideA == SideC) return "Isosceles";
        return "Scalene";
    }
}

// Shape Demo
class ShapeDemo
{
    static void Main()
    {
        Console.WriteLine("=== Shape Hierarchy Demonstration ===\n");
        
        // Create a list of shapes
        List<Shape> shapes = new List<Shape>;
        {
            new Circle(5.0, ConsoleColor.Cyan),
            new Rectangle(4.0, 6.0, ConsoleColor.Green),
            new Rectangle(5.0, 5.0, ConsoleColor.Magenta),
            new Triangle(3.0, 4.0, 5.0, ConsoleColor.Yellow),
            new Triangle(5.0, 5.0, 5.0, ConsoleColor.Red);
        };
        
        // Display all shapes
        foreach (var shape in shapes)
        {
            shape.DisplayInfo();
        }
        
        // Calculate totals
        Console.WriteLine("\n=== Summary Statistics ===");
        double totalArea = 0;
        double totalPerimeter = 0;
        
        foreach (var shape in shapes)
        {
            totalArea += shape.CalculateArea();
            totalPerimeter += shape.CalculatePerimeter();
        }
        
        Console.WriteLine($"Total Shapes: {shapes.Count}");
        Console.WriteLine($"Total Area: {totalArea:F2}");
        Console.WriteLine($"Total Perimeter: {totalPerimeter:F2}");
        Console.WriteLine($"Average Area: {totalArea / shapes.Count:F2}");
        Console.WriteLine($"Average Perimeter: {totalPerimeter / shapes.Count:F2}");
        
        // Find largest and smallest shapes
        var largest = shapes.OrderByDescending(s => s.CalculateArea()).First();
        var smallest = shapes.OrderBy(s => s.CalculateArea()).First();
        
        Console.WriteLine($"\nLargest Shape by Area:");
        largest.DisplayInfo();
        
        Console.WriteLine($"\nSmallest Shape by Area:");
        smallest.DisplayInfo();
    }
}
```

## 🎯 **Learning Exercises**

### **Practice Problems (Difficulty: Easy)**
1. **Palindrome Checker**: Check if a word is the same forwards and backwards
2. **Prime Number Finder**: Generate prime numbers up to N
3. **Multiplication Table**: Print multiplication tables
4. **String Reverser**: Reverse a string without using built-in methods
5. **Simple Quiz System**: Multiple-choice quiz with scoring

### **Practice Problems (Difficulty: Medium)**
1. **Tic-Tac-Toe Game**: Two-player console game
2. **Password Generator**: Create secure passwords with options
3. **Expense Tracker**: Track income and expenses with categories
4. **Contact Manager**: Simple CRUD operations for contacts
5. **Number to Words**: Convert numbers to English words (e.g., 123 → "one hundred twenty-three")

### **Practice Problems (Difficulty: Advanced)**
1. **Sorting Visualizer**: Visualize sorting algorithms
2. **Expression Evaluator**: Parse and evaluate mathematical expressions
3. **Basic Database**: Simple file-based database system
4. **Network Chat**: Simple client-server chat application
5. **Game of Life**: Conway's Game of Life implementation

## 💡 **Tips for Learning**

### **For Beginners:**
1. **Start Simple**: Master Hello World before complex programs
2. **Read Errors Carefully**: Compiler errors are your friends
3. **Use Comments**: Document your code as you learn
4. **Experiment**: Change values and see what happens
5. **Break Problems Down**: Solve small parts one at a time

### **Practice Routines:**
```csharp
// Daily practice routine
// 1. Write a program that does something new each day
// 2. Review and refactor yesterday's code
// 3. Try to add one new feature or optimization
// 4. Test edge cases and error handling
```

### **Common Patterns to Learn:**
1. **Input/Output patterns** (Console.ReadLine/WriteLine)
2. **Loop patterns** (for, while, foreach)
3. **Condition patterns** (if-else, switch)
4. **Collection patterns** (arrays, lists, dictionaries)
5. **Object patterns** (classes, inheritance, interfaces)

---

## 🎓 **Learning Path Recommendations**

### **Week 1-2: Fundamentals**
- Basic syntax and structure
- Variables and data types
- Console input/output
- Simple calculations

### **Week 3-4: Control Flow**
- If/else statements
- Loops (for, while)
- Switch statements
- Basic error handling

### **Week 5-6: Data Structures**
- Arrays and lists
- Dictionaries and collections
- String manipulation
- File I/O basics

### **Week 7-8: Object-Oriented Programming**
- Classes and objects
- Methods and properties
- Inheritance and polymorphism
- Interfaces and abstraction

### **Week 9-10: Advanced Topics**
- LINQ queries
- Exception handling
- Delegates and events
- Basic algorithms

---

**Remember**: The best way to learn is by doing! Try modifying these examples, combine concepts from different examples, and create your own projects. Each program you write makes you a better developer! 💪

---

*Need more help? Check out our [Documentation](https://github.com/EldrexDelosReyesBula/TriLan-Csharp/wiki) or ask questions in [Discussions](https://github.com/EldrexDelosReyesBula/TriLan-Csharp/discussions)!*