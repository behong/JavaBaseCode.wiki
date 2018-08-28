## interface

```{.java}

interface Func{
 public int calc(int a, int b); 
}

## 실행 CLASS

public class L20180828{

  public static void main(String [] args){
   Func add = (int a,int b) ->  a+b;
   Func sub = (int a,int b) -> a-b;
   Func RAdd =(int a,int b) -> {return a+b;};

   System.out.println(add.calc(7,3) - RAdd.calc(1, 2));  //7
  }

}