In any class you can call the constructor to create a new instance for the RevloAPI.

For all methods in the instance required catch the "RevloException" for any error.

# Example
```java
package net.mrdoc.examplerevloapi;

import net.mrdoc.revloapi.exception.RevloException;

/**
 * Created by Doc on 10-01-2017.
 *
 * @author Doc
 */
public class RevloExample {

    /**
     * AutoRun this
     * @param args not need here
     */
    public static void main(String[] args) {
        try {
            RevloAPI api = new RevloAPI("MyAPIKey"));
            
            //i need see debug code (?
            api.setDEBUGMODE(true);
        } catch (RevloException e) { //API Errors
            e.printStackTrace();
        }
    }
}
```