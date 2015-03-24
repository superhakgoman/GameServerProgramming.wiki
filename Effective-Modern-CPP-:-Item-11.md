#Item 11 : `private`로 감출 거 없이 그냥 함수 지우면 됨#

* 다른 개발자한테 코드를 제공해야 한다
* 어떤 함수를 쓰지 못하게 하고 싶다
-> 함수 선언 안 하면 됨

* 근데 C++에서 자동으로 선언하는 함수들이 있다
	* `special member function`
	* Item 17로 가세요
	* 일단은 복사 생성자와 복사 대입 생성자만 
* 이런 함수들을 쓰지 못하게 하고 싶다    
-> `private` 선언하고 정의는 작성 안 함
	* `private`이니까 다른 데서 호출 못 함 (컴파일 에러)
	* 정의가 안 되어 있으니까 접근 가능한 데서 호출해도 링크 에러 뜸

* C++ 11에서는 `= delete`로 해당 함수들을 `deleted function`으로 표기해둘 수 있다
	* 삭제된 함수는 어떻게든 사용이 안 되므로, 접근 제어자 상 접근이 허용된 곳에서 호출해도 컴파일 에러가 뜬다. 
	* 링크 에러로 처리하면 링크 때까지 진단이 안 되니까 컴파일 에러가 뜨게 하면 결과적으로 검출이 빨라지는 것
	* 삭제된 함수를 `private`로 해두면 컴파일러에 따라 접근 제어에 관한 컴파일 에러만 뜨고 지나갈 수 있으므로 `public`으로 해두는게 좋다

* `deleted function`을 이용하면 원하지 않는 함수 오버로딩을 막을 수 있다
	* `bool isLucky(int num);` 이라는 함수에 `int`형 인자만 사용하고 싶은 상황이라고 하자
	* 헌데 C++에서는 (C에서부터 내려온 습관대로) `isLuckty(true)`, `isLucky(3.4)`, `isLucky('a')` 같은 호출들이 다 동작한다...    
		-> `bool isLucky(bool) = delete`    
		-> `bool isLucky(double) = delete`    
		-> `bool isLucky(char) = delete`    
	* 이제 `bool`, `double(float)`, `char` 형의 인자를 사용해 `isLucky`를 호출하면 전부 에러 처리된다
	* 템플릿에도 적용 가능

