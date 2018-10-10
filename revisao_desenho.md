# Conceitos de Orientação
## **Herença**

Classe Pessoa:
```java
public class Pessoa {
    public String nome;
    public String cpf;
    public Date data_nascimento;
     
    public Pessoa(String _nome, String _cpf, Date _data) {
        this.nome = _nome;
        this.cpf = _cpf;
        this.data_nascimento = _data;
    }
}
```
Classe Aluno, herda de Pessoa: 

```java
public class Aluno extends Pessoa {
    public Aluno(String _nome, String _cpf, Date _data) {
        super(_nome, _cpf, _data);
    }
    public String matricula;
}
```

## **Sobrescrita de Método**
Sobrescrita do método **getBonificação**

```java
public class Funcionario {
        protected String nome;
        protected String cpf;
        protected double salario;

        public double getBonificacao() {
            return this.salario * 0.10;
        }
        // métodos
    }
 
public class Gerente extends Funcionario {
        int senha;
        int numeroDeFuncionariosGerenciados;

        @Override // A anotaçao overide é opcional
        public double getBonificacao() {
            return this.salario * 0.15;
        }
        // ...
    }
```
## **Classes Abstratas**
As classes abstratas são as que **não permitem realizar qualquer tipo de instância**. São classes feitas especialmente para serem modelos para suas classes derivadas. As classes derivadas, via de regra, **deverão sobrescrever os métodos** para realizar a implementação dos mesmos. As classes derivadas das classes abstratas são conhecidas como **classes concretas**.

Classe abstrata:
```java
public abstract class Funcionario
     {
         public string Nome;
         public decimal Salario;
   
         public abstract void Reajustar();
     }
```
Classe que herda de uma abstrata precisa obrigatoriamente implementar os métodos abstratos:
```java
public class Programador : Funcionario
     {
         public override void Reajustar()
         {
             Salario += 1000;
         }
     }
```

## **Interface**

A interface é um recurso muito utilizado em Java, bem como na maioria das linguagens orientadas a objeto, para “obrigar” a um determinado grupo de classes a ter métodos ou propriedades em comum para existir em um determinado contexto.


Interface FiguraGeometrica:
```java
public interface FiguraGeometrica
{
 public String getNomeFigura(); 
 public int getArea();
 public int getPerimetro();
}
```
Classe Quadrado:
```java
public class Quadrado implements FiguraGeometrica {
 
    private int lado;
 
    //gets e sets de lado ....
        
    //metodos da interface     
    @Override
    public int getArea() {
        int area = 0;
        area = lado * lado;
 
        return area;
    }
 
    @Override
    public int getPerimetro() {
        int perimetro = 0;
 
        perimetro = lado * 4;
        return perimetro;
    }
 
    @Override
    public String getNomeFigura() {
        return "quadrado";
    }
}
```

------------------------------------------------

# UML

## **Relações:**
![](./uml_relacoes.png)

### **1. Associação**
São relacionamentos estruturais entre instâncias e especificam que objetos de uma classe estão ligados a objetos de outras classes. Podemos ter associação uniaria , binária , etc.

### **2. Generalização(Herença)**
Relacionamento entre um elemento mais geral e um mais específico. Onde o elemento mais específico herda as propriedades e métodos do elemento mais geral. 

### **3. Generalização(Herença)**
São relacionamentos de utilização no qual uma mudança na especificação de um elemento pode alterar a especificação do elemento dependente. A dependência entre classes indica que os objetos de uma classe usam serviços dos objetos de outra classe.

### **4. Agregação**
tipo de associação ( é parte de , todo/parte) onde o objeto parte é um atributo do todo ; onde os objetos partes somente são criados se o todo ao qual estão agregados seja criado. Ex: Mão é formada por dedos da mão.

###  **5. Composição**
Relacionamento entre um elemento ( o todo) e outros elementos (as partes) onde as parte só podem pertencer ao todo e são criadas e destruídas com ele.


# **Padrões GOF**

Template MEthod
Strategy
Composite
Abstract Factory
MethodFactory

## **1. Criacionais**

### **1.1 Factory Method**

Permite às classes delegar para subclasses decidirem, isso é feito através da criação de objetos que chamam o método fabrica especificado numa interface e implementado por um classe filha ou implementado numa classe abstrata e opcionalmente sobrescrito por classes derivadas.

![](./uml_factory_method.png)

Exemplo código Factory Method:

*produtos abstratos e concretos*
```javac
public abstract class Pessoa {
 
    public String nome;
    public String sexo;
 
}
 
class Homem extends Pessoa {
     
    public Homem(String nome) {
        this.nome = nome;
        System.out.println(“Olá Senhor ” + this.nome);
    }
}
 
class Mulher extends Pessoa {
     
    public Mulher(String nome) {
        this.nome = nome;
        System.out.println(“Olá Senhora ” + this.nome);
    }
 
}
```

*implementaçaõ do factory method*

```java
class FactoryPessoa {
 
    public Pessoa getPessoa(String nome, String sexo) {
        if (sexo.equals(“M”))
            return new Homem(nome);
        if (sexo.equals(“F”))
            return new Mulher(nome);
    }
 
}
```

*execução*
```java
public class TesteApp {
     
    public static void main(String args[]) {
        FactoryPessoa factory = new FactoryPessoa();
        String nome = “Carlos”;
        String sexo = “M”;
        factory.getPessoa(nome, sexo);
    }
}
```
## **2. Estruturais**

### **2.1 Adapter**

