#include <iostream>
using namespace std;

int main() {
    double n1, n2, n3, n4, n5, notaFinal;

   
    cout << "Ingresa la nota 1 (15%): ";
    cin >> n1;
    cout << "Ingresa la nota 2 (20%): ";
    cin >> n2;
    cout << "Ingresa la nota 3 (15%): ";
    cin >> n3;
    cout << "Ingresa la nota 4 (30%): ";
    cin >> n4;
    cout << "Ingresa la nota 5 (20%): ";
    cin >> n5;

   
    notaFinal = (n1 * 0.15) + (n2 * 0.20) + (n3 * 0.15) + (n4 * 0.30) + (n5 * 0.20);

   
    cout << "\nLa nota final del estudiante es: " << notaFinal << endl;

    return 0;
}
