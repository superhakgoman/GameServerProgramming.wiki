#Chapter 2 : auto#

`auto`는 매우 편하지만 안타깝게도 자료형 추정 결과가 틀릴 때가 있다. 그럴 때 어떻게 `auto`가 옳게 작동할 수 있도록 유도할 수 있는지 알아둬야 한다. 전부 수동으로 선언하는 건 가능한 한 안 하는 게 좋으니까...


#Item 5 : Prefer `auto` to explicit type declarations.#

지역 변수를 선언해 보자.

	template<typename It>
	void dwim(It b, It e)
	{
		while (b != e) {
			typename std::iterator_traits<It>::value_type
			currValue = *b;
			...
		}
	}

iterator가 접근하는 값의 자료형을 표시하려고 `typename std::iterator_traits<It>::value_type`.... 으아아아

	template<typename It>
	void dwim(It b, It e)
	{
		while (b != e) {
			auto currValue = *b; ...
		} 
	}

auto가 최고존엄이라는 사실을 잘 알 수 있다.


주의 : auto로 선언되는 변수들은 초기화 작업을 통해서 자료형이 추정되므로 반드시 초기화해야 한다. 

	int  x; // 초기화 안 되었을 가능성 있음
	auto y; // 에러뜸
	auto z = 0; // 훌륭



---
/*람다식 관련 내용 */

---

`auto`의 위엄은 아래와 같은 상황에서도 찾아볼 수 있다.

	std::vector<int> v;
	...
	unsigned sz = v.size();
`v.size()`의 반환값의 정확한 자료형은 `std::vector<int>::size_type`이지만 이를 아는 개발자는 많지 않다. `std::vector<int>::size_type`는 부호 없는 정수형 (unsigned integral)으로 규정되어 있기 때문에, 많은 개발자들은 그냥 `unsigned`로 쓰면 충분할 거라고 생각하고 위와 같은 코드를 작성한다.     

그러나 32비트 윈도우즈에서는 `unsigned`와 `std::vector<int>::size_type`가 같은 크기지만, 64비트 윈도우즈에서는 `unsigned`가 그대로 32비트인 반면 `std::vector<int>::size_type`는 64비트다. 따라서 위의 코드는 32비트 환경과 64비트 환경에서 동작이 달라질 수 있는 코드라는 뜻이고, 애플리케이션을 64비트로 포팅할 때 이런 이슈를 해결하느라 시간을 더 써야 한다는 것이다.    

하지만 `auto`가 출동하면 어떨까?

	auto sz = v.size();
`sz`의 자료형이 `std::vector<int>::size_type`으로 지정되면서 문제가 해결된다. 

---

	std::unordered_map<std::string, int> m;
	...
	for (const std::pair<std::string, int>& p : m){
		...    // do something with p
    }

`std::unordered_map`의 key 부분의 자료형은 const로 선언되어 있다. 따라서 위 코드에서 `std::pair`의 자료형은 `std::pair<std::string, int>`가 아니라 `std::pair<const std::string, int>`이다.    

하지만 위 코드에서 p의 자료형이 올바르게 선언되지 않았기 때문에, 컴파일러는 `std::pair<const std::string, int>` 객체를 매번 `std::pair<std::string, int>` 객체로 변환하려고 시도한다. 임시 객체를 만들어서 값을 참조하는 식으로 해결은 하지만, 이 때문에 반복주기마다 임시 객체를 생성하고 파괴하는 작업이 추가된다.     

이런 의도치 않았던 고통은 `auto`해버릴 수 있다.

	for (const auto& p : m) {
		...    // as before
	}

----
`auto`는 매우 짱이지만 완벽하지는 않다. Item 2와 Item 6 참조.
