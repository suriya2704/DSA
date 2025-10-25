# ARRAY PROGRAM
## PROGRAM-1

```c

 #include <stdio.h>

int removedelement(int num[],int val,int size){
    
    int k=0;
    for(int i=0;i<size;i++){
        if(num[i]!=val){
            num[k]=num[i];
            k++;
        }
    }
    return k;
}

int main() {
    int arr[]={3,2,2,3};
    int val=3;
    int size=sizeof(arr)/4;
    
    int k=removedelement(arr,val,size);
     printf("number of element after removed:%d\n",k);
     printf("element after removed:");
     for(int i =0 ; i<size;i++){
         if (i<k){
             printf("%d ",arr[i]);
         }
         else{
             printf( "_,");
         }
     }

    return 0;
}

```
**output**
```
number of element after removed:2
element after removed:2 2 _,_,
```
---