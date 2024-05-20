***************************to define object of the class fruit are:****************************************

#include <iostream>
using namespace std;

class fruit{
	public: // when we create an obj then use public
		string name;
		string color;
};


int  main(){
	
	
fruit apple;     // we create this is an object
apple.name = "Apple";
apple.color = "red";
cout<<apple.name<<"-"<<apple.color<<endl;

	return 0;
}

//output
Apple-red
