# Programa para efetuar a fórmula de Bhaskara 


Nota: A fórmula de Bhaskara é definida como :

    O primeiro método anônimo irá calcular o discriminante () que será usado para definir as raízes;
    O segundo método anônimo irá calcular a primeira raiz (se houver);
    O terceiro método anônimo irá calcular a segunda raiz (se houver);

***


Nesta abordagem temos que nenhum delegate esta implementando a fórmula mas apenas criando as implementações necessárias para serem executadas com os parâmetros a, b e c.

Vamos criar um projeto usando Visual Studio 2013 for Windows Desktop do tipo Console Application usando a linguagem C# com o nome EquacaoSegundoGrau_Delegate_Lambda.

 `static void Metodo1()`
  `{`
            `Console.WriteLine("Método #1");`

            `// cria um método anônimo para calcular o discriminante`
            `EquacaoSegundoGrauDelegate discriminante = delegate(double a, double b, double c) { return (b * b - 4d * a * c); };`

            `// cria métodos anônimos para calcular as raízes da equação`
            `EquacaoSegundoGrauDelegate raiz1 = delegate(double a, double b, double c) { return (-b + Math.Sqrt(discriminante(a, b, c))) / (2    * a); };`
            `EquacaoSegundoGrauDelegate raiz2 = delegate(double a, double b, double c) { return (-b - Math.Sqrt(discriminante(a, b, c))) / (2 * a); };`
            `// calcula as raizes para : x^2 + 5x + 6 usando a implementação das instâncias dos delegates`
            `double valor1 = raiz1(1d, 5d, 6d);`
            `double valor2 = raiz2(1d, 5d, 6d);`
            `//resultado`
            `Console.WriteLine("Para a equação:  x^2 + 5x + 6 : As raízes são {0}, {1}", valor1, valor2);`
            `// calcula as raizes para : x^2 + 10x + 24`
            `double valor3 = raiz1(1d, -10d, 24d);`
            `double valor4 = raiz2(1d, -10d, 24d);`
            `// resultado`
            `Console.WriteLine("Para a equação : x^2 - 10x + 24 : As raízes são {0}, {1}", valor3, valor4);`
            `// calcula as raizes para : x^2 + 8x + 16`
            `double valor5 = raiz1(1d, 8d, 16d);`
            `double valor6 = raiz2(1d, 8d, 16d);`
            `// resultado`
            `Console.WriteLine("Para a equação : x^2 + 8x + 16 : As raízes são {0}, {1}", valor5, valor6);`
            `Console.ReadLine();`
 `}`

A seguir  temo o código completo da implementação e o resultado da sua execução :

`using System;`

`namespace EquacaoSegundoGrau_Delegate_Lambda`
`{`
    `class Program`
    `{`
        `delegate double EquacaoSegundoGrauDelegate(double a, double b, double c);`

        `static void Main(string[] args)`
        `{`
            `Console.WriteLine("------------------------------------------------------------------------");`
            `Console.WriteLine("Cálculo das raízes da equação do segundo grau pela fórmula de Bhaskara");`
            `Console.WriteLine("Usando delegates e métodos Anônimos");`
            `Console.WriteLine("------------------------------------------------------------------------");`
            `Metodo1();`
            `Console.WriteLine("------------------------------------------------------------------------");`
            `Console.ReadKey();`
        `}`

        `static void Metodo1()`
        `{`
            `Console.WriteLine("Método #1");`

            `// cria um método anônimo para calcular o discriminante`
            `EquacaoSegundoGrauDelegate discriminante = delegate(double a, double b, double c) { return (b * b - 4d * a * c); };`

            `// cria métodos anônimos para calcular as raízes da equação`
            `EquacaoSegundoGrauDelegate raiz1 = delegate(double a, double b, double c) { return (-b + Math.Sqrt(discriminante(a, b, c))) / (2 * a); };`
            `EquacaoSegundoGrauDelegate raiz2 = delegate(double a, double b, double c) { return (-b - Math.Sqrt(discriminante(a, b, c))) / (2 * a); };`
            `// calcula as raizes para : x^2 + 5x + 6 usando a implementação das instâncias dos delegates`
            `double valor1 = raiz1(1d, 5d, 6d);`
            `double valor2 = raiz2(1d, 5d, 6d);`
            `//resultado`
            `Console.WriteLine("Para a equação:  x^2 + 5x + 6 : As raízes são {0}, {1}", valor1, valor2);`
            `// calcula as raizes para : x^2 + 10x + 24`
            `double valor3 = raiz1(1d, -10d, 24d);`
            `double valor4 = raiz2(1d, -10d, 24d);`
            `// resultado`
            `Console.WriteLine("Para a equação : x^2 - 10x + 24 : As raízes são {0}, {1}", valor3, valor4);`
            `// calcula as raizes para : x^2 + 8x + 16`
            `double valor5 = raiz1(1d, 8d, 16d);`
            `double valor6 = raiz2(1d, 8d, 16d);`
            `// resultado`
            `Console.WriteLine("Para a equação : x^2 + 8x + 16 : As raízes são {0}, {1}", valor5, valor6);`
            `Console.ReadLine();`
        `}`
    `}`
`}`

Resultado obtido pela execução do código acima:

![](http://www.macoratti.net/14/12/c_lambdel1.gif)



