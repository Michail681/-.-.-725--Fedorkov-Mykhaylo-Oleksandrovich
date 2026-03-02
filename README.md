#include <iostream>

using namespace std;

int main() {
    int n;
    cout << "Введіть ціле число n: ";
    cin >> n;

    // Якщо число від'ємне, робимо його додатним для пошуку дільників
    if (n < 0) n = -n;

    int divisor = 1; // Починаємо з одиниці
    cout << "Дільники числа: ";

    // Цикл працює, поки дільник не перевищить саме число
    while (divisor <= n) {
        if (n % divisor == 0) {
            cout << divisor << " ";
        }
        divisor++; // Переходимо до наступного потенційного дільника
    }

    cout << endl;
    return 0;
}
