# Universidade de Brasília - Campus Gama

 **Project Language**: Java

 **IDE:** Eclipse

#Cabeçalho

 Toda classe deve conter um cabeçalho com as seguintes informações:


#Comentários: 

Para os comentários com mais de uma linha devem ser utilizados no padrão:
```
 /** 
   *...
 */
```   
     Exemplo:
		/**
		  *File: VehicleOwner.java
		  *Purpose: Maintain Vehicle owner's data
		  */

Os comentários com apenas uma linha, ou que sejam curtos, podem utilizar o formato a seguir:
	
        Exemplo:

		// Empty constructor required.

		OBS: Espaço logo após declaração do "//" e ponto final ao final das sentenças.

Declaração de variáveis e métodos:

- Deve-se adicionar uma quebra de linha após a declaração de alguma variável ou de um bloco de variáveis.

- Cada linha deve ter apenas uma variável declarada.

	Exemplo:

		opcao = Integer.parseInt(sc.nextLine());

		switch(opcao){

                }


Idioma de variáveis, métodos, comentários e classes: Inglês

Padrão de nomes e váriveis: CamelCase

Nomes de Método: Deve conter verbo.

Nomes de Classes: Substantivos
	
        Exemplo:

	        RegisterData
	        VehicleOwner

O uso das chaves deve seguir o seguinte padrão:
	
        Exemplo:

		public void setName(String name){
				this.name = name;

		}

Não dever conter espaço antes ou depois dos parênteses, exceto se houverem operadores.<br><br>
Operadores: Deve conter espaço antes e depois de operadores.<br>
Não deverá haver espaço entre os operadores ++, --, ! e o item ao qual o operador se refere.

	Exemplo 1:

		int hasCar = 0;

	Exemplo 2:

		for(int i = 0; i < ownersList.size(); i++) 

        Exceção: O uso dos operadores  ++, --, +=, *=... não terá espaço entre eles.

Quebra de Linhas: Não haverá duas quebras de linhas seguidas.

- Funções: Deve conter quebra de linha antes e depois de sua declaração.

	Exemplo:

- Classes: Antes e após sua declaração inicial.

- Variável: A variáveis serão declaradas uma em cada linha, formando um bloco de declaração, e após esse haverá uma quebra de linha.

Métodos

- public: Utilizar comentários no formato do javadoc.
		/**
		 Sets the name of the user
		 @param name
		 */

- private: Utilizar comentários de modo a não ser gerado pelo javadoc, seguindo o exemplo.
		/*

		*/

Variáveis

## 6. Referências

* http://sim.di.uminho.pt/disciplinas/poo/0809/GUIA_ESTILO_JAVA.pdf
* http://www.oracle.com/technetwork/java/codeconvtoc-136057.html
* https://google.github.io/styleguide/javaguide.html


