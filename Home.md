# 1- java - Olá Mundo
 public class Main {
  public static void main(String[] args) {
    System.out.println("Hello World");
  }
}

# 2- Variáveis ​​java
https://github.com/xxBrunisxx/CadernoJAVA/blob/main/Main.java

**Atividade Main.java**

class Main {
  public static void main(String[] args) {
    System.out.println("Olá Mundo!");
    int num = 5;
    System.out.println(num);
    int myNum = -2;
    float myFloatNum = 360.2f;
    char myLetter = 'R';
    boolean myBool = true;
    String myText = "Eu amo ser garota de programa";
    System.out.println(myNum);
    System.out.println(myFloatNum);
    System.out.println(myLetter);
    System.out.println(myBool);
    System.out.println(myText);
    System.out.println(myText + myBool);
    //parte dois do codigo
    System.out.println(myText + myBool);
    int x = 5;
    float y = x; 
    System.out.println(x);
    System.out.println(y);
    double myDouble = 9.78d;
    int myInt = (int) myDouble;
    System.out.println (myDouble);
    System.out.println (myInt);
  }
}


**Atividade 4 **

//perguntar para usuário qual a idade 

fun main (){
println ("Qual sua idade?")
var idade = readLine()!!
  println("sua idade é:"+ idade)
  //
  val num = idade.toInt()

  if(num >=18) {
  println ("Você é maior de idade")
  }else{
  println("Você é menor de idade")
  }

} 