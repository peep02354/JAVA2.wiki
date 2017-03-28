1. Why is Java called the “Platform Independent Programming Language”?
ans: Because after execute code, you can run it at any platform that have java.
2. What is the difference between JDK and JRE?
ans: JDK is develop program that use for execution and development. JRE use only for execution.
3. What are the primitive data types supported by Java? What is “Autoboxing and Unboxing”? 
ans: Primitive data are byte, int, long, short, float, double, Boolean, char. Autoboxing will automatic convert the primitive types to their corresponding object wrapper classes. Unboxing will convert there object wrapper classes to their  corresponding primitive values.
4. What does the “static” keyword as seen in “public static void main(String[] args)” mean?
ans:  If use static, in your code have to return values(System.out.print).
5. Why can’t you access “non-static variables” in the “static” context?
ans: Because it is not in the static field. You have to make it static to join the field. 
6. What is a constructor? What does a “default constructor” look like?
ans: Constructor use to initialize the object. 

     public Constructor(){

     }

7. What is the difference between String s1 = new String(“CSC105”); and String s2 = “CSC105”;?
ans: s1 is create a new instance of string object but s2 is an instance of string constant pool.
8. What is the difference between the “==” operator and the “equals” method?
ans: == is to compare two values. Equal  use to set the values of that object.
9. What is the difference between the “String”, “StringBuilder”, and “StringBuffer” classes?
ans: String is mutable class but StringBuilder and StringBuffer is immutable class.
10. What is the difference between the “final” keyword and the “finally” keyword?
ans: Final mean the values can't change. Finally is keyword that take care of mistake program.
11. What are Java’s “enum” classes?
ans: It a class that have enum type. Enum type  is a special variable that must be a constant value.The enum class are the set of constant values .
12. What are the basic “Interfaces” of the Java Collections Framework (JCF)?
ans:
java.util.Set 
java.util.SortedSet 
java.util.NavigableSet  
java.util.Queue 
java.util.concurrent.BlockingQueue 
java.util.concurrent.TransferQueue 
java.util.Deque 
java.util.concurrent.BlockingDeque