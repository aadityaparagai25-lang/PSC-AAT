# PSC-AAT

#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>
struct Stock {
   char name[20];
   float price;
   int owned;
};
void showMarket(struct Stock s[]);
void updatePrices(struct Stock s[]);
void buyStock(struct Stock s[], float *balance);
void sellStock(struct Stock s[], float *balance);
void showPortfolio(struct Stock s[], float balance);
int main() {
   struct Stock stocks[5] = {
       {"TATA", 500, 0},
       {"INFY", 1500, 0},
       {"RELIANCE", 2500, 0},
       {"HDFC", 1700, 0},
       {"WIPRO", 400, 0}
   };
   float balance = 10000.0;
   int choice;
 
   srand(time(0));  
   do {
       printf("\n========== STOCK MARKET SIMULATOR ==========\n");
       printf("1. View Market Prices\n");
       printf("2. Buy Stocks\n");
       printf("3. Sell Stocks\n");
       printf("4. View Portfolio\n");
       printf("5. Exit\n");
       printf("Enter your choice: ");
       scanf("%d", &choice);
       switch(choice) {
           case 1:
               updatePrices(stocks);
               showMarket(stocks);
               break;
           case 2:
               buyStock(stocks, &balance);
               break;
           case 3:
               sellStock(stocks, &balance);
               break;
           case 4:
               showPortfolio(stocks, balance);
               break;
           case 5:
               printf("\nThank you for playing! Happy Trading!\n");
               break;
           default:
               printf("\nInvalid choice! Try again.\n");
       }
   } while(choice != 5);
   return 0;
}
void showMarket(struct Stock s[]) {
   int i;
   printf("\n----- LIVE MARKET -----\n");
   for(i = 0; i < 5; i++) {
       printf("%d. %s : ₹%.2f\n", i+1, s[i].name, s[i].price);
   }
}
void updatePrices(struct Stock s[]) {
   int i;
   float change;
   for(i = 0; i < 5; i++) {
       change = (rand() % 200 - 100);  
       s[i].price += change;
 
       if(s[i].price < 50)
           s[i].price = 50;  
   }
}
void buyStock(struct Stock s[], float *balance) {
   int choice, quantity;
   float cost;
 
   showMarket(s);
   printf("\nEnter stock number to buy: ");
   scanf("%d", &choice);
 
   if(choice < 1 || choice > 5) {
       printf("Invalid stock selection!\n");
       return;
   }
   printf("Enter quantity: ");
   scanf("%d", &quantity);
   cost = s[choice-1].price * quantity;
   if(cost > *balance) {
       printf("Insufficient balance!\n");
   } else {
       s[choice-1].owned += quantity;
       *balance -= cost;
       printf("Stock purchased successfully!\n");
   }
}
void sellStock(struct Stock s[], float *balance) {
   int choice, quantity;
 
   showPortfolio(s, *balance);
   printf("\nEnter stock number to sell: ");
   scanf("%d", &choice);
if(choice < 1 || choice > 5) {
       printf("Invalid stock selection!\n");
       return;
   }
   printf("Enter quantity: ");
   scanf("%d", &quantity);
   if(quantity > s[choice-1].owned) {
       printf("You do not own that many stocks!\n");
   } else {
       s[choice-1].owned -= quantity;
       *balance += s[choice-1].price * quantity;
       printf("Stock sold successfully!\n");
   }
}
void showPortfolio(struct Stock s[], float balance) {
   int i;
   printf("\n----- YOUR PORTFOLIO -----\n");
   for(i = 0; i < 5; i++) {
       printf("%d. %s - Owned: %d\n", i+1, s[i].name, s[i].owned);
   }
   printf("Available Balance: ₹%.2f\n", balance);
}
