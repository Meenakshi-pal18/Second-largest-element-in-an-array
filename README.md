# Second-largest-element-in-an-array
#include<iostream>
using namespace std;
int main(){
    int arr[]={2,1,4,7,7,5};
    int n=6;
    int largest=-1;
    int secondlargest=-1;
    for(int i=0;i<n;i++){
        if(arr[i]>largest){
            secondlargest=largest;
            largest=arr[i];
        }
        else if(arr[i]<largest && arr[i]>secondlargest){
            secondlargest=arr[i];
        }
    }
        cout<<secondlargest;
        return 0;
    }
