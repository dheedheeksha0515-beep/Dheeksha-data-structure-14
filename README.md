# Dheeksha-data-structure-14
#include <stdio.h>

int main(){
    int roll[5] = {101,102,103,104,105};
    int key = 103, i, found = 0;

    for(i=0;i<5;i++){
        if(roll[i] == key){
            found = 1;
            break;
        }
    }

    if(found)
        printf("Roll number %d found at position %d", key, i+1);
    else
        printf("Roll number not found");

    return 0;
}
Roll number 103 found at position 3
