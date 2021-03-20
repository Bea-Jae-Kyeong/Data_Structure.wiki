# Welcome to the Data_Structure wiki!
# 바킹독의 실전 알고리즘 유튜브를 통해 공부하고 학습한 내용을 정리하는 곳으로 사용합니다.
[바킹독](https://blog.encrypted.gg/921)

## 1. 0x00 개요

`#include <bits/stdc++.h>`는 기타 STL을 대부분 사용할 수 있는 종합 도서관이다.

단, visual studio 17에서 사용할때는 해당 파일이 없다고 나온다.

***

## 2. 0x01 복잡도

시간복잡도, 공간복잡도

공간복잡도는 512MB=1.2억개의 int이므로 1.2억개의 int 연산까지만 가능하다고 간주하고 프로그래밍하자.

char 1 byte=8 bit.

논리회로에서 배웠듯 맨 앞은 -2^7이므로 맨 앞 비트가 1인 10000000 은 -128이 된다. (127+1=-128)

unsigned는 양수값만을 말하므로 unsigned char는 0 ~ 256, char는 -127 ~ 128



80번째 피보나치 수열등의 문제는 int 대신 long long을 사용.

Integer overflow를 주의하자.

실수는 float보다 double을 사용해서 코딩하자


***

## 3. 0x02 벡터

구조체는 원본에서 복사본으로 함수에서 사용되므로 원본값에 영향을 끼치지 않는다.


swap 함수 구현시 인자 값 a와 b는 

`int swap(int *a, int *b){`

`int temp;`

`temp=*a;`

`*a=*b;`

`*b=temp;`

`}`


이렇게 구현해야 한다.
포인터 표기가 번거로우면

`int swap(int &a, int &b){
int temp;
temp=a;
a=b;
b=temp;
}`
이렇게 주소값을 받아오면 원본처럼 사용가능하다.

STL-vector
`vector<int> v(100); `
`v[20]=10;`
`v[60]=-4;`

이렇게 배열처럼 사용한다.

vector 또한 구조체처럼 원본값을 복사해서 함수 인자로 넘기므로, `vector<int>& v1` 이렇게 주소를 넘겨야 O(N)연산을 O(1)로 단축시킬 수 있다.

`vector <pair<int, int>> v1; v1[1][2]`이렇게 사용

v1.first v2.second


c++에서 string 사용시 공백 포함 문자열을 입력값으로 받을 때 공백 앞 문자열만 입력되는 경우가 발생하므로

`string s;`
`getline(cin, s);`
`cout << s;`

로 getline 함수를 사용하자.


main 함수내에

`ios::sync_with_stdio(0);`
`cin.tie(0);`

를 넣어야 실행했을때 time out 에러가 발생하지 않는다.


**앞으로 프로그래밍할때 endl 쓰지 말기**

개행문자 \n을 쓰도록 하자.


***

## 4. 0x03 배열

배열

배열의 성질

1. O(1)에 k번째 원소 확인/변경 가능.
2. Overhead가 거의 없음
3. 연속해서 값이 존재해야하므로 중간에 삽입 또는 삭제는 O(N)

### 배열 초기화 방법

`int a[21];`

`int b[21][21];`


`fill(a,a+21,0);`

`for(int i=0;i<21;i++)`

   `fill(b[i], b[i]+21,0);`

* vector는 배열과 달리 크기를 자유자재로 조절할 수 있다.

### vector 원소 순환하는 법

`for(int e:v1)`

`cout<< e << ' ';`

`for (auto c:s)`

* 배열은 전역변수 처리시 자동으로 0으로 초기화된다.

***

## 5. 0x04 연결리스트

1. k번째 원소 확인을 위해 O(k)가 필요하다.
2. 연속해서 존재하지 않아도 괜찮다.

### 연결리스트 종류
-단일연결리스트 next
-이중연결리스트 prev, next
-원형연결리스트 next / prev, next

<list>로 사용

### 배열과 연결리스트 차이
>                    배열       연결리스트

> k원소접근          O(1)          O(k)

> 원소 추가/삭제     O(N)          O(1)

> 메모리상 배치      연속          불연속

> overhead           -            O(N)


원소 추가/제거가 잦을 때 연결리스트가 유용하다.

`struct NODE{`

`struct NODE *prev, *next;`

`int data;`

`}`

Priority Queue

우선순위 큐

높은 순으로 정렬하기 때문에 `priority_queue<int> pq;`

낮은 순은 `priority_queue<int, vector<int>,greater<int>> pq;`
`(pq1.begin(),pq1.end());` 대입 

Queue는 push_back, pop, empty, front

Stack은 push, pop, top, empty 


`while(next_permutation(array, array+5))` 는 array의 모든 경우의 수 체크 해줌 (Brute force)