/*
Author: Alexa De La Cruz
Date: 1/21/2026
Purpose: Date Utilities with const Arrays
*/
#include <iostream>
#include <string>
#include <limits>

const std::string DAYS_OF_WEEK[] = {
    "Sunday", "Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday"
};

const std::string MONTHS_OF_YEAR[] = {
    "January", "February", "March", "April", "May", "June",
    "July", "August", "September", "October", "November", "December"
};

int main() {
  int choice = 0;

    do {
        // The Menu
        std::cout << "\n--- Date Utility Menu ---\n";
        std::cout << "1. Get Day Name by Number (1-7)\n";
        std::cout << "2. Get Month Name by Number (1-12)\n";
        std::cout << "3. Quit\n";
        std::cout << "Enter your choice: ";

        if (!(std::cin >> choice)) {
            std::cout << "Invalid, Please enter a number.\n";
            std::cin.clear();
            std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
            continue;
        }

        switch (choice) {
            case 1: {
                int dayNum;
                std::cout << "Enter day number (1-7): ";
                if (std::cin >> dayNum && dayNum >= 1 && dayNum <= 7) {
                    std::cout << "Day: " << DAYS_OF_WEEK[dayNum - 1] << std::endl;
                } else {
                    std::cout << "Invalid day\n";
                    std::cin.clear();
                    std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
                }
                break;
            }
            case 2: {
                int monthNum;
                std::cout << "Enter month number (1-12): ";
                if (std::cin >> monthNum && monthNum >= 1 && monthNum <= 12) {
                    std::cout << "Month: " << MONTHS_OF_YEAR[monthNum - 1] << std::endl;
                } else {
                    std::cout << "Invalid month\n";
                    std::cin.clear();
                    std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
                }
                break;
            }
            case 3:
                std::cout << "Goodbye!\n";
                break;
            default:
                std::cout << "Try again.\n";  // will show this when its not 1-3
                break;
        }

    } while (choice != 3);

    return 0;
  }


