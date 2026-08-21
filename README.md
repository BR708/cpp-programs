 cpp-programs
 largest in array 
 #include <iostream>
using namespace std;
int main (void)
{
	int i ;
	int largest;
	int array[5];
	for(i=0;i<5;i++)
	{
		cin>>array[i];
		}
	largest=array[0];
		for(i=0;i<5;i++)
		{
			if(array[i]>largest)
			{
				largest=array[i];
			}
		}

	cout<<"largest"<<largest;
}
