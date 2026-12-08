# Clase 1

### Problema 2: Punteros
Acá explico con mis palabras qué hace este ejercicio...

```cpp
#include <iostream>
using namespace std;

int main() {
    int v = 20;
    int w = 12;
    cout << "Valor de v sin modificar: " << v << endl;
    int* p = &v;

    *p = 25;
    cout << "Valor de 'v', luego de ser modificado: " << v << endl;

    *p = w;
    cout << "Nuevo valor de v intercambiando con w: " << v << endl;
    return 0;
}
```
