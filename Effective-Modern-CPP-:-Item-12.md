#Item 12 : 오버라이드한 함수에는 `override`라고 써라#

C++에서 오버라이딩을 하려면 아래 조건들을 만족해야 한다.

* 부모 클래스에서 오버라이딩될 함수를 `virtual`로 선언해야 함
* 부모와 자식 클래스에서 함수명이 같아야 함 (소멸자 빼고)
* 부모 클래스의 함수와 자식 클래스 함수의 
	* 매개변수 자료형이 같아야 함
	* `const` 사용 여부가 같아야 함
	* 반환값의 자료형과 예외 명세가 호환되어야 함
* C++ 11이라면 reference qualifier도 같아야 함
	* reference qualifier : 멤버 함수로 하여금 lvalue나 rvalue중 하나만 사용 가능하도록 제한
	* `void doWork() &`과 `void doWork() &&`은 다르다

---

오버라이딩은 작은 실수가 큰 차이를 만든다. 오버라이딩이 제대로 안 되었어도 코드는 컴파일되어 돌아갈 수 있지만, 그렇기 때문에 컴파일러가 문제를 잡아줄 것을 기대할 수도 없다.     
아래 코드는 문법상 오류도 없고 잘 돌아갈 것처럼 생겼지만 실제로는 하나도 오버라이딩된 함수가 없다.

	class Base
	{
		public:
		virtual void mf1() const;
	    virtual void mf2(int x);
	    virtual void mf3() &;
	    void mf4() const; 
	};

	class Derived: public Base 
	{
		public:
	    virtual void mf1();
	    virtual void mf2(unsigned int x);
		virtual void mf3() &&;
		void mf4() const;
	};

* `mf1` : 부모 클래스에서는 `const`인데 자식 클래스에서는 아님
* `mf2` : 부모 클래스에서는 매개변수가 `int`, 자식 클래스에서는 `unsigned int`
* `mf3` : 부모 클래스에서는 `lvalue-qualified`, 자식 클래스에서는 `rvalue-qualified`
* `mf4` : 부모 클래스에서 `virtual` 선언 안 함

C++11부터 자식 클래스의 함수가 부모 클래스의 그것을 오버라이딩하고 있음을 명확히 하는 방법이 생겼다. `override` 선언하면 된다. 그러면 컴파일러가 모든 오버라이딩 관련 문제에 대해 걸고 넘어지게 되므로 위의 예시처럼 의도와는 다른 코드가 그대로 컴파일되는 사태를 막을 수 있다.


---

멤버 함수의 reference qualifier를 잘 사용해서 lvalue와 rvalue에 대해 적절한 대응을 할 수 있게 해야 한다.

	class Widget
	{
		public:
			using DataType = std::vector<double>;

			DataType& data(){ return values;}

		private:
			DataType values;	
	};

위와 같은 클래스가 있을 때, Widget::data의 반환값의 자료형은 lvalue의 참조자이다(`std::vector<double>&`). 

	Widget w;
	auto vals1 = w.data();

따라서 `vals1`는 `w.values`의 복사본이 된다 (copy constructed)

그런데 위 코드에서 `Widget` 객체를 생성하는 팩토리 함수를 만들었다고 치자. 

	Widget makeWidget();
	auto vals2 = makeWidget().data();

`makeWidget` 함수에서 반환되어 나온 `Widget` 객체로부터 변수를 초기화하려고 하면, lvalue 참조자인 `Widget::data`를 임시 객체인(즉 rvalue인) `Widget`객체로부터 받아오려고 하게 된다. rvalue니까 `move`하면 될 텐데... data가 lvalue라서 안 됨... 복사됨... 고통...

그러니까 rvalue 객체로부터 `data` 함수를 실행하면 rvalue를 반환하도록 해야 한다.

	DataType& data() & { return values; }
	DataType data() && { return std::move(values); } 

	auto vals1 = w.data(); // lvalue 리턴, copy 생성
	auto vals2 = makeWidget().data(); // ravlue 리턴, move 생성
