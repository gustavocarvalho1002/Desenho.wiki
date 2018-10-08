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

