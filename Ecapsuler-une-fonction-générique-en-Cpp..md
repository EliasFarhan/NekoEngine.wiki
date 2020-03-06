Utiliser des std::function<void()> pour stocker n'importe quel type de fonction. Définir les instances individuelles de ces fonctions avec des lambdas + capture.

Ex:
```
#include <vector>

void PowTwo(const int arg, int& output)
{
    output = arg * arg;
}

int main()
{
   std::vector<std::function<void()>> functionsVector;
   int result = 2;
   const size_t ITERATIONS = 5;

   for (size_t i = 0; i < ITERATIONS; i++)
   {
       functionsVector.push_back( [i, &result] { PowTwo(i, result)}; );
   }

   for (size_t i = 0; i < 5; i++)
   {
       functionsVector[i]();
   }

    return result;
}
```