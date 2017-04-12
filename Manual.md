## 컴파일과 실행

컴파일 : gcc -o test test.c -lws2_32

실행 : ./test.exe ip 8500 message

## 환경변수 설정

Windows 환경
- Dev C++이 설치되어 있는 경우, 시스템 설정-path 에서 C:\Program Files (x86)\Dev-Cpp\MinGW64\bin 를 추가한다.

Unix 환경
- gcc가 설치되어 있다면 자동으로 등록되어 있다.

## 테스트를 위한 임의 파일 생성 코드 [#](https://github.com/youFrivolous/sw-project/issues/2)
파일 전송을 하기에 앞서 매번 샘플 텍스트파일을 간단하게 생성하는 것은 무리라고 생각합니다.

파일의 전송량이나 중간의 데이터 손실 확인을 위해 1부터 N까지의 수를 줄당 가로폭 1000칸 내외로 출력합니다.

아래 코드를 이용해서 리디렉션이나 파이프라이닝으로 큰 파일을 생성하길 바랍니다.

**generator.cpp**
```cpp
#include <cstdio>
typedef long long lld;
lld lengthOfNumber(int n){
  lld k = 0;
  for(;n>0; n/=10) ++k;
  return k;
}
lld toLld(char *a){
  lld k = 0;
  for(int i=0; a[i]; ++i) k = 10LL*k + a[i]-'0';
  return k;
}
int main(int argc, char *argv[]){
  lld n = toLld(argv[1]);
  lld bytes = 0LL, linePush = 0LL;
  fprintf(stderr, "[info] %lld개의 숫자 생성중..\n", n);
  for(lld i=0; i<n; ++i){
    fprintf(stdout, "%lld", i+1);
    int len = lengthOfNumber(i+1);
    bytes += len;
    linePush += len;
    // 1000자+alpha마다 줄내림한다. (오차범위: log_10(n))
    if( linePush >= 1000 ) puts("+"), bytes += 2, linePush = 0;
  }
  fprintf(stderr, "[info] 예상 크기: %lld bytes\n\n", bytes);
  return 0;
}
```

### 간단한 사용법
**Unix/Windows Shell**
```
$ g++ generator.cpp -o generator
$ ./generator 1000000 > SampleBinaryFile
[info] 1000000개의 숫자 생성중..
[info] 예상 크기: 5900652 bytes
```
터미널에서 위와 같이 실행한다면 소스 파일과 같은 경로에 적당한 크기의 파일이 생성되어 있을 것입니다.