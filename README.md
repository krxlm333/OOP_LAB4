[README (1).md](https://github.com/user-attachments/files/36730290/README.1.md)
# Лабораторна робота №4 (Варіант 9)

**Студент:** Кріль М. Б. **Група:** ІСТ-21/1

---

## Завдання 9

За допомогою множинного успадкування визначити клас `КОЛО`, вписане у `РОМБ`. Класи `КОЛО` та `РОМБ` повинні мати методи для обчислення площі та виводу інформації про фігури. Клас `КОЛО` повинен містити метод для обчислення довжини кола. Інформацію про класи вивести у файл, використовуючи файлові потоки.

---

## Вихідний код програми (C++)

```cpp
#include <iostream>
#include <string>
#include <fstream>
#include <iomanip>
#include <cmath>
#include <stdexcept>
#include <windows.h>

using namespace std;

const double PI = 3.14159265358979;

class Rhombus {
protected:
    double d1, d2;
public:
    Rhombus(double a, double b) : d1(a), d2(b) {
        if (a <= 0 || b <= 0) throw invalid_argument("Diagonals must be positive");
    }
    double side() const { return sqrt(d1 * d1 + d2 * d2) / 2; }
    double area() const { return d1 * d2 / 2; }
    static double inradius(double a, double b) { return a * b / (2 * sqrt(a * a + b * b)); }
    void show(ostream& os) const {
        os << "  Rhombus: diagonals " << d1 << " and " << d2
           << ", side " << side() << ", area " << area() << "\n";
    }
};

class Circle {
protected:
    double r;
public:
    Circle(double radius) : r(radius) {}
    double area() const { return PI * r * r; }
    double length() const { return 2 * PI * r; }
    void show(ostream& os) const {
        os << "  Circle: radius " << r << ", area " << area()
           << ", length " << length() << "\n";
    }
};

// Multiple inheritance: circle inscribed in a rhombus
class InscribedCircle : public Rhombus, public Circle {
public:
    InscribedCircle(double a, double b) : Rhombus(a, b), Circle(inradius(a, b)) {}

    void show(ostream& os) const {
        os << "\nCIRCLE INSCRIBED IN RHOMBUS\n------------------\n";
        Rhombus::show(os);
        Circle::show(os);
    }
};

int main() {
    SetConsoleOutputCP(65001);
    SetConsoleCP(65001);

    cout << fixed << setprecision(2);
    string file = "figures.txt";

    try {
        InscribedCircle f1(6, 8), f2(10, 24);
        f1.show(cout);
        f2.show(cout);

        ofstream out(file, ios::trunc);          // write (new file)
        if (!out) throw runtime_error("Cannot open file");
        out << fixed << setprecision(2);
        f1.show(out);
        out.close();

        out.open(file, ios::app);                // append
        if (!out) throw runtime_error("Cannot open file");
        f2.show(out);
        out.close();

        ifstream in(file);                       // read
        if (!in) throw runtime_error("Cannot open file");
        cout << "\n[DATA FROM FILE " << file << "]";
        string line;
        while (getline(in, line)) cout << line << "\n";
    }
    catch (const exception& e) {
        cout << "Error: " << e.what() << "\n";
    }
    return 0;
}
```

РЕЗУЛЬТАТИ ВИКОНАННЯ ПРОГРАМИ

```text
CIRCLE INSCRIBED IN RHOMBUS
------------------
  Rhombus: diagonals 6.00 and 8.00, side 5.00, area 24.00
  Circle: radius 2.40, area 18.10, length 15.08

CIRCLE INSCRIBED IN RHOMBUS
------------------
  Rhombus: diagonals 10.00 and 24.00, side 13.00, area 120.00
  Circle: radius 4.62, area 66.92, length 29.00

[DATA FROM FILE figures.txt]
CIRCLE INSCRIBED IN RHOMBUS
------------------
  Rhombus: diagonals 6.00 and 8.00, side 5.00, area 24.00
  Circle: radius 2.40, area 18.10, length 15.08

CIRCLE INSCRIBED IN RHOMBUS
------------------
  Rhombus: diagonals 10.00 and 24.00, side 13.00, area 120.00
  Circle: radius 4.62, area 66.92, length 29.00
```

# ВИСНОВОК:

Під час виконання лабораторної роботи було освоєно принципи успадкування та роботу з файловими потоками у C++. На практиці реалізовано класи Rhombus і Circle, а за допомогою множинного успадкування створено клас InscribedCircle, який описує коло, вписане в ромб. Виконано обчислення площ фігур і довжини кола, результати записано у файл та зчитано з нього. У першому прикладі коло займає близько 75% площі ромба, а в другому близько 56%, тобто що більше витягнутий ромб, то меншу його частину займає вписане коло. Обмеження програми в тому, що розміри фігур задаються в коді, тому надалі можна додати їх введення з клавіатури або зчитування з файлу.
