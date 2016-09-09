# Universidade de Brasília - Campus Gama

 **Project Language:** Java

 **IDE:** Eclipse

 **Idioma Padrão:** Inglês

 **Versão:** 0.3

##Cabeçalho

 Toda classe deve conter um cabeçalho com o seguinte padrão:

```
/** 
   *...
 */
```   
Exemplo:
```
/**
  *File: VehicleOwner.java
  *Purpose: Maintain Vehicle owner's data
  */
```

##Classes

Devem ter nomes significativos e com letras maiúsculas

Exemplo correto:
```
public class Explosion extends SolidObject {
```

Exemplo incorreto:
```
public class explosion extends solidObject {
```


##Comentários

Para os comentários com mais de uma linha ou cabeçalhos deve ser utilizados o seguinte padrão:

```
 /** 

   *...

 */
```
Exemplo:
```
   /**
     * If medium tank is engaged with player, it will send alert to
     * nearby tanks
     */
```
Os comentários curtos devem utilizar o seguinte padrão:

```
// Comment 
```  
Exemplo correto:

```
// Empty constructor required.
```

Exemplo incorreto:

```
/* Empty constructor required. */
```

## Variáveis

* Os nomes de variáveis devem ser substantivos e seguir o padrão CamelCase
* Deve ser atribuído valor às variáveis no momento em que são declaradas 
* As variáveis devem possuir nome significativo

Exemplo correto:
```
String vehicleOwner = "John";
```
Exemplo incorreto: 
```
String v_owner;
```
## Métodos

* Deve haver um espaço entre o parentese de fechamento dos parâmetros e a chave de inicio do método quando não estiverem sendo passados parâmetros

* Deve haver uma quebra entre a declaração e o inicio da escrita do método

* Deve haver uma quebra de linha para o fechamento do método

Exemplo:
```
 public rectangle2D getBoundary2D() {

	    return boundary2D; 
	}
```
## Declaração de variáveis e métodos:

* Deve-se adicionar uma quebra de linha após a declaração de alguma variável ou de um bloco de variáveis.

* A variáveis serão declaradas uma em cada linha, formando um bloco de declaração, e após esse haverá uma quebra de linha.

* Cada linha deve ter apenas uma variável declarada.

* Dever conter espaço antes e depois dos parâmetros dos métodos

Exemplo correto:
```
 int opcao = Integer.parseInt( sc.nextLine() );
```
```
 switch( opcao ){
  .
  .
  .                  
 }
```
Exemplo incorreto:
```
opcao=Integer.parseInt(sc.nextLine());
```
```
switch(opcao){
 .
 .
 .
}
```

* Deve conter espaço antes e depois de operadores.

Exemplo correto:
```
  int hasCar = 0;
```
Exemplo incorreto:
```
 int hasCar=0;
```

* Não deverá haver espaço entre os operadores ++, --, ! e o item ao qual o operador se refere.

Exemplo correto:
```
 for(int i = 0; i < ownersList.size(); i++) 
```
Exemplo incorreto:
```
for(int i=0; i<ownersList.size(); i ++)
```

* Não haverá duas quebras de linhas seguidas.


## Referências

* http://sim.di.uminho.pt/disciplinas/poo/0809/GUIA_ESTILO_JAVA.pdf
* http://www.oracle.com/technetwork/java/codeconvtoc-136057.html
* https://google.github.io/styleguide/javaguide.html


