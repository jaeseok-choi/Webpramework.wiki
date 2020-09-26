
# Servlet과 JSP를 이용한 웹 애플리케이션(MVC Architecture)

 로그인 기능만 가진 애플리케이션에 회원가입 기능 추가하기

## 추가한 내용
 * registerForm = form태그를 통해서 회원가입 페이지의 구조를 생성, register 버튼을 누를 시에 DoRegister 서블릿을 이용하여 정보 전달 

 
 * DoRegister = registerForm에서 입력받은 내용을 Customer 객체 생성 후 CustomerService에 저장하여 /view/registerSuccess.jsp로 전달  


 * RegisterSuccess = DoRegister에서 전달받은 내용을 나타냄  



