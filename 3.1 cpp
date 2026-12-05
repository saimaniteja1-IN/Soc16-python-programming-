#include <iostream>
using namespace std;
//=================single inheritance start===================
class people{
public:
    string name;
    string age;
};
class student:public people{
public:
    string rollno;
    void display(){
        cout<<"Name: "<<name<<endl;
        cout<<"Age: "<<age<<endl;
        cout<<"Roll No: "<<rollno<<endl;
    }

};//================= single inheritance end===================

//=================multiple inheritance start===================
class vehicle{
public:
    string model;
    string color;
};
class car:public vehicle{
public:
    string brand;
    void show(){
        cout<<"Model: "<<model<<endl;
        cout<<"Color: "<<color<<endl;
        cout<<"Brand: "<<brand<<endl;
    }
};//================= multiple inheritance end===================

int main(){
    student s;
    s.name="varun";
    s.age="20";
    s.rollno="12";
    s.display();
    car c;
    c.model="2020";
    c.color="black";
    c.brand="toyota";
    c.show();
    return 0;
}
