* HelloMVC/src/Controller/Home.java
~~~
String action = request.getParameter("action");
String page=null;

if(action.equals("login"))page="/view/loginForm.jsp";            //loginForm.jsp로 이동
else if(action.equals("register"))page="/view/registerForm.jsp"; //registerForm.jsp로 이동
else page="view/error.jsp";                                      //error.jsp로 이동

RequestDispatcher dispatcher=request.getRequestDispatcher(page); //jsp 경로를 page로 지정
dispatcher.forward(request, response);                           //포워딩시킴.
~~~

* HelloMVC/src/Controller/DoRegister.java
~~~
String id = request.getParameter("id");
String password = request.getParameter("password");
String name = request.getParameter("name");
String gender = request.getParameter("gender");
String email = request.getParameter("email");                //RegisterForm에서 정보를 받음.

Customer customer = new Customer(id, password, name, gender, email);  //customer에 정보를 추가.
request.setAttribute("customer", customer);

CustomerService service = (CustomerService) CustomerService.getInstance(); //customerService를 허용.
service.addCustomer(customer);  //CustomerService의 addCustomer

RequestDispatcher dispatcher = request.getRequestDispatcher("/view/registerSuccess.jsp"); //registerSuccess.jsp로 이동.
dispatcher.forward(request, response);
~~~

* HelloMVC/src/Controller/DoLogin.java
~~~
String id=request.getParameter("id");
String password=request.getParameter("password");    //LoginForm에서 id와 password를 받음.
		
CustomerService service=(CustomerService)CustomerService.getInstance();     //customerService를 허용.
Customer customer=service.login(id,password); //id와 pwd를 customer에 넘겨줘서 CustomerService의 login 실행
        
request.setAttribute("customer" , customer);//customer에 customer 저장
		
String page;
	    
//회원가입 정보가 없는 경우.
if(customer==null){
	page="/view/loginFail.jsp";       //loginFail로 이동
	request.setAttribute("id", id);   //id값을 가지고 감.
 } 
 //회원가입 정보가 있는 경우.
 else {
	page="/view/loginSuccess.jsp";              //loginSuccess로 이동
	request.setAttribute("customer", customer); //customer 정보를 가지고 감.
}
	    
RequestDispatcher dispatcher=request.getRequestDispatcher(page); //page로 이동
dispatcher.forward(request, response);
~~~

* HelloMVC/src/service/CustomerService.java 
~~~
public class CustomerService {

	private Map<String, Customer> customers;

	// 싱글톤->static final을 하므로써 클래스에 instance라는 객체 하나만 존재.
	private static final CustomerService instance = new CustomerService();

	// 생성자->CustomerService의 클래스에서만 접근가능
	private CustomerService() {
		// HashMap에 대한 객체 생성.
		customers = new HashMap<String, Customer>();
	}

	// 외부에서는 생성자를 호출할 수 없어 getInstance를 호출하므로써 instance를 가져옴.
	public static CustomerService getInstance() {
		return instance;
	}

// ----------------------------------------------------------------------
	public void addCustomer(Customer customer) {
		//// key는 getId()을 집어넣고 value는 customer의 전체을 이용.
		customers.put(customer.getId(), customer);
	}

	public Customer findCustomer(String id) {
		if (id != null)
			return (customers.get(id.toLowerCase()));// 소문자로 바꿔서 get을 이용해 id를 구함
		else
			return null;
	}  

	public Customer login(String id, String password) {
		try {
			Customer customer = findCustomer(id);
			if (id != null && password != null && customer.getPassword().trim().equals(password))
                             //아이디 입력o, 비밀번호 입력o, 비밀번호가 사용자의 정보와 일치o
				return customer; //customer을 넘겨줌.
			else
				return null;   //아이디 입력x, 비밀번호 입력 x, 비밀번호가 사용자의 정보와 일치x
                                               //null을 넘겨줌.
		} catch (Exception e) {         
			e.printStackTrace();
			return null;
		}
	}
}
~~~~

