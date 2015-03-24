#Item 10 : `enum`은 유효범위가 있는 편이 좋다#

중괄호 안에 뭘 선언한다는 건 그 유효범위 안에서만 사용 가능하게 제한한다는 뜻이다... 만 C++ 98에서의 `enum`은 그렇지 않다. 

	enum Color {black, white, red};

	auto white = false;

`white`가 이미 `enum`에서 선언되어 있기 때문에 이 코드는 동작하지 않는다. (`white`가 사용 가능한 유효범위가 `enum` 바깥까지 포함)

C++ 11부터는 `enum`에 유효범위를 적용 가능하다.

	enum class Color {black, white, red};

	auto white = false;

`enum class`를 사용하면 `enum` 원소들의 유효범위가 한정된다.

	Color c = Color::white;
	auto c = Color::white;

위와 같이 사용할 수 있다.

---

`enum class`는 유효범위 제한 효과뿐 아니라 자료형을 확실하게 정의할 수 있다는 장점도 갖고 있다. 유효범위 없는 기존 `enum`은 정수형으로 취급되었는데, 이 탓에 다음과 같은 상황이 발생할 수 있었다.

	enum Color { black, white, red };
	std::vector<std::size_t> primeFactors(std::size_t x);

	Color c = red;

	if (c < 14.5) {
		auto factors = primeFactors(c);
	}

c는 `Color` 에 속한 원소를 값으로 가진 변수이나, 내부적으로 정수형으로 취급되기 때문에 위와 같은 코드가 실제 작동하기까지 한다. 그러나 `enum class`를 사용하면 이를 방지할 수 있다.

	enum class Color { black, white, red };	
	Color c = Color::red;

이후 c는 `Color` 타입으로 고정되기 때문에 위와 같은 코드를 작성하면 자료형이 맞지 않아 에러가 발생하게 된다. 

만약 `enum class`로 선언했는데 다른 자료형으로 사용할 필요가 생긴다면 그냥 캐스팅하면 된다.

---

`enum class`를 쓰면 기존 `enum`과 달리 forward declaration(정의 없이 선언만 앞에 해두는 것)이 가능하다고 생각할 수 있는데, 사실 C++ 11에서 기존 `enum`도 그렇게 할 수 있다. C++ 98에서 `enum` 선언만 하는 것이 불가능하고 `enum` 정의만이 지원되는 이유는 underlying type(`enum`의 원소들을 실제로 저장할 때 쓰는 자료형)을 컴파일러가 미리 지정해야 하기 때문(최대한 작은 크기의 자료형을 선택하려고 함)이므로, 

	enum Color: std::uint8_t;

이런 식으로 `enum` 원소들의 underlying type을 미리 지정해주면 forward declaration이 가능하다.

	enum class fruits:char;

와 같이 `enum class`에서도 사용 가능하다.

이렇게 forward declaration이 가능하게 해 두면, `enum` 안에 원소가 하나 추가되는 바람에 프로그램을 재컴파일해야 하는 고통을 예방할 수 있다. 