# Arrays

Há momentos em que precisamos armazenar uma lista de informações do mesmo tipo como uma lista de Cliente, Produtos ou Carros no caso de uma revenda de veículos.

```java
int[] numeros = new int[10];
```

```java 
Aluno[] alunos = new Aluno[10];
```

## Declaração e Inicialização
Um array pode ser declarado e iniciado de várias formas como abaixo:

```java
String[] str1 = {"foo","bar"};
```
```java
String[] str2 = new String[3];
```
```java
String str3[] = new String[3];
```

**Arrays não mudam de tamanho**

_Depois de criado um array não pode mudar de tamanho. Se foi criado com 10 posições, só podemos armazenar 10 elementos._

## Percorrendo um array
Podemos iterar os arrays passando por cada um dos elementos.

```java
int[] numeros = {1,2,3};
for(int i = 0;i < numeros.length; i++){
    System.out.println("Número: "+i);
}
```
Também podemos utilizar o for aprimorado em arrays.
```java
for(int i : numeros){
    System.out.println("Número: "+i);
}
```
## Acessando elementos do array
Podemos acessar os elementos do array informando o índice que queremos. Assim podemos tanto acessar o valor daquela posição quanto alterar seu valor.
```java
int[] nums = {4,6,8};
System.out.println( nums[0]);

nums[0] = 20;   
System.out.println( nums[0]);
```
**Primeira posição**
_Arrays começam da posição 0(zero)._

## Exceções
Quando acessamos índices de arrays podemos ter alguma exceção, como **java.lang.ArrayIndexOutOfBoundsException**, que ocorre quando acessamos um índice que não existe no array.
```java
int[] nums = {4,6,8};
System.out.println( nums[5]);
```

```java
Exception in thread "main" java.lang.ArrayIndexOutOfBoundsException: 5
```

## Arrays multidimensional
Arrays podem ter mais de uma dimensão. Na pratica quer dizer que podemos criar arrays de arrays .

```java
int[][] nums = new int[2][2];
```java
