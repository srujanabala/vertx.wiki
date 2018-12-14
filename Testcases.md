 Post
@Test
  public void checkThatWeCanAdd(TestContext context) {
      Async async = context.async();
      final String json = Json.encodePrettily(new Customer(UUID.randomUUID(),"FirstName", "LastName", 30));
      vertx.createHttpClient().post(port, "localhost", "/api/customers")
          .putHeader("Content-Type", "application/json")
          .putHeader("Content-Length", Integer.toString(json.length()))
          .handler(response -> {
              context.assertEquals(response.statusCode(), 201);
              context.assertTrue(response.headers().get("content-type").contains("application/json"));
              response.bodyHandler(body -> {
            	  Customer customer = Json.decodeValue(body.toString(), Customer.class);
                  context.assertEquals(customer.getFirstname(), "FirstName");
                  context.assertEquals(customer.getLastname(), "LastName");
                  context.assertEquals(customer.getAge(), 30);
                  context.assertNotNull(customer.getId());
                  async.complete();
              });
          })
          .write(json)
          .end();
  }

@Test
  public void checkThatWeCanUpdate(TestContext context) {
      Async async = context.async();
      final String json = Json.encodePrettily(new Customer(UUID.randomUUID(),"FirstName", "LastName", 30));
      vertx.createHttpClient().put(port, "localhost", "/api/customers/"+"25")

          .putHeader("Content-Type", "application/json")
          .putHeader("Content-Length", Integer.toString(json.length()))
          .handler(response -> {
              context.assertEquals(response.statusCode(), 200);
              context.assertTrue(response.headers().get("content-type").contains("application/json"));
              response.bodyHandler(body -> {
            	  Customer customer = Json.decodeValue(body.toString(), Customer.class);
                  context.assertEquals(customer.getFirstname(), "FirstName");
                  context.assertEquals(customer.getLastname(), "LastName");
                  context.assertEquals(customer.getAge(), 30);
                  context.assertNotNull(customer.getId());
                  async.complete();
              });
          })
     .write(json)
          .end();
  }