>프로그래머스 강좌 내용 https://programmers.co.kr/learn/courses/1

0.약속
---
명령어 끝엔 항상 ;(semicolon)  

1.변수 선언
---
정수 - int  
소수 - float (값 뒤에 **f**를 꼭 붙여준다)  
문자열 - string (큰 따옴표를 꼭 붙여준다)
```c#
int age = 32;             // =라는 기호는 32라는 값을 age라는 박스에 담는다걸 뜻함
float height = 176.5;
string name = "오영택";
```  
int, float vs string 변수 연산은 다르다.
```c#
1 + 1 = 2;
1.5 + 1.5 = 3.0;
"1" + "1" = "11"; //문자열 붙여버리기!

int a = 2;
a++;  //a값을 1 증가시킨다.
a--;  //a값을 1 감소시킨다.
```  
2.Script 만들기 ( Visual Studio 2017 사용 )
---
* class - 코드를 모아놓는 기본단위  
(MonoBehaviour - 유니티에서 class를 만들면 기본적으로 적어줘야하는 코드 정도로 생각)  
  
  - void Start () - 게임시작시 한번 실행  
  - void Update () - 매 프레임마다 실행  
    각각은 메소드라고 부름(Start Method, Update Method)  
    위 메소드는 유니티에서 직접 호출해주기 때문에 별도로 호출안해도 실행됨  
    But, 새로운 메소드는 작성자가 직접 호출해줘야한다. 
 
2-1.Script 적용
---
스크립트가 실행되기 위해서는 게임 오브젝트에 컴포넌트로 추가되어있어야 함..  
-> **프로젝트 뷰- 스크립트** 를 드래그해서 **하이에라키 뷰- 오브젝트** 에 적용