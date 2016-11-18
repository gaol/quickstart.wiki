## Example REST classes:

1. Root REST resource class: `HelloWorld.java`:
<pre>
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
</pre>
2. Sub REST resource locator class: `SubHelloWorld.java`:

<pre>
public class SubHelloWorld {
    @GET
    public String hello() {
        return "Hello in Sub";
    }
}
</pre>

Assume the war file is called: `wildfly-helloworld-rs.war`

The source code of the example can be found at: https://github.com/gaol/quickstart/tree/WFLY-7210-examples/helloworld-rs

> NOTE: the only root REST resource is `HelloWorld.java`, which means there will be only one child resource in the management model under `/deployment=wildfly-helloworld-rs.war/subsystem=jaxrs/rest-resource=org.jboss.as.quickstarts.rshelloworld.HelloWorld`

## Command to show the REST resources in WildFly:

### Show child resources only
<pre>
[standalone@localhost:9990 /] /deployment=wildfly-helloworld-rs.war/subsystem=jaxrs:read-children-resources(child-type=rest-resource)
{
    "outcome" => "success",
    "result" => {"org.jboss.as.quickstarts.rshelloworld.HelloWorld" => {}}
}
</pre>

### Show all rest-resources information:
<pre>
[standalone@localhost:9990 /] /deployment=wildfly-helloworld-rs.war/subsystem=jaxrs/rest-resource=*:read-resource(include-runtime=true,recursive=true)
{
    "outcome" => "success",
    "result" => [{
        "address" => [
            ("deployment" => "wildfly-helloworld-rs.war"),
            ("subsystem" => "jaxrs"),
            ("rest-resource" => "org.jboss.as.quickstarts.rshelloworld.HelloWorld")
        ],
        "outcome" => "success",
        "result" => {
            "resource-class" => "org.jboss.as.quickstarts.rshelloworld.HelloWorld",
            "rest-resource-paths" => [{  <---  HERE IS THE METRICS ATTRIBUTE
                "resource-path" => "/hello",
                "consumes" => undefined,
                "produces" => [
                    "application/json",
                    "text/plain"
                ],
                "java-method" => "java.lang.String org.jboss.as.quickstarts.rshelloworld.HelloWorld.hello()",
                "resource-methods" => ["GET /wildfly-helloworld-rs/rest/hello"]
            }],
            "sub-resource-locators" => [{   <---  HERE IS THE METRICS ATTRIBUTE
                "resource-class" => "org.jboss.as.quickstarts.rshelloworld.SubHelloWorld",
                "rest-resource-paths" => [{
                    "resource-path" => "/hello/sub/",
                    "consumes" => undefined,
                    "produces" => undefined,
                    "java-method" => "java.lang.String org.jboss.as.quickstarts.rshelloworld.SubHelloWorld.hello()",
                    "resource-methods" => ["GET /wildfly-helloworld-rs/rest/hello/sub/"]
                }],
                "sub-resource-locators" => undefined
            }]
        }
    }]
}

</pre>


> `rest-resource-paths` and `sub-resource-locators` are metrics attributes of the management resource: `/deployment=wildfly-helloworld-rs.war/subsystem=jaxrs/rest-resource=org.jboss.as.quickstarts.rshelloworld.HelloWorld`

