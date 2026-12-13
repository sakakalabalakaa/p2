# p2

import java.util.Scanner;

public class Main {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        BankAccount a1 = new BankAccount("Ahmed", "111", "123");
        BankAccount a2 = new BankAccount("Ali", "222", "456");

        int choice;
        double amount;

        do {
            System.out.println("\n1. Cash In");
            System.out.println("2. Cash Out");
            System.out.println("3. Check Balance");
            System.out.println("4. Display Information");
            System.out.println("5. Transfer");
            System.out.println("6. Automatic Transfer");
            System.out.println("7. Exit");

            System.out.print("Choose: ");
            choice = sc.nextInt();

            switch (choice) {

                case 1:
                    System.out.print("Amount: ");
                    amount = sc.nextDouble();
                    a1.cashIn(amount);
                    break;

                case 2:
                    System.out.print("Amount: ");
                    amount = sc.nextDouble();
                    a1.cashOut(amount);
                    break;

                case 3:
                    a1.checkBalance();
                    break;

                case 4:
                    a1.displayInformation();
                    break;

                case 5:
                    System.out.print("Amount: ");
                    amount = sc.nextDouble();
                    a1.transferTo(a2, amount);
                    break;

                case 6:
                    System.out.print("Amount: ");
                    amount = sc.nextDouble();
                    a1.automaticTransfer(a2, amount);
                    break;

                case 7:
                    System.out.println("Goodbye!");
                    break;

                default:
                    System.out.println("Invalid choice!");
            }

        } while (choice != 7);

        sc.close();
    }
}
