package com.example.test;

import static org.hamcrest.CoreMatchers.containsString;
import static org.junit.Assert.assertEquals;
import static org.junit.Assert.assertThat;
import static org.junit.Assert.assertTrue;

import java.util.ArrayList;
import java.util.List;

import org.json.JSONException;
import org.junit.Rule;
import org.junit.Test;
import org.junit.rules.ExpectedException;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.web.client.TestRestTemplate;
import org.springframework.core.ParameterizedTypeReference;
import org.springframework.http.HttpEntity;
import org.springframework.http.HttpHeaders;
import org.springframework.http.HttpMethod;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.stereotype.Component;

import com.example.model.Student;

@Component
public class ViewControllerTest {
	
	private int port=8081;
	
	@Autowired
	private TestRestTemplate testRestTemplate;

	@Rule
    public ExpectedException thrown = ExpectedException.none();
	
	List<Student> students = new ArrayList<>();
	HttpHeaders headers = new HttpHeaders();

	HttpEntity<String> entity = new HttpEntity<String>(null, headers);
	
	public ViewControllerTest() {
		Student student = new Student("101", "Sapthika", 2, null);
		students.add(student);
		Student student2 = new Student("101", "Sapthika", 2, null);
		students.add(student2);
	}
	
	private String createURLWithPort(String uri) {
		System.out.println("http://localhost:" + port + uri);
		return "http://localhost:" + port + uri;
	}
	
	@Test
	public void testGetSecondHighestAge() {
		HttpEntity<String> entity = new HttpEntity<String>(null, headers);
		ResponseEntity<Integer> response = testRestTemplate.exchange(
				createURLWithPort("/agetest"),
				HttpMethod.GET, entity, Integer.class);
		assertEquals(HttpStatus.OK, response.getStatusCode());
		System.out.println("Response : "+response.getBody());
		assertEquals(Integer.valueOf(40), response.getBody());
	}
	
	@Test
	public void testGetCount() {
		HttpEntity<String> entity = new HttpEntity<String>(null, headers);
		ResponseEntity<Long> response = testRestTemplate.exchange(
				createURLWithPort("/count"),
				HttpMethod.GET, entity, Long.class);
		assertEquals(HttpStatus.OK, response.getStatusCode());
		System.out.println("Count value : "+response.getBody());
		assertEquals(Long.valueOf(5), response.getBody());
	}
	
	public void testGetByCourseName() {
		ResponseEntity<List<Student>> response = testRestTemplate.exchange(
				createURLWithPort("/students/course/name/{courseName}"),
				HttpMethod.GET, entity, new ParameterizedTypeReference<List<Student>>(){},"Java");
		assertEquals(HttpStatus.OK, response.getStatusCode());
		System.out.println("Response : "+ response.getBody());
		assertEquals(1, response.getBody().size());
	}
	
	public void getStudentByIdUsingSDK() {
		ResponseEntity<Student> response = testRestTemplate.exchange(
				createURLWithPort("/sdk/get/{id}"),
				HttpMethod.GET, entity, new ParameterizedTypeReference<Student>(){},"64");
		assertEquals(HttpStatus.OK, response.getStatusCode());
		System.out.println("Response : "+ response.getBody());
	}
	
	public void deleteStudentByIdUsingSDK() {
		ResponseEntity<String> response = testRestTemplate.exchange(
				createURLWithPort("/sdk/del/{id}"),
				HttpMethod.DELETE, entity, new ParameterizedTypeReference<String>(){},"64");
		assertEquals(HttpStatus.OK, response.getStatusCode());
		System.out.println("Response : "+ response.getBody());
	}
	
	
	public void testGetByCourseId() {
		ResponseEntity<List<Student>> response = testRestTemplate.exchange(
				createURLWithPort("/students/course/id/{courseId}"),
				HttpMethod.GET, entity, new ParameterizedTypeReference<List<Student>>(){},"100");
		assertEquals(HttpStatus.OK, response.getStatusCode());
		System.out.println("Response : "+ response.getBody());
		//assertEquals(2, response.getBody().size());
		assertEquals("Asserting reponse body size", 1, response.getBody().size());
	}
	
