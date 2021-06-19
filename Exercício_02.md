# Programa de número primo em C #

O número primo é um número maior que 1 e dividido por 1 ou ele mesmo. Em outras palavras, os números primos não podem ser divididos por outros números além dele próprio ou 1. Por exemplo 2, 3, 5, 7, 11, 13, 17, 19, 23 .... são os números primos.

Vamos ver o programa de números primos em C #. Neste programa em C #, pegaremos uma entrada do usuário e verificaremos se o número é primo ou não. 

``    using System;  ``
      ``public class PrimeNumberExample  ``
       ``{  ``
         ``public static void Main(string[] args)  ``
          ``{  ``
              ``int n, i, m=0, flag=0;    ``
              ``Console.Write("Enter the Number to check Prime: ");    ``
              ``n = int.Parse(Console.ReadLine());  ``
              ``m=n/2;    ``
              ``for(i = 2; i <= m; i++)    ``
              ``{    ``
               ``if(n % i == 0)    ``
                ``{    ``
                 ``Console.Write("Number is not Prime.");    ``
                 ``flag=1;    ``
                 ``break;    ``
                ``}    ``
              ``}    ``
              `if (flag==0)    ``
               ``Console.Write("Number is Prime.");       ``
         `}  `
       `}  ``

#### Output:

`Enter the Number to check Prime: 17  `
`Number is Prime.  `

`Enter the Number to check Prime: 57  `
`Number is not Prime. `

Para calcular se um número é primo ou não, usamos um loop for. Dentro disso, a cada iteração, usamos uma instrução if para descobrir que o resto é igual a 0, entre o próprio número. 

`for (int i = 1; i <= n; i++) {`
   `if (n % i == 0) {`
      `a++;`
   `}`
`}`

Um contador a também é adicionado, o qual aumenta apenas duas vezes se o número for primo, ou seja, com 1 e o próprio número. Portanto, se o valor de a for 2, isso significa que o número é primo. 

### Exemplo

Vejamos o exemplo completo para verificar se um número é primo ou não;

`using System;`
`namespace Demo {`
   `class MyApplication {`
      `public static void Main() {`
         `int n = 5, a = 0;`
         `for (int i = 1; i <= n; i++) {`
            `if (n % i == 0) {`
               `a++;`
            `}`
         `}`
         `if (a == 2) {`
            `Console.WriteLine("{0} is a Prime Number", n);`
         `} else {`
            `Console.WriteLine("Not a Prime Number");`
         `}`
         `Console.ReadLine();`
      `}`
   `}`
`}`

#### Output

`5 is a Prime Number`


