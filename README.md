#include <iostream>
#include <cstdlib> // Needed for rand() and srand()
#include <ctime>   // Needed for time()
using namespace std;

int main() { srand(time(0));

int randNum = rand() % 101;
double guess = 0;
int guessCount = 0;

while (true) {
    cout << "Guess the random number: ";
    cin >> guess;

    if (cin.fail()) {
        cin.clear();
        cin.ignore(10000, '\n');
        cout << "Invalid input. Please enter a number that is between 0 and 100.\n";
        continue; 
    }

    guessCount++;

    if (guess == randNum) {
        cout << "Your answer was correct ";
        cout << "in " << guessCount << " guesses.\n";
        break;
    } else {
        cout << "Your answer was wrong. ";

        if (guess < randNum) {
            cout << "too low!\n";
        } else {
            cout << "too high!\n";
        }
    }
}

return 0;
}
