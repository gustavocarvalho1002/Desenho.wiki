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
Adapter
Abstract Factory
MethodFactory

## **1. Criacionais**

## **2. Estruturais**

### **2.1 Adapter**

Permitir que um objeto seja substituído por outro que, apesar de realizar a mesma tarefa, possui uma interface diferente.

![](./uml_adapter.png)

Exemplo código adapter(Emppresa que está substuindo o modo de bater ponto por um novo):

**- Ponto de controle atual**

Classe Employee
```java
public class Employee {
	
	private String name;
	
	public Employee (String name) {
		this.name = name;
	}

	public String getName() {
		return name;
	}
}

```
Classe PointControl
```java
public class PointControl {
	
	int pointControlResponsibleID;
	
	public PointControl(int pointControlResponsibleID){
		this.pointControlResponsibleID = pointControlResponsibleID;
	}
	
	public void registerEntry(Employee employee) {
		Calendar calendar = Calendar.getInstance();
		SimpleDateFormat simpleDateFormat = new SimpleDateFormat("dd/MM/yyyy H:m:s");
		String format = simpleDateFormat.format(calendar.getTime());
		System.out.println("Entrada: " + employee.getName() + " �s " + format);
	}
	
	public void registerExit(Employee employee) {
		Calendar calendar = Calendar.getInstance();
		SimpleDateFormat simpleDateFormat = new SimpleDateFormat("dd/MM/yyyy H:m:s");
		String format = simpleDateFormat.format(calendar.getTime());
		System.out.println("Sa�da: " + employee.getName() + " �s " + format);
	}

}
```

**- Adapter**
Classe PointControlAdapter
```java
public class PointControlAdapter extends PointControl {
	
	private NewPointControl newPointControl;

	public PointControlAdapter(int pointControlResponsibleID) {
		super(pointControlResponsibleID);
		this.newPointControl = new NewPointControl(001);
	}
	
	public void registerEntry(Employee employee){
		this.newPointControl.register(employee, true);
	}
	
	public void registerExit(Employee employee){
		this.newPointControl.register(employee, false);
	}

}
```

**- Adaptee**
Classe pointControlResponsibleID
```Java
public class NewPointControl {
	
	int pointControlResponsibleID;
	
	public NewPointControl(int pointControlReponsibleID){
		this.pointControlResponsibleID = pointControlResponsibleID;
	}

	public void register(Employee employee, boolean isEntry){
		Calendar calendar = Calendar.getInstance();
		SimpleDateFormat simpleDataFormat = new SimpleDateFormat("dd/MM/yyyy H:m:s");
		String format = simpleDataFormat.format(calendar.getTime());
		
		if(isEntry == true){
			System.out.println("Entrada: " + employee.getName() + " �s " + format);
		} else{
			System.out.println("Sa�da: " + employee.getName() + " �s " + format);		
		}		
	}
}
```



## **3. Comportamentais**
