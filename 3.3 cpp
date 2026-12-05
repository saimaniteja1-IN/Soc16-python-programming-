#include <iostream>
using namespace std;

class Person
{
public:
    string name;

    void show()
    {
        cout << "Name: " << name << endl;
    }
};

class Student : virtual public Person
{
public:
    int rollno;

    void showStudent()
    {
        cout << "Roll No: " << rollno << endl;
    }
};

class Employee : virtual public Person
{
public:
    int salary;

    void showEmployee()
    {
        cout << "Salary: " << salary << endl;
    }
};

class Assistant : public Student, public Employee
{
public:
    void display()
    {
        show();
        showStudent();
        showEmployee();
    }
};

int main()
{
    Assistant a;

    a.name = "Rahul";
    a.rollno = 101;
    a.salary = 25000;

    cout << "--- Hybrid Inheritance ---" << endl;
    a.display();

    cout << "\nUsing Scope Resolution Operator:" << endl;
    a.Student::showStudent();
    a.Employee::showEmployee();

    return 0;
}                       
