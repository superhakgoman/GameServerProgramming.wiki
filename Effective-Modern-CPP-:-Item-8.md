#Item 8 : Prefer `nullptr` to 0 and `NULL`.#

* 0은 `int`고 포인터가 아니다.
* 만약 포인터가 사용되어야 할 곳에 0이 들어가 있다면 C++이 그것을 Null 포인터로 해석할 것이지만, 이건 차선책일 뿐이다.
* 비슷한 사례로, NULL은 정수 자료형이 들어갈 자리에 쓸 수 있다. (long이라든가)
* 중요한 건 NULL의 정확한 타입이 무엇이냐가 아니라 0이나 NULL이나 둘 다 포인터 타입이 아니라는 것이다.

C++ 98에서는 오버로드된 함수에 0이나 NULL을 넘겨도 포인터 타입을 사용하는 함수는 호출되지 않는다.

	// 세 가지로 오버로드된 함수 f
	void f(int);
	void f(bool);
	void f(void*);
	
	f(0);     // f(int)가 호출됨. f(void*)가 아님.
	
	f(NULL);  // 컴파일되지 않을 수 있으나 일반적으로 f(int) 호출. 절대 f(void*)가 호출되지 않는다

`nullptr`의 장점은 그것이 정수 타입이 아니라는 것이다. 사실 `nullptr`은 포인터 타입도 아니지만, 그냥 모든 타입에 대한 포인터라고 생각하면 된다.
`nullptr`의 실제 자료형은 `std::nullptr_t`이며, `std::nullptr_t`는 `nullptr` 타입이 되도록 순환정의되어 있다.
`std::nullptr_t`타입이 모든 포인터 타입으로 묵시적 변환되기 때문에 `nullptr`은 모든 타입에 대한 포인터로 사용 가능하다.
위의 예제에서 함수 f를 `nullptr`로 호출하면 void* 오버로드가 호출된다.
	
	f(nullptr)   // f(void*) 호출

---

0이나 `NULL`대신 `nullptr`을 쓰면 더 깔끔한 코드를 만드는 데 도움이 된다. (특히 `auto`로 선언된 변수가 있는 경우)

	auto result = findRecord(/*args*/);
	if(result == 0){
		...
	}
만약 findRecord가 어떤 값을 반환하는지 모르거나 알아내기 힘들다면, `result`가 포인터 타입인지 정수형 타입인지 명확하지 않을 것이다. 
그러나 아래와 같이 0 대신 `nullptr`을 사용한다면?

	auto result = findRecord(/*args*/);
	if(result == nullptr){
		...
	}
`result`가 포인터 타입이리라는 것을 명확히 알 수 있다.

---

`nullptr`은 템플릿 사용시에 더욱 빛을 발한다. 적절한 뮤텍스가 잠겨 있는 동안에만 호출할 수 있어야 하는 함수들이 있다고 가정하자. 각 함수는 서로 다른 종류의 포인터를 매개변수로 가진다.

	int    f1(std::shared_ptr<Widget> spw); 
	double f2(std::unique_ptr<Widget> upw); 
	bool   f3(Widget* pw);   
이것들을 null 포인터를 넘겨서 호출하려면 아래와 같이 될 것이다.

	std::mutex f1m, f2m, f3m;
	using MuxGuard = std::lock_guard<std::mutex>;
	... 
	{
		MuxGuard g(f1m); 
		auto result = f1(0);
	} 
	... 
	{
		MuxGuard g(f2m);
		auto result = f2(NULL);
	} 
	... 
	{
		MuxGuard g(f3m); 
		auto result = f3(nullptr); 
	} 
앞의 두 호출에서 `nullptr`을 쓰지 않은 것이 좀 구리지만 아무튼 코드는 돌아간다. 하지만 뮤텍스 락 걸기, 함수 호출, 뮤텍스 락 풀기를 반복해야 하는 형태의 코드가 된 것은 매우 구리다.
템플릿이란 건 이런 중복 코드를 줄이기 위해 만들어진 것이다.위의 코드를 템플릿을 사용해 정리해 보자.

	template<typename FuncType,
            typename MuxType,
            typename PtrType>
    auto lockAndCall(FuncType func, 
				     MuxType& mutex, 
				     PtrType ptr) -> decltype(func(ptr))
	{
		MuxGuard g(mutex);
		return func(ptr);
	}

또한 Item 3에서, C++14에서는 반환값의 자료형은 decltype(auto)로 간단히 표현할 수 있다고 했다.

	template<typename FuncType,
            typename MuxType,
            typename PtrType>
    decltype(auto) lockAndCall(FuncType func, 
							   MuxType& mutex, 
							   PtrType ptr)
	{
		MuxGuard g(mutex);
		return func(ptr);
	}
어느 쪽이든 lockAndCall 템플릿을 사용할 때는 아래와 같이 사용하면 된다.

	auto result = lockAndCall(f3, f3m, nullptr); //ptr에 0이나 NULL을 입력하면 에러