	//@Test//(expected = NoSuchElementException.class)
	public void testGetByAsync() throws Exception  {
		//thrown.expect(NullPointerException.class);
		HttpEntity<String> entity = new HttpEntity<String>(null, headers);
		ResponseEntity<String> response = testRestTemplate.exchange(
				createURLWithPort("/sdk/get/{id}"),
				HttpMethod.GET, entity, String.class, "500");
		assertEquals(HttpStatus.INTERNAL_SERVER_ERROR, response.getStatusCode());
		System.out.println(response.getBody());
		assertThat(response.getBody(), containsString("No message available"));
		//System.out.println("Count value : "+response.getBody());
		//assertEquals(Long.valueOf(5), response.getBody());
	}
	
	//@Test
	public void testPostMethodCouchBaseSdk() {
		List<Student> students = new ArrayList<>();
		students.add(new Student("101", "aaaaaaaa", 2, null));
		HttpEntity<List<Student>> entity = new HttpEntity<List<Student>>(students,headers);
		ResponseEntity<Student> response = testRestTemplate.exchange(
				createURLWithPort("/students"),
				HttpMethod.PUT, entity, Student.class);
		System.out.println(response.getBody());
		assertEquals(HttpStatus.NOT_FOUND, response.getStatusCode());
	}
	
	//@Test
	public void testPostMethodCouchBaseSdkNotFound() {
		List<Student> students = new ArrayList<>();
		students.add(new Student("101", "Sapthika", 2, null));
		HttpEntity<List<Student>> entity = new HttpEntity<List<Student>>(students,headers);
		ResponseEntity<Student> response = testRestTemplate.exchange(
				createURLWithPort("/students"),
				HttpMethod.PUT, entity, Student.class);
		System.out.println(response.getBody());
		assertEquals(HttpStatus.ACCEPTED, response.getStatusCode());
	}
	
	@Test
	public void testPostList() {
		
		List<Student> students = new ArrayList<>();
		students.add(new Student("102", "Sapthika", 2, null));
		HttpEntity<List<Student>> entity = new HttpEntity<List<Student>>(students,null);
		ResponseEntity<List<Student>> response = testRestTemplate.exchange(
				createURLWithPort("/sdk/post/list"),
				HttpMethod.POST, entity, new ParameterizedTypeReference<List<Student>>(){} );
		System.out.println(response.getBody());
		assertEquals(HttpStatus.CREATED, response.getStatusCode());
	}
	
	
	@Test
	public void testRetrieveStudentCourse() {
		HttpHeaders headers = new HttpHeaders();

		HttpEntity<Student> entity = new HttpEntity<>(new Student("101", "rja", 5, null));

		ResponseEntity<String> response = testRestTemplate.exchange(
				createURLWithPort("/test"),
				HttpMethod.GET, entity, String.class);
		
		Student student = new Student("101", "Sapthika", 2, null);
		
		ResponseEntity<Student> response1 = testRestTemplate.exchange(
				createURLWithPort("/students"),
				HttpMethod.POST, entity, Student.class);
		
		HttpEntity<String> entity1 = new HttpEntity<String>("42", headers);
		ResponseEntity<Student> response2 = testRestTemplate.exchange(
				createURLWithPort("/students/{id}"),
				HttpMethod.PUT,entity1,Student.class,"42");
		

		String expected = "{id:Course1,name:Spring,description:10 Steps}";
		
		assertEquals(HttpStatus.CREATED, response.getStatusCode());
		assertEquals("Response from API", response.getBody());

		//JSONAssert.assertEquals(expected, response.getBody(), false);
	}
	
	@Test
	public void testPutMethod() {
		HttpEntity<Student> entity = new HttpEntity<Student>(new Student("15", "John", 99,null),headers);
		ResponseEntity<Student> response = testRestTemplate.exchange(
				createURLWithPort("/students"),
				HttpMethod.PUT, entity, Student.class);
		System.out.println(response.getBody());
		assertEquals(HttpStatus.ACCEPTED, response.getStatusCode());
	}
	
	
	public void testPutMethod1() {
		HttpEntity<Student> entity = new HttpEntity<Student>(new Student("15", "xxxx", 99,null),headers);
		ResponseEntity<Student> response = testRestTemplate.exchange(
				createURLWithPort("/students"),
				HttpMethod.PUT, entity, Student.class);
		System.out.println(response.getBody());
		assertEquals(HttpStatus.NOT_FOUND, response.getStatusCode());
	}
	
