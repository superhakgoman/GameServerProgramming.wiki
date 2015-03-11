#Item 4 : Know how to view deduced types

소프트웨어 개발 과정 중 어느 시점에 자료형 추정의 결과를 확인하고 싶은지에 따라 어떤 도구를 사용하는게 적절한지가 달라진다. 아래와 같은 세 가지 경우에 대해 살펴볼 것이다.

 - 코드 작성 중
 - 컴파일 도중
 - 런타임 

##IDE Editors##
코드 에디터에서 변수, 파라미터, 함수 등의 프로그램 요소들 위에 마우스 커서를 올려둔다거나(hover) 하는 액션을 통해 그 요소의 자료형을 보여주는 경우가 많다. 
	
	const int theAnswer = 42;
	
	auto x = theAnswer;
	auto y = &theAnswer;

그럼 아마 IDE에서는 x는 int고 y는 const int라고 알려 줄 것이다.
이 방법을 쓰려면 코드가 IDE에 내장된 C++ 컴파일러가 분석해낼 수 있을 만큼 컴파일 가능한 상태여야 한다.

이런 방법은 `int` 같은 간단한 자료형인 경우에는 괜찮지만, 복잡한 자료형이 사용될 때는 크게 도움이 안 될 수도 있다.


##Compiler Diagnostics##

의도적으로 컴파일 에러를 일으켜 컴파일러가 추정한 자료형을 알아낼 수도 있다. 에러가 일어난 부분의 자료형을 에러 메시지로 받아 보는 것이다.

앞의 코드를 사용하되 정의되지 않은 클래스 템플릿을 선언하자.

	template<typename T>
	class TD;

템플릿 클래스의 생성자가 정의되지 않았기 때문에 이 템플릿의 인스턴스를 생성하려고 하면 에러 메시지가 출력될 것이다. x와 y의 타입을 확인하려면, 각각의 타입으로 TD 인스턴스를 생성하려고 하면 된다.

	TD<decltype(x)> xType;
	TD<decltype(y)> yType;

다음과 같은 에러 메시지가 출력될 것이다.

	error: aggregate 'TD<int> xType' has incomplete type and cannot be defined
	error: aggregate 'TD<const int *> yType' has incomplete type and cannot be defined

컴파일러가 다르면 정보를 다른 형식으로 보여줄 수도 있다.

	error: 'xType' uses undefined class 'TD<int>'
	error: 'yType' uses undefined class 'TD<const int *>'


##Runtime Output##

`printf` 를 사용하여 자료형 정보를 표시하는 방법(별로 권장하진 않는다) 은 비록 런타임 전에는 효과가 없지만, 결과물에 대한 완전한 제어가 가능하다. 관건은 원하는 대상의 자료형을 출력하기 좋게 문자 표현으로 나타낼 수 있느냐 하는 것이다.

	std::cout << typeid(x).name() << '\n'; 
	std::cout << typeid(y).name() << '\n';

위와 같이 x와 y의 자료형을 표시할 수 있다. 
이는 x나 y 같은 객체에 대해 `typeid`를 사용하면 `std::type_info` 객체가 호출되고, 이 객체에 name이라는 멤버 함수가 존재하기 때문에 사용할 수 있는 방법이다.

그러나 이렇게 `std::type_info_name`을 사용하는 방법은 신뢰성이 낮다. 대상 자료형이 템플릿 함수를 by-value-parameter로서 거쳐온 결과라는 전제 하에 작동하기 때문이다.
Item 1에서 다룬 바와 같이 템플릿 함수의 인자로서 참조 자료형이 사용된 경우엔 자료형 추정 과정에서 참조 부분을 무시하며, const 또는 vloatile이 사용된 경우 역시 해당 옵션들을 무시한다.
같은 이유로 IDE에서 보여주는 자료형 정보도 신뢰성이 낮다. 

맘 편하게 확인하고 싶으면 [Boost TypeIndex 라이브러리](http://www.boost.org)나 씁시다. 
