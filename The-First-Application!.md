## Application 

the first of all you should have is a class to extend **'Application'**, because that's where everything in your 
application will be initialized and rendered.
**how can I do that?** Follow these steps:       

1. `Create the responsible class.`
```java
public class BasicApplication { }
```

2. `Extend the 'Application' class.`
```java
public class BasicApplication extends Application { }
```

3. `Implements all methods`
```java
public class BasicApplication extends Application {

    @Override
    public void onStart() {

    }

    @Override
    public void render() {

    }

    @Override
    public void free() {

    }
}
```
## Window
now that you already have the class responsible for initializing and rendering your components, it's time to create the window of your application and to do that is pretty simple! Because the API already provides a specific class for this, where it already contains everything you need! See:

1. `Creating the class`
- Create a Main class to contain the main method there
```java
public class ApplicationMain {
    
    public static void main(String[] args) { };

}
```

2. `Initializing the window`
- now the only thing you need to do is put the following things
```java
public class ApplicationMain {

    public static void main(String[] args) {
                                           // add here the information of your game
                                           // like width, height and title
        new LwjglApplication(new LwjglConfig(1280, 720, "Hello PSPGE!"));
    }
}
```
