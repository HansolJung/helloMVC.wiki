**기능설명 -**

**Home.java -**

index.jsp를 사용하면서 login을 할 것인지, register를 할 것인지 유저에게 선택지를 준다.
go to login page를 클릭하면 loginForm.jsp 페이지를 띄우고 거기서 DoLogin.java를 수행한다.
go to register page를 클릭하면 registerForm.jsp 페이지를 띄우고 거기서 DoRegister.java를 수행한다.

**DoLogin.java -**

로그인 관련 파일이다.
CustomerService.java를 이용해서 로그인 성공 여부를 판단한다.
만약 만들어져 있지 않은 id로 로그인을 시도하거나 비밀번호가 틀리면 loginFall.jsp 페이지를 띄운다.
로그인을 옳바르게 시도하면 loginSuccess.jsp 페이지를 띄운다.

**DoRegister.java -**

회원가입 관련 파일이다.
여기서 Customer 객체, 즉 회원을 만들게 된다.
다만 만들때 싱글턴 기법을 사용해서 CustomerService 인스턴스가 오직 하나만 존재하도록 한다.

**Customer.java -**

회원 관련 파일이다.
회원 정보를 담고있다.

**CustomerService.java -**

회원을 찾거나 로그인 성공여부를 확인하는 등 회원 관련 여러 기능들을 수행하는 파일이다.
싱글턴 기법으로 단 하나만 생성되도록 되어있다.





### 후기: 
처음 만들어보는 웹페이지라서 신기하고 또 어렵기도 했다. 
웹페이지를 오밀조밀하게 만드는 과정이 굉장히 재밌다고 느꼈다. 
또한 github 시스템이 정말 유용하고 신기하다고 느꼈다.

