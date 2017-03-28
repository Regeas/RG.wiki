1. Why is Java called the “Platform Independent Programming Language”?  
Ans. - Code that executed by java can run on any platform without recompiled.

2. What is the difference between JDK and JRE?   
Ans. - The Java Runtime Environment (JRE) is the Java Virtual Machine (JVM) that executed your code.  
       The Java Development Kit (JDK) is the software, including JRE , compilers and tools.

3. What are the primitive data types supported by Java? What is “Autoboxing and Unboxing”?   
Ans. - The Data Types supported by Java are byte, short, int, long, float, double, boolean, char.  
       Autoboxing is the conversion made between the Java primitive types and their corresponding object wrapper classes.  
       unboxing is conversion that goes the other way.  

4. What does the “static” keyword as seen in “public static void main(String[] args)” mean?  
Ans. - static is the method that can access objects instance of class.  

5. Why can’t you access “non-static variables” in the “static” context?  
Ans. - non-static variables are instance variables need to create an instance of the class before call it.  
       static context create when the class is load for the first time and not during instance creation.  

6. What is a constructor? What does a “default constructor” look like?  
Ans. - constructor is method that invoke data for the object.  
       The default constructor is the no-argument constructor.  
  
7. What is the difference between String s1 = new String(“CSC105”); and String s2 = “CSC105”;?
Ans. - s1 is constant.  
       s2 is variable.  
       if we use ‘==’ operation , s1 != s2  
       but if we use ‘equals()’ s1 == s2  
  
8. What is the difference between the “==” operator and the “equals” method?  
Ans. - == operator compares two variable and check both values.  
       equals() is a method for String used to compare two string and check are they equal.  
9. What is the difference between the “String”, “StringBuilder”, and “StringBuffer” classes?  
Ans. - String once created can not be changed object  
       StringBuffer can change the value of the object .It safer than StringBuilder.  
       StringBuilder can change the value of the object .It faster than StringBuffer.  
  
10. What is the difference between the “final” keyword and the “finally” keyword?  
Ans. - final used to make variable, method and class to unchangeable.  
 finally is used in a try/catch statement to execute code.  
  
11. What are Java’s “enum” classes?   
Ans. - Enum is a custom variable type. This will consist of a number of members.  
  
12. What are the basic “Interfaces” of the Java Collections Framework (JCF)?  
Ans. - 1. java.util.Set  
       2. java.util.SortedSet  
       3. java.util.NavigableSet  
       4. java.util.Queue  
       5. java.util.concurrent.BlockingQueue  
       6. java.util.concurrent.TransferQueue  
       7. java.util.Deque  
       8. java.util.concurrent.BlockingDeque  


