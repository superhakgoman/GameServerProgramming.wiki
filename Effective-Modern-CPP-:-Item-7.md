#CHAPTER 3 : Moving to Modern C++#

C++ 11과 C++ 14에는 아래와 같은 특징적인 요소들이 있다.

* `auto`
* 스마트 포인터
* `move` 기호
* 람다
* 동시실행 (concurrency)

다들 매우 중요해서 한 챕터씩 할애했다. Modern C++을 효과적으로 사용하는 프로그래머가 되려면 이 요소들을 완전히 익혀야 하며, 다른 자잘한 요소들에 대한 이해도 필요하다. 이 자잘한 요소들이 C++ 98로부터 Modern C++으로 옮겨 오는 여정 중에 떠오를 각각의 의문에 대한 답을 제시해 줄 것이다. 

* 언제 객체 생성 시 소괄호('()') 대신 중괄호('{}')를 사용해야 하는가?
* 왜 익명 선언(alias declaration)이 `typedef`보다 나은가?
* `constexpr`은 `const`와 무엇이 다른가?
* `const` 멤버 함수와 thread safety의 관계는 무엇인가?

이번 챕터에서 각각에 대해 알아볼 것이다.

#Item 7: Distinguish between () and {} when creating objects.#

관점에 따라 다르겠지만 C++11에서의 객체 초기화 문법은 가짓수가 너무 많아서 고르기 어려운 상황(an embarrassment of riches)이거나 완전히 엉망진창인 것으로 받아들여질 수 있다.

	int x(0)     // 초기화 값이 소괄호 안에 있음
	int y = 0;   // 초기화 값을 = 로 대입시킴
	int z{ 0 };  // 초기화 값이 중괄호 안에 있음
많은 경우에 등호와 중괄호를 병행해서 사용할 수도 있다.

	int z = { 0 };

C++에서는 보통 중괄호만 쓰는 것과 등호를 함께 쓰는 것을 같게 처리한다.


----

C++ 초심자들은 등호를 사용해서 초기화를 하는 방식을 대입(assignment)과 헛갈리는 경우가 많다. `int`같은 built-in type에 대해서는 크게 차이가 없지만, 유저 정의 타입에 대해서는 초기화(initialization)를 대입 연산(assignment)과 구분하는 것이 매우 중요하다. 각각의 경우에 서로 다른 함수 호출이 복합적으로 작용하기 때문이다.

	Widget w1;       // 기본 생성자 호출
	Widget w2 = w1;  // 대입이 아니라 copy constructor을 호출함
	w1 = w2;         // 대입 연산을 실시하여 copy operator= 를 호출함


----

중괄호를 사용한 초기화를 이용하면 이전에 불가능했던 식의 작성이 가능하다. 이를 통해 컨테이너의 내부 요소를 쉽게 초기화할 수 있다.
	
	std::vector<int> v{ 1, 3, 5 };  // v는 1, 3, 5를 가진 벡터

중괄호는 정적이지 않은 (non-static) 멤버의 초기 값을 지정하는 데 사용할 수 있다. C++ 11에서부터 추가된 이 기능은 등호를 사용한 초기화로도 갈음할 수 있으나, 괄호로는 사용할 수 없다.

	class Widget {
	...
		
	private:
		int x{ 0 };    // x의 초기값은 0
		int y = 0;     // y의 초기값도 0
		int z(0);      // 이건 에러
	};

`std::atomic`(Item 40 참조)과 같이 복사 불가능한 객체는 소괄호나 중괄호를 사용해 초기화할 수 있으나 등호를 사용하는 것은 불가능하다.

	std::atomic<int>ai1{ 0 };   // 됨
	std::atomic<int> ai2(0);    // 됨
	std::atomic<int> ai3 = 0;   // 에러


-----

중괄호를 사용한 초기화에는 built-in type 간의 narrowing conversion을 막는 기능이 새로 추가되어 있다. 만약 중괄호 초기화 식 내부의 표현식의 결과가 초기화되는 객체의 자료형으로 표현될 수 없는 값이라면 이 코드는 컴파일되지 않는다.

	double x, y, z;
	...
	int sum1{ x + y + z };    //double들의 합은 int로 표현될 수 없을 수 있으므로 에러

소괄호를 사용해서 초기화하거나 등호를 쓰면 이에 대해 검사하지 않는다(많은 legacy code들이 이미 이렇게 작성되었기 때문).
	
	int sum2(x + y+ z);    // 연산 결과는 int형으로 형변환된다
	int sum3 = x + y + z;  // 상동

중괄호를 사용한 초기화를 통해, 개발자가 인자 없이 객체 초기화를 하고 싶었지만 의도와 달리 함수를 선언하는 사태를 막을 수 있다. 

	Widget w1(10);  // Widget 생성자에 인수 10을 넘겨서 객체 생성
	Widget w2();    // Widget 타입의 객체를 생성하고 싶었으나 이렇게 하면 Widget 타입의 반환값을 가지는 w2라는 이름의 함수가 선언된다.....
	Widget w3{};    // 함수는 중괄호로 선언할 수 없기 때문에 위와 같은 문제를 발생시키지 않고 Widget 생성자를 인자 없이 호출할 수 있다.

