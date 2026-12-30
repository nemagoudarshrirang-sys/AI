Experiment 3: Student Class and Display of N Students
Aim: Create a Student class with USN, Name, Branch, and Phone, create N objects, and display them with
headings.
PROGRAM (STUDENTDETAILS.JAVA)
Java Lab Programs — Simple Practice Guide Page 4 of 12 import java.util.Scanner;
class Student {
String USN;
String Name;
String Branch;
String Phone;
Student(String USN, String Name, String Branch, String Phone) {
this.USN = USN;
this.Name = Name;
this.Branch = Branch;
this.Phone = Phone;
}
void display() {
System.out.printf("%-15s %-15s %-10s %-15s%n", USN, Name, Branch, Phone);
}
}
public class StudentDetails {
public static void main(String[] args) {
Scanner sc = new Scanner(System.in);
System.out.print("Enter number of students: ");
int N = sc.nextInt();
sc.nextLine(); // clear newline
Student[] students = new Student[N];
for (int i = 0; i < N; i++) {
System.out.println("\nEnter details of student " + (i + 1) + ":");
System.out.print("USN: ");
String usn = sc.nextLine();
System.out.print("Name: ");
String name = sc.nextLine();
System.out.print("Branch: ");
String branch = sc.nextLine();
System.out.print("Phone: ");
String phone = sc.nextLine();
students[i] = new Student(usn, name, branch, phone);
}
System.out.println("\n--------------- STUDENT DETAILS ---------------");
System.out.printf("%-15s %-15s %-10s %-15s%n", "USN", "Name", "Branch",
"Phone");
System.out.println("-----------------------------------------------");
for (int i = 0; i < N; i++) {
students[i].display();
}
sc.close();
}
}
SAMPLE OUTPUT
Java Lab Programs — Simple Practice Guide Page 5 of 12 Enter number of students: 2
Enter details of student 1:
USN: 2HN25CS106
Name: Srushti
Branch: CSE
Phone: 9634015409
Enter details of student 2:
USN: 2HN25CS108
Name: Sufiya
Branch: CSE
Phone: 6789054433
--------------- STUDENT DETAILS ---------------
USN Name Branch Phone
-----------------------------------------------
2HN25CS106 Srushti CSE 9634015409
2HN25CS108 Sufiya CSE 6789054433
Experiment 4: Polymorphism Using Shape Classes
Aim: Create superclass Shape and subclasses Circle, Triangle, and Square with draw() and erase() methods to
show runtime polymorphism.
PROGRAM (SHAPEDEMO.JAVA)
Java Lab Programs — Simple Practice Guide Page 6 of 12 class Shape {
void draw() {
System.out.println("Drawing a shape");
}
void erase() {
System.out.println("Erasing a shape");
}
}
class Circle extends Shape {
void draw() {
System.out.println("Drawing a Circle");
}
void erase() {
System.out.println("Erasing a Circle");
}
}
class Triangle extends Shape {
void draw() {
System.out.println("Drawing a Triangle");
}
void erase() {
System.out.println("Erasing a Triangle");
}
}
class Square extends Shape {
void draw() {
System.out.println("Drawing a Square");
}
void erase() {
System.out.println("Erasing a Square");
}
}
public class ShapeDemo {
public static void main(String[] args) {
Shape s;
s = new Circle();
s.draw();
s.erase();
s = new Triangle();
s.draw();
s.erase();
s = new Square();
s.draw();
s.erase();
}
}
SAMPLE OUTPUT
Java Lab Programs — Simple Practice Guide Page 7 of 12 Drawing a Circle
Erasing a Circle
Drawing a Triangle
Erasing a Triangle
Drawing a Square
Erasing a Square
Experiment 5: Interface Resizable and Rectangle Class
Aim: Create an interface Resizable with resizeWidth(int width) and resizeHeight(int height), and implement it in
class Rectangle.
PROGRAM (RESIZABLEDEMO.JAVA)
interface Resizable {
void resizeWidth(int width);
void resizeHeight(int height);
}
class Rectangle implements Resizable {
int width;
int height;
Rectangle(int width, int height) {
this.width = width;
this.height = height;
}
public void resizeWidth(int width) {
this.width = width;
}
public void resizeHeight(int height) {
this.height = height;
}
void display() {
System.out.println("Width: " + width);
System.out.println("Height: " + height);
}
}
public class ResizableDemo {
public static void main(String[] args) {
Rectangle r = new Rectangle(5, 10);
System.out.println("Original Rectangle:");
r.display();
r.resizeWidth(8);
r.resizeHeight(12);
System.out.println("\nAfter Resizing:");
r.display();
}
}
SAMPLE OUTPUT
Java Lab Programs — Simple Practice Guide Page 8 of 12 Original Rectangle:
Width: 5
Height: 10
After Resizing:
Width: 8
Height: 12
Experiment 6: Creating and Using a User-Defined Package
Aim: Create a package named mypack, define a class inside it, and import and use it in another Java class.
File 1: MyPackageClass.java
package mypack;
public class MyPackageClass {
public void display() {
System.out.println("This is class from the mypack package");
}
}
File 2: Lab6.java
import mypack.MyPackageClass;
public class Lab6 {
public static void main(String[] args) {
MyPackageClass obj = new MyPackageClass();
obj.display();
}
}
How to run in terminal: javac -d . MyPackageClass.java then javac Lab6.java then java Lab6
SAMPLE OUTPUT
This is class from the mypack package
Experiment 7: Custom Exception for Division by Zero
Aim: Raise a custom (user-defined) exception for division by zero using try, catch, throw, and finally.
PROGRAM (LAB7.JAVA)
Java Lab Programs — Simple Practice Guide Page 9 of 12 public class Lab7 {
public static void main(String[] args) {
try {
int numerator = 10;
int denominator = 0;
divideNumber(numerator, denominator);
} catch (ArithmeticException e) {
System.out.println("Exception caught: " + e.getMessage());
} finally {
System.out.println("Finally block executed.");
}
}
private static void divideNumber(int numerator, int denominator) throws
ArithmeticException {
if (denominator == 0) {
throw new ArithmeticException("Error: Division by zero is not allowed");
}
int result = numerator / denominator;
System.out.println("Result of division: " + result);
}
}
SAMPLE OUTPUT
Exception caught: Error: Division by zero is not allowed
Finally block executed.
Experiment 8: Multithreading Using Thread Class
Aim: Create MyThread extending Thread, use super() and start(), and show concurrent execution of main and
child threads.
PROGRAM (LAB8.JAVA)
Java Lab Programs — Simple Practice Guide Page 10 of 12 class MyThread extends Thread {
MyThread(String name) {
super(name);
start();
}
public void run() {
for (int i = 1; i <= 4; i++) {
System.out.println(getName() + ": count " + i);
try {
Thread.sleep(500);
} catch (InterruptedException e) {
System.out.println(e);
}
}
}
}
public class Lab8 {
public static void main(String[] args) {
new MyThread("Child Thread");
for (int i = 1; i <= 4; i++) {
System.out.println(Thread.currentThread().getName() + ": main count " + i);
try {
Thread.sleep(500);
} catch (InterruptedException e) {
System.out.println(e);
}
}
}
}
SAMPLE OUTPUT
main: main count 1
Child Thread: count 1
main: main count 2
Child Thread: count 2
main: main count 3
Child Thread: count 3
main: main count 4
Child Thread: count 4
Experiment 9: Enumeration (Department) Using valueOf()
Aim: Create an enum Department (CSE, ISE, ECE, MECH), accept a name as input, and display it using
valueOf().
PROGRAM (LAB9.JAVA)
Java Lab Programs — Simple Practice Guide Page 11 of 12 import java.util.Scanner;
enum Department {
CSE, ISE, ECE, MECH
}
public class Lab9 {
public static void main(String[] args) {
Scanner sc = new Scanner(System.in);
System.out.print("Enter department (CSE, ISE, ECE, MECH): ");
String input = sc.next().toUpperCase();
Department dept = Department.valueOf(input);
System.out.println("Selected Department: " + dept);
sc.close();
}
}
SAMPLE OUTPUT
Enter department (CSE, ISE, ECE, MECH): cse
Selected Department: CSE
Java Lab Programs — Simple Practice Guide
..........................




......
package suff;

import java.util.Scanner;

public class WrapperDemo {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Enter marks for subject 1: ");
        String s1 = sc.nextLine();

        System.out.print("Enter marks for subject 2: ");
        String s2 = sc.nextLine();

        System.out.print("Enter marks for subject 3: ");
        String s3 = sc.nextLine();

        Integer m1 = Integer.valueOf(s1);
        Integer m2 = Integer.valueOf(s2);
        Integer m3 = Integer.valueOf(s3);

        int total = m1 + m2 + m3;
        double average = total / 3.0;

        System.out.println("\n-- Result --");
        System.out.println("Total marks: " + total);
        System.out.println("Average: " + average);

        sc.close();
    }
}
