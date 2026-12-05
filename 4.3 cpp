#include <iostream>
using namespace std;

class Employee
{
public:
    virtual void display() = 0;

    void showAddress()
    {
        cout << "Address of employee: " << this << endl;
    }
};

class Manager : public Employee
{
public:
    int id;
    string name;

    Manager(int i, string n)
    {
        this->id = i;
        this->name = n;
    }

    void display() override
    {
        cout << "Employee ID: " << id << endl;
        cout << "Employee Name: " << name << endl;
    }
};

int main()
{
    Manager m(101, "Rahul");

    Manager *ptr = &m;
    ptr->display();
    ptr->showAddress();

    Employee *e = &m;
    e->display();

    return 0;
}
