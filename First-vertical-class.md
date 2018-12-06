Welcome to the vertx wiki!
package com.test.verticle;

import java.util.ArrayList;
import java.util.List;
import java.util.UUID;

import com.datastax.driver.core.Cluster;
import com.datastax.driver.core.HostDistance;
import com.datastax.driver.core.PoolingOptions;
import com.datastax.driver.core.ResultSet;
import com.datastax.driver.core.ResultSetFuture;
import com.datastax.driver.core.Session;
import com.google.common.util.concurrent.FutureCallback;
import com.google.common.util.concurrent.Futures;
import com.test.model.Customer;
import com.test.model.Student;

import io.vertx.core.AbstractVerticle;
import io.vertx.core.Future;
import io.vertx.core.Vertx;
import io.vertx.core.http.HttpServerResponse;
import io.vertx.core.json.Json;
import io.vertx.core.json.JsonObject;
import io.vertx.ext.web.Router;
import io.vertx.ext.web.RoutingContext;
import io.vertx.ext.web.handler.BodyHandler;

public class MyFirstVerticle extends AbstractVerticle {

	private List<Student> students = new ArrayList<>();

	// private CassandraSession cassandraSession;
	private Cluster cluster;
	private Session session;

	@Override
	public void init(Vertx vertx, io.vertx.core.Context context) {
		super.init(vertx, context);
		// JsonObject config = context.getConfig();
		// cassandraSession = new DefaultCassandraSession( new Cluster.Builder(), new
		// JsonCassandraConfigurator(vertx), vertx);
		PoolingOptions po = new PoolingOptions();
		po.setCoreConnectionsPerHost(HostDistance.LOCAL, 1);
		po.setMaxConnectionsPerHost(HostDistance.LOCAL, 1);

		/*
		 * DCAwareRoundRobinPolicy dcPolicy = DCAwareRoundRobinPolicy.builder()
		 * .withLocalDc("IPC1VDC1-E2") .withUsedHostsPerRemoteDc(2) .build();
		 */
		// TokenAwarePolicy tokenAwarePolicy = new TokenAwarePolicy(dcPolicy);
		cluster = Cluster.builder().addContactPoint("localhost").withPort(9042).withPoolingOptions(po)
				// .withLoadBalancingPolicy(tokenAwarePolicy)
				.build();

	}

	@Override
	public void start(Future<Void> fut) {
		/*
		 * cassandraSession.onReady( (v) -> { System.out.printf(
		 * "==> CASSANDRA SESSION INITIALIZED\n\t[%b]\n", cassandraSession.initialized()
		 * ); fut.complete(); });
		 */

		Futures.addCallback(cluster.connectAsync("testKeySpace"), new FutureCallback<Session>() {

			@Override
			public void onSuccess(Session result) {
				System.out.println("Cluster connected");
				session = result;
				//fut.complete();

			}

			@Override
			public void onFailure(Throwable t) {
				System.out.println("Cluster connection failed");
				fut.fail(t);
			}

		});

		createSomeData();

		// Create a router object.
		Router router = Router.router(vertx);

		// Bind "/" to our hello message.
		router.route("/").handler(routingContext -> {
			HttpServerResponse response = routingContext.response();
			response.putHeader("content-type", "text/html").end("<h1>Hello from my first Vert.x 3 application</h1>");
		});

		// To access the request body information
		router.route().handler(BodyHandler.create());

		// router.route("/assets/*").handler(StaticHandler.create("assets"));

		router.get("/api/get1").handler(this::getAll);
		router.get("/api/students").handler(this::getAll);
		// router.route("/api/*").handler(BodyHandler.create());
		router.post("/api/customers").handler(this::addOne);
		router.get("/api/customers/:age").handler(this::getOne);
		router.put("/api/students/:id").handler(this::updateOne);
		router.delete("/api/students/:id").handler(this::deleteOne);

		router.get("/api/getCount").handler(this::getCustomerTableCount);

		router.get("/api/allCustomers").handler(this::getAllCustomers);

		// Create the HTTP server and pass the "accept" method to the request handler.
		vertx.createHttpServer().requestHandler(router::accept).listen(
				// Retrieve the port from the configuration,
				// default to 8080.
				config().getInteger("http.port", 8080), result -> {
					if (result.succeeded()) {
						System.out.println("Server started");
						fut.complete();
					} else {
						fut.fail(result.cause());
					}
				});
	}

