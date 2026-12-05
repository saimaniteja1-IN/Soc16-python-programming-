#include <iostream>
using namespace std;
  class circle{
public:// function overloading
 void circ(string color){
  cout<<"The color of the circle is "<<color<<endl;
 }

 void circ(int r){
cout<<"The radius of the circle is "<<r<<endl;

 }
  };
  //virtual function 
  class shape{
public:
 virtual void intake (int r, int l, int w){

     cout<<"enter the values of the shape"<<endl;
     cout<<"radious of the shape"<<endl;
     cin>>r;
     cout<<"length of the shape"<<endl;
     cin>>l;
     cout<<"width of the shape"<<endl;
     cin>>w;
 }

 
};
class area:public shape{
    public :
    void intake(int r, int l, int w)override{
        cout<<"The area of the rectsange  is "<<(l*w)<<endl;
        cout<<"The area of the circle is "<<(3.14*r*r)<<endl;
    }
};
int main (){

    circle c;
    c.circ("red");
    c.circ(5);
    shape *s;
    area a;
    s = &a;
    s->intake(5, 10, 15);
    return 0;
}