	public void testAddNew() throws JSONException {
		ResponseEntity<Iterable<Student>> response = testRestTemplate.exchange(
				createURLWithPort("/get/{name}"),
				HttpMethod.GET, entity, new ParameterizedTypeReference<Iterable<Student>>(){},"AAAAAAAAAA");
		

		System.out.println("Body : "+response.getBody());
		assertEquals(HttpStatus.OK, response.getStatusCode());
		List<Student> studentList = new ArrayList<>();
		response.getBody().forEach(studentList::add);
		assertTrue(studentList.isEmpty());
		//assertFalse(studentList.isEmpty());
		//JSONAssert.assertEquals(expected, response.getBody(), false);
	}

	public void executeTests() throws Exception {
		System.out.println("");
		//testGetSecondHighestAge();
		//testAddNew();
		testGetByCourseName();
		testGetByCourseId();
	}

	
	//@Test
	/*public void testTestRestTemplate() {
		ResponseEntity<String> result = testRestTemplate.getForEntity("http://localhost:8081/test", String.class);
		assertEquals("200", result.getStatusCode());
		assertEquals("Response from API", result.getBody());
	}
	
	@Test
	public void testAddNew() throws Exception {
		doNothing().when(userRepository).deleteAll();
		Student student = new Student("101", "Sapthika", 2, null);
		when(userRepository.save(Mockito.any(Student.class))).thenReturn(student);
		MvcResult result = this.mockMvc
				.perform(get("/add"))
				.andExpect(status().isOk())
				.andDo(print())
				.andReturn();
		System.out.println(result.getResponse());
		verify(userRepository,times(1)).deleteAll();
		verify(userRepository,times(5)).save(Mockito.any());
	}

	@Test
	public void testFetchRecords() throws Exception {
		when(userRepository.findAll()).thenReturn(students);
		//userRepository.findAll().forEach(http://marketplace.eclipse.org/marketplace-client-intro?mpc_install=932046System.out::println);
		MvcResult result = this.mockMvc
								.perform(get("/get"))
								.andExpect(status().isOk())
								.andDo(print())
								.andReturn();
		System.out.println(result.getResponse());

	}
	
	@Test
	public void testFetchByName() throws Exception {
		String name ="Abhishek";
		when(userRepository.findByName(name)).thenReturn(students);
		
		MvcResult result = this.mockMvc
								.perform(get("/get/"+name))
								.andExpect(status().isOk())
								.andDo(print())
								.andReturn();
		
		JSONArray jsonArray = new JSONArray();
		System.out.println(result.getResponse());

	}
	
	@Test
	public void testFetchByQuery() throws Exception {
		when(userRepository.findByTheQuery(Mockito.anyString())).thenReturn(students);
		String name ="Abhishek";
		MvcResult result = this.mockMvc
								.perform(get("/get/"+name))
								.andExpect(status().isOk())
								.andDo(print())
								.andReturn();
		assertNotNull(result.getResponse().getContentAsString());
		assertEquals("101", result.getResponse().getContentAsString());
		
		//JSONArray jsonArray = new JSONArray(students);
		//JsonArray jsonArray = new JsonArray(students);
		//System.out.println(result.getResponse());

	}
	
	@Test
	public void testDel() throws Exception {
		doNothing().when(userRepository).deleteAll();
		//doNothing().when(userRepository).deleteById(Mockito.anyString());
		MvcResult result = this.mockMvc
				.perform(delete("/del"))
				.andExpect(status().isOk())
				.andDo(print())
				.andReturn();
		System.out.println(result.getResponse());
		verify(userRepository,times(1)).deleteAll();
		//verify(userRepository,times(1)).deleteById("101");
	}
	
	@Test
	public void testIpFromHostname() throws Exception {
		String ip ="127.0.0.1";
		MvcResult result = this.mockMvc
								.perform(get("ip-from-hostname/"+ip))
								.andExpect(status().isOk())
								.andDo(print())
								.andReturn();
		assertNotNull(result.getResponse().getContentAsString());
	}

	@Test
	public void testIpFromHostnameUnknownHostException() throws Exception {
		String ip ="127";
		MvcResult result = this.mockMvc
								.perform(get("ip-from-hostname/"+ip))
								.andExpect(status().isBadRequest())
								.andDo(print())
								.andReturn();
		assertNotNull(result.getResponse().getErrorMessage());
	}
	
	@Test
	public void testPost()throws Exception{
		when(userRepository.save(Mockito.any())).thenReturn(new Student("101", "Sapthika", 2, null));
		ObjectMapper mapper = new ObjectMapper();
		MvcResult result = this.mockMvc
				.perform(post("/students").contentType(MediaType.APPLICATION_JSON_VALUE).content(
						mapper.writeValueAsString(new Student("101", "Sapthika", 2, null))))				
				.andExpect(status().isCreated()).andReturn();
		assertNotNull(result.getRequest());
	}
	
	@Test
	public void testPut()throws Exception{
		Student student =new Student("101", "Abhishek", 2);
		when(userRepository.findById(Mockito.anyString())).thenReturn(Optional.ofNullable(student));
		when(userRepository.save(Mockito.any())).thenReturn(new Student("101", "Abhishek", 2));
		String id ="101";
		MvcResult result = this.mockMvc
				.perform(put("/students/"+id).contentType(MediaType.APPLICATION_JSON_VALUE))				
				.andExpect(status().isOk())
				.andDo(print())
				.andReturn();
		ObjectMapper mapper = new ObjectMapper();
		assertNotNull(result.getResponse().getContentAsString());
		assertEquals(mapper.writeValueAsString(student), result.getResponse().getContentAsString());
	}
	
	@Test
	public void testPutDataNotFound()throws Exception{
		when(userRepository.findById(Mockito.anyString())).thenReturn(Optional.ofNullable(null));
		String id ="101";
		MvcResult result = this.mockMvc
				.perform(put("/students/"+id).contentType(MediaType.APPLICATION_JSON_VALUE))				
				.andExpect(status().isOk())
				.andDo(print())
				.andReturn();
		System.out.println(result.getResponse().getContentAsString());
		assertTrue(result.getResponse().getContentAsString().isEmpty());
	}
	
	@Test
	public void testHostnameFromIp() {
		String test = viewController.hostnameFromIp("127.0.0.1");
		assertNotNull(test);		
	}
	
	@Test
	public void testAddNewMethod() {
		doNothing().when(userRepository).deleteAll();
		when(userRepository.save(Mockito.any())).thenReturn(new Student("101", "Sapthika", 2, null));
		List<Student> list = viewController.addNew();
		assertNotNull(list);
		assertFalse(list.isEmpty());
		assertEquals(5, list.size());
		verify(userRepository,times(1)).deleteAll();
		verify(userRepository,times(5)).save(Mockito.any());
		verify(userRepository,times(1)).findAll();
	}
	
	
	@Test
	public void testDelMethod() throws Exception {
		doNothing().when(userRepository).deleteAll();
		doNothing().when(userRepository).deleteById(Mockito.anyString());
		viewController.del();
		verify(userRepository,times(1)).deleteAll();
		verify(userRepository,times(1)).deleteById("101");
	}
	
	@Test
	public void testFetchRecordsMethod() throws Exception {
		when(userRepository.findAll()).thenReturn(students);
		List<Student> list = (List<Student>) viewController.fetchRecords();
		assertNotNull(list);
		assertFalse(list.isEmpty());
		assertEquals(2, list.size());
		verify(userRepository,times(1)).findAll();
	}
	
	@Test
	public void testGetCount() throws Exception {
		when(userRepository.count()).thenReturn((long) 5);
		long count = viewController.getCount();
		assertEquals(5, count);
		verify(userRepository,times(1)).findAll();
	}
*/
}