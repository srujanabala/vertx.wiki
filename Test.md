

Logic change 
		if (age==null || age.equalsIgnoreCase("null")) {
			routingContext.response().setStatusCode(400).end("Bad request - Enter proper age value");
		} 

———-—............................








package com.test.verx;

import java.util.List;

import org.junit.After;
import org.junit.Before;
import org.junit.Test;
import org.junit.runner.RunWith;

import com.test.model.Customer;
import com.test.verticle.MyFirstVerticle;

import io.vertx.core.Vertx;
import io.vertx.core.json.Json;
import io.vertx.ext.unit.Async;
import io.vertx.ext.unit.TestContext;
import io.vertx.ext.unit.junit.VertxUnitRunner;

@RunWith(VertxUnitRunner.class)
public class MyFirstVerticleTest {

  private Vertx vertx;

  @Before
  public void setUp(TestContext context) {
    vertx = Vertx.vertx();
    vertx.deployVerticle(MyFirstVerticle.class.getName(),
        context.asyncAssertSuccess());
  }

  @After
  public void tearDown(TestContext context) {
    vertx.close(context.asyncAssertSuccess());
  }

  @Test
  public void testMyApplication(TestContext context) {
    final Async async = context.async();

    vertx.createHttpClient().getNow(8080, "localhost", "/",
     response -> {
      response.handler(body -> {
        context.assertTrue(body.toString().contains("Hello"));
        async.complete();
      });
    });
  }
  
  @Test
  public void testGet1(TestContext context) {
    final Async async = context.async();
    vertx.createHttpClient().getNow(8080, "localhost", "/api/get1",
     response -> {
      response.handler(body -> {
    	System.out.println(body.toString());
    	context.assertEquals(200, response.statusCode());
        context.assertNotNull(body.toString());
        async.complete();
      });
    });
  }
  
  @Test
  public void testCount(TestContext context) {
    final Async async = context.async();
    vertx.createHttpClient().getNow(8080, "localhost", "/api/getCount",
     response -> {
      response.handler(body -> {
    	System.out.println(body.toString());
    	context.assertEquals(200, response.statusCode());
    	context.assertTrue(body.toString().contains("Count calculated"));
        async.complete();
      });
    });
  }
  
  @Test
  public void testGetCustomerByAge(TestContext context) {
	String age ="25";
    final Async async = context.async();
    vertx.createHttpClient().getNow(8080, "localhost", "/api/customers/"+age,
     response -> {
      response.handler(body -> {
    	@SuppressWarnings("unchecked")
		List<Customer> customers = Json.decodeValue(body.toString(), List.class);
    	System.out.println("Customer List : "+customers);
    	System.out.println(body.toString());
    	context.assertEquals(200, response.statusCode());
        context.assertEquals(4, customers.size());
        async.complete();
        
      });
    });
  }
  
  @Test
  public void testGetCustomerByAge_InputNull(TestContext context) {
	String age = null;
    final Async async = context.async();
    vertx.createHttpClient().getNow(8080, "localhost", "/api/customers/"+age,
     response -> {
      response.handler(body -> {
    	context.assertEquals(400, response.statusCode());
        async.complete();
        
      });
    });
  }
  
 /* @Test
  public void checkThatWeCanAdd(TestContext context) {
      Async async = context.async();
      final String json = Json.encodePrettily(new Article("Some title", "Some url"));
      vertx.createHttpClient().post(port, "localhost", "/api/articles")
          .putHeader("Content-Type", "application/json")
          .putHeader("Content-Length", Integer.toString(json.length()))
          .handler(response -> {
              context.assertEquals(response.statusCode(), 201);
              context.assertTrue(response.headers().get("content-type").contains("application/json"));
              response.bodyHandler(body -> {
                  Article article = Json.decodeValue(body.toString(), Article.class);
                  context.assertEquals(article.getTitle(), "Some title");
                  context.assertEquals(article.getUrl(), "Some url");
                  context.assertNotNull(article.getId());
                  async.complete();
              });
          })
          .write(json)
          .end();
  }
}*/
  
}