Permitir que um objeto seja substituído por outro que, apesar de realizar a mesma tarefa, possui uma interface diferente.

![](./uml_adapter.png)

Exemplo código adapter:

Adaptador de entrada
```java
//Classe adaptada(Adaptee)
class EntradaPS2 {

    //Solicitação Especifica
    public void conectarEntradaPS2() {
        System.out.println("Conectado na entrada PS2");
    }
}

//Classe alvo(Target)
class EntradaUSB {

    //Solicitação
    public void conectarEntradaUSB() {
        System.out.println("Conectado na entrada USB");
    }
}

//Classe adaptador(Adapter)
class AdapterEntrada extends EntradaUSB {

    private EntradaPS2 entradaPS2;

    public AdapterEntrada(EntradaPS2 entradaPs2) {
        this.entradaPS2 = entradaPs2;
    }

    //Solicitação
    public void conectarEntradaUSB() {
        entradaPS2.conectarEntradaPS2();
    }
}

//Classe Cliente(Client)
public class Teclado {

    public static void main(String[] args) {
        EntradaPS2 ps2 = new EntradaPS2();
        AdapterEntrada adaptador = new AdapterEntrada(ps2);
        adaptador.conectarEntradaUSB();
    }
}
}
```
### **2.2 Composite**
Padrão de projeto de software utilizado para representar um objeto formado pela composição de objetos similares. Este conjunto de objetos pressupõe uma mesma hierarquia de classes a que ele pertence. Tal padrão é, normalmente, utilizado para representar listas recorrentes - ou recursivas - de elementos.

![](./uml_composite.png)

Exemplo de código composite:

*component*
```java
public interface Stretch {
	
	public void printStretch();
}
```

*leaf 1*
```java
public class StretchByCar implements Stretch {
	
	private String direction;

	public StretchByCar(String direction, double distance){
		this.direction = direction;
	}
	
	@Override
	public void printStretch() {
		System.out.println("Go by Car: ");
		System.out.println(this.direction);
	}
	
}
```
*leaf 2*
```java
public class StretchByFoot implements Stretch {
	
	private String direction;

	public StretchByFoot(String direction, double distance){
		this.direction = direction;
	}
	
	@Override
	public void printStretch() {
		System.out.println("Go by Foot: ");
		System.out.println(this.direction);
	}
}
```

```java
public class StretchBySubway implements Stretch {
	
	private String direction;

	public StretchBySubway(String direction, double distance){
		this.direction = direction;
	}
	
	@Override
	public void printStretch() {
		System.out.println("Go by Subway: ");
		System.out.println(this.direction);
	}
	
}
```

*execução*
```java
public class CompositeTest {

	public static void main(String[] args) {
		Stretch stretch01 = new StretchByFoot("Go to Dundas Street.");
		Stretch stretch02 = new StretchByCar("Go to Main Av.");
		Stretch stretch03 = new StretchByCar("Go to Palace Square");
		Stretch stretch04 = new StretchBySubway("Go to Lincon St.");
		
		Path path1 = new Path();
		path1.addStretch(stretch01);
		path1.addStretch(stretch02);
		System.out.println("First Path: ");
		path1.printStretch();
		
		Path path2 = new Path();
		path2.addStretch(path1);
		path2.addStretch(stretch03);
		System.out.println("--------------");
		System.out.println("Second Path: ");
		path2.printStretch();
		
		Path path3 = new Path();
		path3.addStretch(path2);
		path3.addStretch(stretch04);
		System.out.println("--------------");
		System.out.println("Third Path: ");
		path3.printStretch();	
	}
}
```

### **2.3 Decorator**
Padrão de projeto de software que permite adicionar um comportamento a um objeto já existente em tempo de execução, ou seja, agrega dinamicamente responsabilidades adicionais a um objeto.[1] Decorators oferecem uma alternativa flexível ao uso de herança para estender uma funcionalidade, com isso adiciona-se uma responsabilidade ao objeto e não à classe.

![](./uml_decorator.png)

Exemplo de código decorator:

*componente*
```java
public interface Arma{

  public void montar();
}
```

*component concreto*
```java
public class ArmaBase implements Arma{

  @Override
  public void montar(){
    System.out.println("Essa é uma arma base");
  }
}
```

*decorator*
```java
public class ArmaDecorator implements Arma{

  public Arma arma;

  public ArmaDecorator(Arma arma){
    this.arma = arma;
  }

  @Override
  public void montar(){
    this.arma.montar();
  }
}
```

*decorator concreto 1*
```java
public class Mira extends ArmaDecorator{

  public Mira(Arma arma){
    super(arma);
  }

  @Override
  public void montar(){
    super.montar();
    System.out.println("Adicionando mira a arma");
  }

}
```

*decorator concreto 2*
```java
public class Silenciador extends ArmaDecorator{

  public Silenciador(Arma arma){
    super(arma);
  }

  @Override
  public void montar(){
    super.montar();
    System.out.println("Adicionando silenciador a arma");
  }

}
```

*execução*
```java
/* Monta uma arma com mira e silenciador */
Arma armaCompleta = new Silenciador( new Mira( new ArmaBase() ) );
armaCompleta.montar();

/* Monta uma arma sem acessórios */
Arma armaB = new ArmaBase();
armaB.montar();

/* Monta uma arma com silenciador */
Arma armaComSilenciador = new Silenciador( armaB );
armaComSilenciador.montar();

/* Monta uma arma com mira */
Arma armaComMira = new Mira( armaB );
armaComMira.montar();
```


## **3. Comportamentais**
