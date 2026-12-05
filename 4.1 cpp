#include <iostream >
using namespace std;  
class calculator{
public:
  // using function overload 
  int add(int a, int b){
    return a+b;
  }
 
  int add(int a ,int b, int c){
    return a+b+c;
  }
};
// using operator overload
class Distance
{
public:
    int feet, inches;

    Distance(int f, int i)
    {
        feet = f;
        inches = i;
    }

    Distance operator+(Distance d)
    {
        Distance temp(0, 0);

        temp.feet = feet + d.feet;
        temp.inches = inches + d.inches;

        temp.feet += temp.inches / 12;
        temp.inches %= 12;

        return temp;
    }

    void display()
    {
        cout << feet << " feet " << inches << " inches" << endl;
    }
};

int main()
{
    calculator c;
    cout << c.add(10, 20) << endl;
    cout << c.add(10, 20, 30) << endl;


    Distance d1(5, 8);
    Distance d2(3, 7);

    Distance d3 = d1 + d2;

    d3.display();

    return 0;
}
