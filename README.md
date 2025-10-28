# System--for--grocery--bill--generation
Basic c-program to see how grocery bill can be generated
#include <stdio.h>

int main() {
    char name[30], address[50], phone[15];
    char item1[20], item2[20], item3[20];
    int qty1, qty2, qty3;
    float price1, price2, price3;
    float total1, total2, total3, grandTotal;

        printf("Enter customer name: ");
    scanf("%s", name);
    printf("Enter phone number: ");
    scanf("%s", phone);
    printf("Enter address: ");
    scanf("%s", address);


    printf("\nEnter name of item1: ");
    scanf("%s", item1);
    printf("Enter qty1: ");
    scanf("%d", &qty1);
    printf("Enter price1: ");
    scanf("%f", &price1);
    total1 = qty1 * price1;
   
 printf("\nEnter name of item2: ");
    scanf("%s", item2);
    printf("Enter qty2: ");
    scanf("%d", &qty2);
    printf("Enter price2: ");
    scanf("%f", &price2);
    total2 = qty2 * price2;


    printf("\nEnter name of item3: ");
    scanf("%s", item3);
    printf("Enter qty3: ");
    scanf("%d", &qty3);
    printf("Enter price3: ");
    scanf("%f", &price3);
    total3 = qty3 * price3;

   
    grandTotal = total1 + total2 + total3;

    
    printf("\n------------------------------------\n");
    printf("          SUPERMARKET BILL\n");
    printf("------------------------------------\n");
    printf("Customer Name : %s\n", name);
    printf("Phone Number  : %s\n", phone);
    printf("Address       : %s\n", address);
    printf("------------------------------------\n");

    printf("Item: %s\n", item1);
    printf("Qty: %d\n", qty1);
    printf("Price: %f\n", price1);
    printf("Total: %f\n\n", total1);

    printf("Item: %s\n", item2);
    printf("Qty: %d\n", qty2);
    printf("Price: %f\n", price2);
    printf("Total: %f\n\n", total2);

    printf("Item: %s\n", item3);
    printf("Qty: %d\n", qty3);
    printf("Price: %f\n", price3);
    printf("Total: %f\n", total3);

    printf("------------------------------------\n");
    printf("Grand Total: %f\n", grandTotal);
    printf("------------------------------------\n");
    printf("Thank you for shopping with us!\n");
    printf("------------------------------------\n");

    return 0;
}





    
   
