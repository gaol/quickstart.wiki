## Example REST classes:

1. Root REST resource class: `HelloWorld.java`:

<noformat>
    package org.jboss.as.quickstarts.rshelloworld;
    import javax.ws.rs.GET;
    import javax.ws.rs.Path;
    import javax.ws.rs.Produces;
    @Path("/hello")
    @Produces({ "application/json", "text/plain" })
    public class HelloWorld {
    
        @GET
        public String hello() {
            return "{\"result\":\"Hello World\"}";
        }
        
        // This is the sub resource locators
        @Path("sub")
        public SubHelloWorld subMessage() {
            return new SubHelloWorld();
        }
    }
</noformat>