Object Oriented Programming Concepts 

I say tbe CO-APIE is the basics concepts of JAVA. 

Class  = Concrete Complete implenmention 
Object = State & Behavior 
Abstraction  = Showing the highlts(summary) and hiding implementations details. 
Encapsulation = Hinding data (properties and methods) using access specifier. 
Polimorphism- polimorphism - many forms 
Inheritance - Inheritance - child class inherit parent class behavior & properties   


// Psuedo Code for all above concepts 

class Book 
{
String name ; //properties    
int price ; //properties 

//constructor 
Book(String name){
this.name = name;
}


//property as well as method     
public int add(int a,int b) // a,b are two parameters 
{
 return a+b;
}

//example of polyfirm add method with three parameters     
public int add(int a,int b,int c){
 return a+b+c;
}

public setName(String name)
{
 this.name= name; 
}
}


//Main running class 

Class School {
method : main()
{
 Book book = new Book();//default call constructor 
 book.setName('Let C');
 Book book = new Book('Let Us C');
}
method: add book
{
Book book = new Book('Humanities');
}
}


// Exmaple concrete class school 

public class School {
public static void main(String args [])
{
 Book book = new Book();//default call constructor 
 //book.setName("Let Us A");
 System.out.println(book.getName());
 Book book2 = new Book("Let Us B");
 System.out.println(book2);
 book2.setName("Let Us C");
 System.out.println(book2.getName());
}
}

// 

public class Book
{
private String name; // private to hide data example of encapsulation 

 public void setName(String name)
 {
  this.name=name;
 }
 public String getName()
 {
  return this.name;
 }
 
}

//javac compile code 

javac Book.java 


//javap decompile code 

javap Book or Book.class 


// To run class with main method 

// Compile school class 

 javac School.java 

// Run school 

java school 


// Inheritance 

// Prensently here Animal class is abstract class we also wirte as an inteface with no implemention or defalut implemention after java 8 onwords  

//Animal Parent class 

class Animal {
String name ;
public String sound()
{
 return "I have no suond please implement in my child class "; 
}
public void setName(String name)
{
 this.name= name; 
}
public String getName()
{
 return this.name; 
} 
}

//Dog 
class Dog extends Animal 
{
public string sound()
{
return "Bow bow";
}
}


//Bird 
class Bird extends Animal 
{
public string sound()
{
return "Chi Chi";
}
}


// Cat class 

class Dog extends Animal 
{
public string sound()
{
return "meow meow";
}
}

class Zoo {
public static void main(String []args)
{
 Animal dog= new Dog();//default call constructor 
 System.out.println("Dog sounds "+ dog.sound());
 Animal cat = new Cat();//default call constructor 
 System.out.println("Cat sounds "+ cat.sound());
}
}

