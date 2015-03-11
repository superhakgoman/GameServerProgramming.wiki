#Item 6: Use the `explicitly typed initializer idiom` when auto deduces undesired types.#

Item 5에서 본 바와 같이 `auto`를 사용한 선언에는 여러 이점이 있으나 때로는 의도와 맞지 않는 경우도 생긴다. 예를 들어 `Widget` 인스턴스를 받아서 `std::vector<bool>`을 리턴하는 함수가 있다고 하자.     

	std::vector<bool> features(const Widget& w);
	Widget w;
	...
	// is w high priority?
	bool highPriority = features(w)[5];
	...
	// process w in accord
	// with its priority
	processWidget(w, highPriority);

이 코드는 잘 작동한다. 그러나 `highPriority`의 타입을 `auto`로 정의하는 순간,

	// is w high priority?
	auto highPriority = features(w)[5];

상황이 달라진다. 컴파일은 그대로 가능하지만, 결과물이 어떻게 작동할지는 예측할 수 없다. 

	//undefined behavior
	processWidget(w, highPriority); 

`auto`를 사용한 결과, `highPriority`는 더 이상 bool타입 변수가 아니게 되었다. `std::vector<bool>`은 개념적으로 bool을 가지고 있을 뿐, 해당 `operator[]`가 실제로 반환하는 것은 `std::vector<bool>::reference` 형의 객체이다.

`std::vector<T>`의 `operator[]`는 원래대로라면 `T&`를 반환해야 하지만, C++에서는 비트에 대한 참조를 막고 있다. `bool&`을 리턴할 도리가 없으니, `std::vector<bool>`의 `operator[]`는 `bool&`처럼 작동하는 객체를 리턴한다. `std::vector<bool>::reference`의 내용물은 `bool`타입으로 implicit conversion 된다. (`bool&`이 아님에 유의)

따라서 위 코드를 실행하면 `features`가 임시로 `std::vector<bool>` 객체(temp라고 지칭)를 생성하여 반환하고, 이 임시 객체의 `operator[]`가 `std::vector<bool>::reference`를 리턴하는데, 여기에는 temp가 가지고 있는 데이터에 대한 포인터가 포함되어 있다.     
`highPriority`는 `std::vector<bool>::reference` 객체의 사본이므로 이 또한 temp에 대한 포인터를 가지고 있다. 최종적으로 temp는 사라지고, `highPriority`는 dangling pointer가 되어 `processWidget` 호출이 어떻게 동작할지 알 수 없게 하는 원인이 된다. 

`std::vector<bool>::reference`는 프록시 클래스(proxy class)의 한 예이다.  프록시 클래스는 다른 자료형의 동작방식을 모사하거나 확장하여 사용하기 위해 사용되는 클래스이다.

어떤 프록시 클래스는 사용자가 명확히 알 수 있는 형태로 제공된다

- `std::shared_ptr`
- `std::unigue_ptr`


또 어떤 프록시 클래스들은 잘 드러나지 않도록 설계되었다.

- `std::vector<bool>::reference`
- `std::bitset`
- `std::bitset::reference`

잘 드러나지 않는(invisible) 프록시 클래스들은 `auto`빨을 잘 받지 않는다. 이런 클래스들의 객체는 한 문장 이상의 범위에서 사용되지 않도록 설계되어 있고, 그 탓에 이 타입의 변수를 만드는 것이 라이브러리의 기본 디자인 방침에서 벗어나도록 하는 원인이 되곤 한다.


	auto someVar = expression of "invisible" proxy class type;

위와 같은 코드로 인한 문제를 회피하려면 다른 타입으로 추정하도록 강제해버리면 된다. 이 방법을 explicitly typed initializer idiom이라고 한다.

	auto highPriority = static_cast<bool>(features(w)[5]);

`auto`를 사용하되 `static_cast`로 `bool`자료형으로 형변환했다. 런타임 시에 `std::vector<bool>::operator[]`로부터 반환된 `std::vector<bool>::reference` 객체가 `bool`로 변환되면서 `features`로부터 반환된 `std::vector<bool>` 포인터가 제거된다. 