	private void getCustomerTableCount(RoutingContext routingContext) {
		ResultSetFuture rs = session.executeAsync("SELECT COUNT(*) FROM CUSTOMER");
		Futures.addCallback(rs, new FutureCallback<ResultSet>() {

			@Override
			public void onSuccess(ResultSet result) {
				System.out.println("Total number of records : " + result.all());
				System.out.println("Co-ordinator : " + result.getExecutionInfo().getQueriedHost().toString());
				routingContext.response().setStatusCode(200)
						.putHeader("content-type", "application/json; charset=utf-8")
						.end(Json.encodePrettily("Count calculated"));

			}

			@Override
			public void onFailure(Throwable t) {
				// TODO Auto-generated method stub

			}
		});

	}

	private void getAllCustomers(RoutingContext routingContext) {
		ResultSetFuture rs = session.executeAsync("SELECT * FROM CUSTOMER");
		Futures.addCallback(rs, new FutureCallback<ResultSet>() {

			@Override
			public void onSuccess(ResultSet result) {
				System.out.println("Result : " + result.all());
				routingContext.response().setStatusCode(200)
						.putHeader("content-type", "application/json; charset=utf-8")
						.end(Json.encodePrettily(result.all().size()));

			}

			@Override
			public void onFailure(Throwable t) {
				// TODO Auto-generated method stub

			}
		});

	}

	private void createSomeData() {
		students.add(new Student(101, "name1"));
		students.add(new Student(102, "name2"));
	}

	private void getAll(RoutingContext routingContext) {
		// Write the HTTP response
		// The response is in JSON using the utf-8 encoding
		// We returns the list of bottles
		routingContext.response().putHeader("content-type", "application/json; charset=utf-8")
				.end(Json.encodePrettily(students));
	}

	private void addOne(RoutingContext routingContext) {

		final Customer customer = Json.decodeValue(routingContext.getBodyAsString(), Customer.class);
		String insertQuery = "INSERT INTO CUSTOMER(id,age,firstname,lastname) VALUES (" + UUID.randomUUID() + ","
				+ customer.getAge() + ",'" + customer.getFirstname() + "','" + customer.getLastname() + "')";
		System.out.println(insertQuery);
		ResultSetFuture rs = session.executeAsync(insertQuery);
		Futures.addCallback(rs, new FutureCallback<ResultSet>() {

			@Override
			public void onSuccess(ResultSet result) {
				System.out.println("Total number of records : " + result.all());
				routingContext.response().setStatusCode(201)
						.putHeader("content-type", "application/json; charset=utf-8")
						.end(Json.encodePrettily(customer));

			}

			@Override
			public void onFailure(Throwable t) {
				routingContext.response().setStatusCode(500)
						.putHeader("content-type", "application/json; charset=utf-8")
						.end(Json.encodePrettily(t.getLocalizedMessage()));

			}
		});
	}

	private void getOne(RoutingContext routingContext) {
		final String age = routingContext.request().getParam("age");
		if (age == null) {
			routingContext.response().setStatusCode(400).end();
		} else {
			final Integer ageAsInteger = Integer.valueOf(age);
			ResultSetFuture rs = session.executeAsync("SELECT * FROM CUSTOMER where age=" + ageAsInteger+" ALLOW FILTERING");
			Futures.addCallback(rs, new FutureCallback<ResultSet>() {
				@Override
				public void onSuccess(ResultSet result) {
					result.all().forEach(row ->{
						System.out.println(row);
					});
					System.out.println("Result : " + result.all());
					routingContext.response().setStatusCode(200)
							.putHeader("content-type", "application/json; charset=utf-8")
							.end(Json.encodePrettily(result.all()));
				}

				@Override
				public void onFailure(Throwable t) {
					routingContext.response().setStatusCode(500)
							.putHeader("content-type", "application/json; charset=utf-8")
							.end(Json.encodePrettily(t.getMessage()));

				}
			});
		}
	}

	private void updateOne(RoutingContext routingContext) {
		final String id = routingContext.request().getParam("id");
		JsonObject json = routingContext.getBodyAsJson();
		if (id == null || json == null) {
			System.out.println(id);
			System.out.println(json);
			routingContext.response().setStatusCode(400).end();
		} else {
			final Integer idAsInteger = Integer.valueOf(id);
			Student student = students.stream().filter(s -> s.getId() == idAsInteger).findFirst().orElse(null);
			if (student == null) {
				routingContext.response().setStatusCode(404).end();
			} else {
				student.setName(json.getString("name"));
				routingContext.response().putHeader("content-type", "application/json; charset=utf-8")
						.end(Json.encodePrettily(student));
			}
		}
	}

	private void deleteOne(RoutingContext routingContext) {
		String id = routingContext.request().getParam("id");
		if (id == null) {
			routingContext.response().setStatusCode(400).end();
		} else {
			Integer idAsInteger = Integer.valueOf(id);
			students.remove(students.get(idAsInteger));
		}
		routingContext.response().setStatusCode(204).end();
	}

}