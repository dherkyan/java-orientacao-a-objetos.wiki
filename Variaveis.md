Variáveis

Java define os seguinte tipo de variáveis:

1. Variáveis de instância
1. Variáveis de classe
1. Variáveis locais
1. Parâmetros

**Variáveis de instância**

São os campos declarados na classe, que não são `static`. Os valores desses campos são exclusivos de cada instância da classe.

```java
class VariaveisDeInstancia{
   private String nome;
}
```

**Variáveis de classe**

São os campos declarados como `static`. Para este tipo de variável existe apenas uma cópia, mesmo que tenha várias instâncias da classe.

```java
class VariaveisDeClasse{
   public static String nome;
}
```

