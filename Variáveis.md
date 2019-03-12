Variáveis

Java define os seguinte tipo de variáveis:

1. Variáveis de instância
1. Variáveis de classe
1. Variáveis locais
1. Parâmetros

**Variável de instância**

São os campos declarados na classe, que não são `static`. Os valores desses campos são exclusivos de cada instância da classe.

```java
class VariaveisDeInstancia{
   private String nome;
}
```

**Variável de classe**

São os campos declarados como `static`. Para este tipo de variável existe apenas uma cópia, mesmo que tenha várias instâncias da classe.

```java
class VariaveisDeClasse{
   public static String nome;
}
```

**Variável de local**

São variáveis declaradas dentro de métodos, não há uma palavra que determine se uma variável é local. variável local não é acessível de fora do método.

```java
class VariaveisLocal{
   void exibirMensagem(){
      String msg = "Java Java";
   }
}
```

**Parâmetros**

São argumentos passados para métodos, construtores

```java
class Parametro{
   void somar(int x, int y){
   }
}
```

### Regras e Convenções para nomes de variáveis

Assim como qualquer outra linguagem de programação java também define regras e convenções para nomear variáveis.

Resumidamente temos as seguintes regras e convenções:

* Pode ser uma sequencia ilimitada de letras e dígitos(unicode).
```java
float total; 
float mediaPonderada;
String nome;
int VERSAO2;
```
* Pode começar com letra, `$` ou `_`. Mesmo sendo permitido, por convenção `$` ou `_` não são utilizados no inicio de nomes, salvo nos casos de geração automática de códigos.
* Quando o nome tiver apenas uma palavra todas devem ser minusculas. Se tiver mais de uma palavra as subsequentes devem ter a primeira letra em maiúscula.
```java
float total; 
float mediaPonderada;
```

* Se a variável representa um valor constante todas as letras devem ser maiúsculas, se formada por mais de uma palavra
devem ser separadas por `_`.

```java
static final float PI = 3.14f ; 
static final float TEMPERATURA_MINIMA = 0.0f ;
```

* Siglas podem ser utilizas por serem de conhecimento mais abrangente como: 
```java 
String CPF;
String CEP;
```

* Por questões de bom senso evite abreviações como:  
```java 
String nm // nome;
String vl // valor;
```

* Não pode ser uma palavra reservada da linguagem. 
```java 
String switch;
```

* Não é permitido espaço em branco.
```java
String media ponderada;
```


