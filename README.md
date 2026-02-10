In this program, I extended the PaymentProcessor class to demonstrate compile-time polymorphism using method overloading.
I created different payment classes: CreditCard, PayPal, Bitcoin, and ApplePay.
Then I overloaded the processPayment() method so it can handle each payment type.
I also enhanced the Bitcoin class by adding a transactionId, which is displayed when processing a Bitcoin payment.
When the program runs, Java automatically selects the correct processPayment() method based on the object type.
