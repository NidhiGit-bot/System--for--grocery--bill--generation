# System--for--grocery--bill--generation
Basic c-program to see how grocery bill can be generated
#include <stdio.h>

int main() {
    char item1[20], item2[20], item3[20];
    int qty1, qty2, qty3;
    float price1, price2, price3;
    float total1, total2, total3;
    
    printf("Enter name of item1:");
    scanf("%s",&item1);
    printf("Enter qty1:");
    scanf("%d",&qty1);
    printf("Enter price1:");
    scanf("%f",&price1);
    printf("Enter total1:");
    scanf("%f",&total1);
    total1 = qty1 * price1;
    
    printf("Enter name of item2:");
    scanf("%s",&item2);
    printf("Enter qty2:");
    scanf("%d",&qty2);
    printf("Enter price2:");
    scanf("%f",&price2);
    printf("Enter total2:");
    scanf("%f",&total2);
    total2 = qty2 * price2;
    
    printf("Enter name of item3:");
    scanf("%s",&item3);
    printf("Enter qty3:");
    scanf("%d",&qty3);
    printf("Enter price3:");
    scanf("%f",&price3);
    printf("Enter total3:");
    scanf("%f",&total3);
    total3 = qty3 * price3;

    return 0;
}
