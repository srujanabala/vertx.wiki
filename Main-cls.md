1. Include main method
public static void main(String[] args)  {
		Vertx vertx = Vertx.vertx();
	    vertx.deployVerticle(MyFirstVerticle.class.getName());
}
No need to build jar. After adding main method, just run as Java application.

2. Customer mapping from Result set. And its giving all results in the response.

	private void getAllCustomers(RoutingContext routingContext) {
		ResultSetFuture rs = session.executeAsync("SELECT * FROM CUSTOMER");
		Futures.addCallback(rs, new FutureCallback<ResultSet>() {

			@Override
			public void onSuccess(ResultSet 
			public void onSuccess(ResultSet result) {
				
				List<Customer> customers = result.all().stream().map(this::mapCustomer).collect(Collectors.toList());
				System.out.println("Result : " + result.all());
				routingContext.response().setStatusCode(200)
						.putHeader("content-type", "application/json; charset=utf-8")
						.end(Json.encodePrettily(customers));

			}
			
			private Customer mapCustomer(Row row) {
				return new Customer(row.getUUID("id"), row.getString("firstname"), row.getString("lastname"), row.getInt("age"));
			}
			@Override
			public void onFailure(Throwable t) {
					routingContext.response().setStatusCode(500)
					.end("General error : "+t.getMessage());

			}
		});

	}