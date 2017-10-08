# Patrón Strategy

### Objetivos del patrón strategy
El libro **_Design Patterns: Elements of Reusable Object-Oriented Software_** nos indica que el patrón busca
> Definir una familia de algoritmos, encapsular cada uno de ellos y hacerlos intercambiables. Strategy permite cambiar el algoritmo independientemente de los clientes que lo utilicen.

Esto nos da una serie de ventajas con escenarios en los cuales tenemos una misma accion que se puede hacer de múltiples formas diferentes, el patrón se encarga entonces de encapsular distintos algoritmos usando una interfaz como plantilla para que sus hijos implementen el algoritmo que necesitan permitiendo esto realizar cambios de estrategia en tiempo de ejecución.

### Diagrama de clases

![](https://upload.wikimedia.org/wikipedia/commons/3/32/Strategy_Pattern.jpg)

Como se muestra en el gráfico anterior contamos con una interfaz Strategy, la cual contiene los metodos que seran modificados en cada una de las situaciones, en este caso ConcreteStrategyA y ConcreteStrategyB. Ya con esto implementado desde la clase Context se puede utilizar cualquiera de las dos estrategias dependiendo del caso.

### Escenario de ejemplo
En un clásico juego de video de disparos un jugador puede hacer las acciones básicas con un arma que son disparar, recargar arma y revisar cuanta munición queda. El problema es que en un juego usualmente se pueden portar varias armas en diferentes etapas del mismo, pero todas responden a las mismas acciones, es ahí donde puede ser aplicado el patrón.

### Aplicación del patrón

![](https://raw.githubusercontent.com/joaquin-z/APAW-ECP1-JOAQUIN/develop/docs/strategy.PNG)

La interfaz es simple y solo se añaden los métodos que usaran las clases que la implementarán

public interface AccionesArma {
        
    void disparar();
    
    void recargar();
    
    int municion();
}

Ahora si vemos la clase Rifle, implementará los metodos basicos pero como vemos comienza con una cantidad de baas de 60, y al disparar se disminuyen 3 balas cada vez

public class Rifle implements AccionesArma {
    
    private int municion = 60;

    @Override
    public void disparar() {
        this.municion -= 3;
    }

    @Override
    public void recargar() {
        this.municion = 60;
    }

    @Override
    public int municion() {
        return this.municion;
    }

A diferencia de la clase pistola que disminuye en una cada vez que realiza un disparo y su munición límite es de 15

public class Pistola implements AccionesArma {
    
    private int municion = 15;

    @Override
    public void disparar() {
        this.municion -= 1;
    }

    @Override
    public void recargar() {
        this.municion = 15;
    }
    
    @Override
    public int municion() {
        return this.municion;
    }

}
