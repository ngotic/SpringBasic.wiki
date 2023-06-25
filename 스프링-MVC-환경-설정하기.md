## 이클립스 + 스프링 Legacy 사용시 기본 설정하기 


### pom.xml 
- 자바 버전 변경하기
```html
<java-version>11</java-version>
```
윗부분(해당 프로젝트 자바 버전), 아랫부분(메이븐 컴파일러의 자바버전) 자바 버전 설정하기 
```html
<source>11</source>
<target>11</target>
<compilerArgument>-Xlint:all</compilerArgument>
```

- lombok 설치하기
> java -jar lombok.jar 이렇게 실행해서 원하는 위치에 lombok install 한다.
> 인텔리제이에선 문제가 일어나지 않지만 이클립스에서는 위처럼 설치 하지 않아서 ini파일에 lombok 경로 정보가 없으면 프로젝트 내에서 lombok 라이브러리를 찾지 못하는 문제가 일어난다. 
