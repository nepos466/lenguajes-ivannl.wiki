public class{  

public Test1 {  }

// con un void es un metodo ya no es un constructor y  tiene un tipo de retorno
public void Test1{  }

}

public int Test1{return 0;}
 

No hay error en el codigo, es un metodo raro pero de la clase

E.T.E 2

public class Test1 {
int x;
float y;

public Test1 (int x, float y){  }
public Test1 (float x, int y) {  }
public Test1 (int y, float x ){  }
}
// regla que estes duplicados 

public class probar{

public static void main (String argas[]) {
Test1 objeto1= new Test1(5.8f,12);
Test1 objeto1= new Test1(12,5.8f)
                                         }
}