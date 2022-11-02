**Factory to use RestEasy test classes :**

```java
package xxx ;

import static java.util.stream.Collectors.toMap ;
import static org.apache.commons.lang3.StringUtils.isNotBlank ;

import java.util.AbstractMap ;
import java.util.Map ;

import org.jboss.resteasy.core.Dispatcher ;
import org.jboss.resteasy.mock.MockHttpRequest ;
import org.jboss.resteasy.mock.MockHttpResponse ;

import com.sporniket.libre.networking.http.restcallabstraction.RestCall ;
import com.sporniket.libre.networking.http.restcallabstraction.RestCallException ;
import com.sporniket.libre.networking.http.restcallabstraction.RestRequestMethod ;
import com.sporniket.libre.networking.http.restcallabstraction.RestResponse_Builder ;

/**
 * Factory that build a rest call using a RestEasy dispatcher.
 */
public class RestCallFactoryRestEasy {

    public static final RestCall build(Dispatcher dispatcher) {
        return req -> {
            try {
                final MockHttpRequest request = (RestRequestMethod.POST == req.getMethod()) || isNotBlank(req.getBody()) //
                        ? MockHttpRequest.post(req.getUrl()).content(req.getBody().getBytes(req.getBodyEncoding()))
                        : MockHttpRequest.get(req.getUrl()) ;

                final Map<String, Object> headers = req.getHeaders() ;
                if ((null != headers) && !headers.isEmpty()) {
                    headers.entrySet().stream()//
                            .forEach(h -> request.header(h.getKey(), (String) h.getValue())) ;
                }

                final MockHttpResponse response = new MockHttpResponse() ;

                dispatcher.invoke(request, response) ;

                return new RestResponse_Builder()//
                        .withStatus(response.getStatus())//
                        .withHeaders(response.getOutputHeaders().entrySet()//
                                .stream()//
                                .map(e -> new AbstractMap.SimpleEntry<>(//
                                        e.getKey(), //
                                        e.getValue().isEmpty() //
                                                ? null
                                                : e.getValue().size() == 1 //
                                                        ? e.getValue().get(0)
                                                        : e.getValue()))//
                                .collect(toMap(Map.Entry<String, Object>::getKey, Map.Entry<String, Object>::getValue))) //
                        .withBody(response.getContentAsString()) //
                        .done() ;
            } catch (final Exception e) {
                throw new RestCallException(e.getMessage(), e) ;
            }
        } ;
    }
}

```

**Base class for the test classes :**

```java
import org.jboss.resteasy.mock.MockDispatcherFactory ;
import com.sporniket.libre.networking.http.restcallabstraction.RestCall ;
import com.sporniket.libre.networking.http.restcallabstraction.RestResponse ;
import xxx.RestCallFactoryRestEasy ;

public abstract class MyBaseClassForTests {

    protected final Dispatcher dispatcher = MockDispatcherFactory.createDispatcher() ;

    protected final RestCall restCall = RestCallFactoryRestEasy.build(dispatcher) ;


}
```

** Call in a test class : **

```java
public class MyTestClass extends MyBaseClassForTests {

    @Test
    public void shouldDoThat() throws Exception {
        //...
        RestResponse r = RestCall.perform(new RestRequest_Builder()// use the builder to build your request
               .done())

        //verify the content of r...
    }
}
```