#include <iostream>
using namespace std;
//=================multiple inheritance start===================
class details{
public:
    string name;
    int exp;
};
class employee{
public:
   int id;
   string designation;

};
class hr:public details,public employee{
public:
    void display(){
        cout<<"Name: "<<name<<endl;
        cout<<"Experience: "<<exp<<endl;
        cout<<"ID: "<<id<<endl;
        cout<<"Designation: "<<designation<<endl;
    }
};//================= multiple inheritance end===================

//=================hierarchical inheritance start===================
class shape{

    void display(){
        cout<<"This is a shape"<<endl;
    }
};
class rectangle:public shape{
    public:
    int length;
    int breadth;
    void area(){

        cout<<"the area of rectangle is"<< length*breadth <<endl;
    }
};
class circle:public shape{
    public:
    int radius;
    void area(){
        cout<<"the area of circle is"<< 3.14*radius*radius <<endl;
    }
};//================= hierarchical inheritance end===================


int main(){
    hr h;
    h.name="varun";
    h.exp=2;
    h.id=12;
    h.designation="hr";
    h.display();
    rectangle r;
    r.length=10;
    r.breadth=5;
    r.area();
    circle c;
    c.radius=5;
    c.area();
    return 0;
}
