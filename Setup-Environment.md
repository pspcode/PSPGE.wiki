# 🎮 How to set up the environment
> after adding the environment settings, you are ready to develop

## ⚙️ Adding Renderings
1. Go to your class that extends **'Application'**. 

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
2. Implement a method to register your class.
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

    @Override
    public void registry() {
        // call the Applications class
        Applications.getApplications().add(new BasicApplication());
    }

}
```