----

생성자 호출 시에는 std::initializer_list 매개변수들이 사용되지 않는 한 소괄호든 중괄호든 같은 작용을 한다.

	class Widget{
		public:
			// 생성자들이 std::initializer_list 매개변수들을 선언하지 않음
			Widget(int i, bool b);
			Widget(int i, double d);
			...
	};

	Widget w1(10, true); // 첫번째 생성자 호출
	Widget w2{10, true}; // 상동
	Widget w3(10, 5.0);  // 두번째 생성자 호출
	Widget w4{10, 5.0};  // 상동
	
그러나 하나 이상의 생성자가 `std::initializer_list` 타입의 매개변수를 선언하면, 중괄호를 사용한 초기화 호출은 이 생성자로의 오버로드로 해석하는 쪽으로 사용된다. 
중괄호를 사용한 초기화를 시도했을 때, 해당 초기화 식이 `std::initializer_list` 타입의 매개변수를 사용하는 생성자로 해석될 여지가 있다면 컴파일러는 그 생성자를 사용한다.

	class Widget{
		public:
			// std::initializer_list 매개변수를 사용하는 생성자를 추가
			Widget(int i, bool b);
			Widget(int i, double d);
			Widget(std::initializer_list<long double> il);
			...
	};

	Widget w1(10, true); // 첫번째 생성자 호출 (앞의 예시와 동일)
	Widget w2{10, true}; // 이제 std::initializer_list가 사용되는 생성자를 호출하며, 10과 true는 long double으로 형변환됨
	Widget w3(10, 5.0);  // 두번째 생성자 호출 (앞의 예시와 동일)
	Widget w4{10, 5.0};  // std::initializer_list가 사용되는 생성자 호출. 10과 5.0이 long double로 형변환됨

심지어 `copy`나 `move`구문도 `std::initializer_list` 생성자에 의해 동작하지 않게 될 수 있다.

	class Widget{
		public:
			Widget(int i, bool b);
			Widget(int i, double d);
			Widget(std::initializer_list<long double> il);
			// convert to float
			operator float() const; 
			...
	};

	Widget w5(w4);  // copy constructor 호출
	Widget w6{w4};  // std::initializer_list constructor 호출 (w4가 float으로 형변환, 다시 long double로 형변환)
	Widget w7(std::move(w4)); // move constructor 호출
	Widget w8(std::move(w4)); // std::initializer_list constructor 호출 (w6과 같음)


컴파일러가 중괄호 초기화에 대해 가지는 편향성은 매우 뚜렷해서, 심지어 `std::initializer_list`가 사용될 수 없는 경우에도 이를 유지하려고 한다.

	class Widget{
		public:
			Widget(int i, bool b);
			Widget(int i, double d);
			// 매개변수 자료형이 bool로 변경됨
			Widget(std::initializer_list<bool> il);
			...
	};

	Widget w{10, 5.0} // 두 번째 생성자가 호출되는 것이 아니라 그대로 컴파일에러가 뜬다
컴파일러는 위의 두 생성자를 무시하고(심지어 두 번째 생성자는 두 인자의 자료형이 완전히 일치하는데도 그렇다) `std::initializer_list<bool>`을 받는 생성자를 호출하려고 한다. 
이 생성자를 호출하기 위해서는 인자로 주어진 `int(10)`과 `double(5.0)`을 `bool`로 형변환해야 하고, 이 둘 다 narrowing conversion이 되어야 하는데(`bool`로 어느 쪽 값도 정확히 표시할 수 없기 때문), 중괄호 초기화 시에 narrowing conversion은 동작하지 않기 때문에 이 호출은 유효하지 않고, 컴파일되지 않는 것이다. 


---

빈 중괄호는 인자가 없는 기본 초기화를 의미하며, 빈 `std::initializer_list`를 의미하는 것이 아니다!

	class Widget{
		public:
			Widget(int i, bool b);

			Widget(std::initializer_list<int> il);
			...
	};
	
	Widget w1;     // default constructor 호출
	Widget w2{};   // 상동
	Widget w3();   // 이건 함수 선언이다!
	Widget w4({}); // 인자로 빈 중괄호를 넘겨서 빈 리스트를 사용하는 std::initializer_list 생성자를 호출한다
	Widget w5{{}}; // 상동


`std::vector`는 컨테이너의 크기와 각 원소들의 값을 지정하는 생성자와 컨테이너 내용을 표시하는 `std::initializer_list`를 인자로 받는 생성자를 동시에 갖고 있다. 

	std::vector<int> v1(10, 20);  // 원소 10개를 가진 std::vector를 생성하며 모든 원소는 20이라는 값을 가짐
	
	std::vector<int> v2{10, 20};  // std::initializer_list 생성자를 호출, 10과 20을 원소로 가진 std::vector 인스턴스를 생성

-----



