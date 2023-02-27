**1. Solution:**

//Program to find whether a given Character is vowel or Consonant

#include<stdio.h>

int main(){
    
    char ch;
    
    printf("Enter an Alphabet:");
    scanf("%c", &ch);
    
    if(ch == 'A' || ch == 'a' || ch == 'E' || ch == 'e' || ch == 'I' || ch == 'i' | ch == 'O' || ch == 'o' || ch == 'U' || ch == 'u'){
        
        printf("%c is a vowel!\n", ch);
    }
    else{
        
        printf("%c is a consonant!\n", ch);
    }
    
    return 0;
}

---------------------------------------------------------------------------------------------------------------------------------------------------------

**2. Solution:**

//Program to count the no.of digits in a given number.

#include<stdio.h>

int main(){
    
    int num=0, count=0, temp;
    
    printf("Enter any number:");
    scanf("%d", &num);
        
    temp = num;
    
    while(num > 0){
        
        count++;
        num /= 10;
    }
    
    printf("\n The no.of digits in %d is: %d", temp, count);
    
    return 0;
}

---------------------------------------------------------------------------------------------------------------------------------------------------------

**3. Solution:**

//Program to add all the multiples of a particular number that lies in the given range.

#include<stdio.h>

int main(){
    
    int num, start, end, sum=0;
    
    printf("Enter the no. to find its multiples:");
    scanf("%d", &num);
    
    printf("\nEnter the starting range and ending range resp.:");
    scanf("%d%d", &start, &end);
    
    for(int i=start; i<=end; i++){
        
        if(i%num == 0){
            sum += i;
        }
    }
    
    printf("The sum of multiples of %d is: %d", num, sum);
    return 0;
}