#Item 9 : Prefer alias declarations to typedefs.#

STL 컨테이너는 짱짱맨이다. Item 18을 보고 나면 `std::unique_ptr`이 짱짱맨이라는 사실에 동의하게 될 것이다. 그러나 우리 중 아무도 `std::unique_ptr<std::unor dered_map<std::string, std::string>>` 같은 자료형을 여러 번 적어 내려가고 싶지는 않을 것이다. 손목 터널 증후군 생긴다...

그런 의학적 비극을 피하기 위해 `typedef`를 쓰자.
	
	typedef
     std::unique_ptr<std::unordered_map<std::string, std::string>>
     UPtrMapSS;

그러나 `typedef`는 너-무 C++ 98식이다. C++ 11에서도 굴러는 가지만, C++ 11부터는 _익명 선언_이란 게 있다.

	using UPtrMapSS = std::unique_ptr<std::unordered_map<std::string, std::string>>;

`typedef`와 익명 선언이 완전히 똑같은 일을 한다면 왜 한 쪽을 다른 것보다 권장하는지 의문스러울 것이다. 
일단 많은 사람들이 함수 포인터 들어간 자료형 가지고 고민하는 것보다 익명 선언을 쓰는 걸 더 쉽게 이해한다.
	
	//FP는 함수 포인터. int와 const::string&를 매개변수로 받고 반환값은 없음
	
	typedef void(*FP)(int, const std::string&); // typedef

	using FP = void(*)(int, const std::string&);	 // 익명 선언

물론 둘 다 별로 안 쉽고 함수 포인터 타입을 이해하느라 시간이 더 나갈 수도 있다. 그래서 이게 익명 선언이 `typedef`보다 나은 결정적 이유는 아니다.    

하지만 템플릿이 출동하면 어떨까?    

익명 선언은 템플릿화가 가능하다(익명 템플릿이라고 부른다). 하지만 `typedef`로는 그게 불가능하다. 덕분에 C++ 11 프로그래머들은 C++ 98에서 `struct` 써 가면서 복잡하게 `typedef`로 작업해야 했던 것을 쉽게쉽게 할 수 있게 되었다. 예를 들어 MyAlloc이라는 사용자 정의 할당 구문이 포함된 링크드 리스트를 가리키는 표현식을 정의한다고 하자. 익명 선언을 사용하면 금방 끝난다.

	template<typename T>
	using MyAllocList = std::list<T, MyAlloc<T>>;
	MyAllocList<Widget> lw;

반면에 `typedef`를 쓰면 삽질할 양이 폭증한다.

	template<typename T>
	struct MyAllocList{
		typedef std::list<T, MyAlloc<T>> type;
	};
	MyAllocList<Widget>::type lw;
고통...    
게다가 템플릿 안에서 `typedef`를 사용해서 템플릿 매개변수 타입의 객체를 들고 있는 링크드 리스트를 만들 수 있게 하려면 `typename`을 사용해서 `typedef`의 이름을 앞서 정의해줘야 한다.

	template<typename T>
	class Widget{
	private:
		typename MyAllocList<T>::type list;
	};
	
여기서 `MyAllocList<T>::type`은 템플릿 파라미터(T)의 타입을 따라간다. `MyAllocList<T>::type`은 종속 타입이며, C++의 관습상 종속 타입의 이름은 `typename`보다 선행해야 한다.
하지만 `MyAllocList`가 익명 템플릿으로 정의되었다면 `typename` 그런거 다 필요없고 `::type`같은 거추장스러운 것도 없어도 된다.

	template<typename T>
	using MyAllocList = std::list<T, MyAllocList<T>>;

	template<typename T>
	class Widget{
	private:
		MyAllocList<T> list;
	};


		
	
