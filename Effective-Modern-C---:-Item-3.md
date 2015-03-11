#Item 3 : Understand decltype

템플릿이나 auto에서의 경우(item 1, 2 참조)와 달리, decltype은 사용된 변수나 표현식의 자료형을 그대로 돌려준다. (typocally parrots back)

    //decltype(i) is const int
    const int i = 0; 
    
    //decltype(w) is const Widget&
    //decltype(f) is bool(const Widget&)
    bool f(const Widget& w) 
    
    //decltype(Point::x) is int
    //decltype(Point::y) is int
    struct Point{
        int x, y;
    }
    
    //decltype(w) is Widget
    Widget w;
    
    //decltype(f(w)) is bool
    if (f(w)) {...}
    
    //simplified std::vector
    template<typename T>
    class vector{
	    public : 
		    ...
		    T& operator[] (std::size_t index);
		    ...
    };
    
    //decltype(v) is vector<int>
    vector<int> v;
    ...
    //decltype(v[0]) is int&
    if (v[0] == 0) {...}
    
    

----
operator[] on a container of objects of type T typically returns a T&, but not always.
e.g.)  `std::vector<bool>` returns brand new object insteads of bool& (for this, go to Item6).

>The type returned by a container's **operator[]** depends on the container.

---
####decltype to compute the return type ####

    template<typename Container, typename Index> 
    auto authAndAccess(Container& c, Index i)
      -> decltype(c[i])
    {
      authenticateUser();
      return c[i];
    }

- In this code, the use of `auto` has nothing to do whith type deduction
- C++ 11's _trailing return type_ syntax is being used
	- function's return type will be declared following the parameter list (after the "->", decltype(c[i]) here)
	-  _trailing return type_ 에는 함수 파라미터를 리턴 타입 정의에 사용할 수 있다는 장점이 있다
	- c와 i를 리턴 타입을 정의하는 데 사용하고 있는데, 원래 방식대로 리턴 타입을 함수명보다 먼저 정의해야 한다면 c와 i를 사용할 수 없었을 것 (리턴 타입을 정의하는 시점은 아직 c와 i를 선언하기 전이므로)
	- 이렇게 해서 `authAndAccess`는 `operator[]`의 리턴 타입과 상관없이 작성자 의도대로의 타입을 가진 자료를 리턴하게 됨
- C++11에서는 single-statement lambdas에 대해서만 추정 가능
- C++ 14에서는 모든 람다식과 함수에 적용 
	- 따라서 C++14에서는  _trailing return type_ 을 생략하고 auto만 사용해도 됨
	- 이때 auto는 위와 다르게 type deduction에 유의미하다
	- 컴파일러가 함수 구현부의 내용을 통해 함수의 리턴 타입을 추정

---
    template<typename Container, typename Index>
    auto authAndAccess(Container& c, Index i) 
    {
	    authenticateUser();
	    return c[i];
    }

- 컴파일러가 `auto` 리턴 타입을 정의하기 위해 template type deduction 사용 (Item2 참조)
- 대부분의 T 컨테이너의 `operator[]`는 T&를 반환하지만, template type deduction에서는 the reference-ness of an initializing expression is ignored. (Item 1)

---
	std::deque<int> d;
	...
	authAndAccess(d, 5) = 10;

- d[5]에 10을 대입하고자 하는 의도로 만들어진 코드
- d[5]는 int&를 반환하지만, `authAndAccess`는`auto`를 거쳐 int를 반환함. 이 int값은 rvalue이기 때문에 대입 연산이 불가능하다
- 이 문제를 해결하기 위해 `decltype(auto)`를 사용해 type deduction을 수행
- C++ 14

---
	template<typename Container, typename Index>
	decltype(auto)
	authAndAccess(Container& c, Index i)
	{
		authenticateUser();
		return c[i];
	}

 - `auto`를 통해 타입을 추정할 때 `decltype` 룰을 적용함
 - `c[i]`가 반환하는 것을 그대로 `authAndAccess`가 반환
	 - T&를 반환한다면 T&, 새 오브젝트를 반환한다면 그 오브젝트를...

<pre><code>Widget w;
const Widget& cw = w;

auto myWidget1 = cw;
decltype(auto) myWidget2 = cw;
</code></pre>
- 변수를 초기화할 때도 사용 가능
	- myWidget1은 auto에 의해 Widget 타입으로
	- myWidget2는 const Widget& 타입으로


