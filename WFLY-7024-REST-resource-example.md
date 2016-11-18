## Example REST classes:

    package org.jboss.as.quickstarts.rshelloworld;

import javax.inject.Inject;
import javax.ws.rs.GET;
import javax.ws.rs.POST;
import javax.ws.rs.DefaultValue;
import javax.ws.rs.QueryParam;
import javax.ws.rs.Path;
import javax.ws.rs.Produces;
import javax.ws.rs.Consumes;

/**
 * A simple REST service which is able to say hello to someone using HelloService Please take a look at the web.xml where JAX-RS
 * is enabled
 *
 * @author gbrey@redhat.com
 *
 */

@Path("/hello")
@Produces({ "application/json", "text/plain" })
public class HelloWorld {

    @GET
    public String hello() {
        return "{\"result\":\"Hello World\"}";
    }

    @Path("sub")
    public SubHelloWorld subMessage() {
        return new SubHelloWorld();
    }

}
