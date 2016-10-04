
## Servlet (controller)
#### Home.java
#### DoLogin.java
#### DoRegister.java

## beans (model)
#### Customer.java

## JSP (view)
#### error.jsp
#### loginFail.jsp
#### loginform.jsp
#### loginSuccess.jsp
#### registerform.jsp
#### registerSuccess.jsp

## service
#### CustomerService.java


***



- index.jsp에서의 action으로 Home.java에서 loginform.jsp 혹은 registerform.jsp로 이동한다.

- registerform에서 id(아이디), password(비밀번호), name(이름), gender(성별), email(이메일) 값을 DoRegister.java로 보낸다.

- DoRegister.java에서 각각의 값들을 변수에 저장(getParameter)하고 customer객체를 생성한다. 그리고 addCustomer 호출.
  (service.addCustomer(customer);)

- addCustomer에서 customer객체의 id값이 존재하지 않으면 customer를 리턴한다.

- addCustomer의 리턴값에 따라 Error.jsp와 RegisterSuccess.jsp로 이동한다.

- loginform.jsp에서는 입력받은 id(아이디), password(비밀번호)를 DoLogin.java에 보낸다.

- DoLogin.java에서 CustomerService로부터 객체를 받아오고 받은 id(아이디), password(비밀번호)로 service.login을 호출한다.

- service.login을 customer변수에 저장후 값이 존재하면 LoginSuccess.jsp(customer 객체 전달)로 이동, 값이 존재하지 않는다면 LoginFail.jsp(id객체 전달)로 이동한다. 
 