## 이클립스 + 스프링 Legacy 사용시 기본 설정하기 

- pom.xml은 메이븐에게 이런 의존성들을 설치해달라는 일종의 "명세서" 역할이다.
- 뭔가 의존성 꼬여서 버그가 계속나면 .m2 폴더 날려라.

### pom.xml 
- 스프링 버전 변경하기 
```html
<org.springframework-version>5.0.7.RELEASE</org.springframework-version>
```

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

- Servlet 셋팅하기 : 서블릿 버전을 현재 스프링 버전과 맞추려고 하는 것이다.
<!-- Servlet -->
```html
<dependency>
	<groupId>javax.servlet</groupId>
	<artifactId>javax.servlet-api</artifactId>
	<version>3.1.0</version>
	<scope>provided</scope>
</dependency>
<dependency>
	<groupId>javax.servlet.jsp</groupId>
	<artifactId>javax.servlet.jsp-api</artifactId>
	<version>2.3.3</version>
	<scope>provided</scope>
</dependency>
```

- lombok 셋팅하기 > 이전에 설치한 것은 자체 이클립스와 설정을 맞춘 것이고 maven 의존성에 역시 lombok을 추가해야 한다.
```html
<dependency>
    <groupId>org.projectlombok</groupId>
    <artifactId>lombok</artifactId>
    <version>1.18.28</version>
    <scope>provided</scope>
</dependency>

<dependency>
   <groupId>org.springframework</groupId>
   <artifactId>spring-test</artifactId>
   <version>${org.springframework-version}</version>
</dependency>
```
- log4j 버전 변경하기
```html
<!-- log관련 log4j는 1.2.17 버전이 안정적이라 한다. 그리고 exclusions태그, scope태그 부분은 없애도 된다. -->
<dependency>
	<groupId>log4j</groupId>
	<artifactId>log4j</artifactId>
	<version>1.2.17</version>
</dependency>
```
- junit 버전 변경하기
```html
<!-- Test 4.7이 아닌 4.12버전을 쓰자 -->
<dependency>
    <groupId>junit</groupId>
    <artifactId>junit</artifactId>
    <version>4.12</version>
    <scope>test</scope>
</dependency>
```

## Spring XML 설정파일(OOO.xml)
- 기본 root-context.xml의 기본 형태가 아래와 같다. 가장 바깥엔 beans인데 안쪽에 bean을 하나씩 추가해서 사용한다. 
- servlet-context.xml는 가장 바깥엔 beans:beans를 쓰고 beans:bean을 추가해서 사용
- 이클립스 namespace 탭에서 context 라던지 aop라던지 mybatis-spring이라든지, security와 같은 config를 체크해서 넣을 수 있다. 
```
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://www.springframework.org/schema/beans
        https://www.springframework.org/schema/beans/spring-beans.xsd">

</beans>
```
## AOP 
### AOP 설치하기 (pom.xml) 
- aop도 특정 라이브러리 같은 걸 설치해서 사용해야 한다. aop라는 개념을 구현한 라이브러리
```html
<dependency>
    <groupId>org.aspectj</groupId>
    <artifactId>aspectjrt</artifactId>
    <version>${org.aspectj-version}</version>
</dependency>
		
<dependency>
    <groupId>org.aspectj</groupId>
    <artifactId>aspectjweaver</artifactId>
    <version>${org.aspectj-version}</version>
</dependency>
```
## RESTful / Ajax 
### JSON 내보내기 (pom.xml) 
- gson은 객체를 json으로 바꿔준다.
- jackson-databind는 @responsebody, @requestbody 이런거 같이 쓸 때 쓴다.
```
<dependency>
	<groupId>com.fasterxml.jackson.core</groupId>
	<artifactId>jackson-databind</artifactId>
	<version>2.15.0</version>
</dependency>

<dependency>
	<groupId>com.fasterxml.jackson.dataformat</groupId>
	<artifactId>jackson-dataformat-xml</artifactId>
	<version>2.15.0</version>
</dependency>

<dependency>
	<groupId>com.google.code.gson</groupId>
	<artifactId>gson</artifactId>
	<version>2.10.1</version>
</dependency>
```

## Request / Response 
### POST Encoding Filter(web.xml)
- post로 전송할 때 ??? ??? 이런거 확인할 수 있는데, 아래처럼 한글 인코딩 안했으면 일어날 수 있는 현상이다.  

```html
<filter>
	<filter-name>encodingFilter</filter-name>
	<filter-class>org.springframework.web.filter.CharacterEncodingFilter</filter-class>
	<init-param>
		<param-name>encoding</param-name>
		<param-value>UTF-8</param-value>
	</init-param>
</filter>
<filter-mapping>
	<filter-name>encodingFilter</filter-name>
	<!-- <url-pattern>*</url-pattern> -->
	<servlet-name>appServlet</servlet-name>
</filter-mapping>
```

### 사용자 예외 페이지(web.xml)
- 404, 500 등의 예외 페이지 인데 이런거 셋팅 하는데 하는 설정
```
<servlet>
	<servlet-name>appServlet</servlet-name>
	<servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
	<init-param>
		<param-name>contextConfigLocation</param-name>
		<param-value>/WEB-INF/spring/appServlet/servlet-context.xml</param-value>
	</init-param>
	<init-param>
		<param-name>throwExceptionIfNoHandlerFound</param-name>
		<param-value>true</param-value>
	</init-param>
	<load-on-startup>1</load-on-startup>
</servlet>
```
## JDBC/MyBatis > 이것은 오라클에 대한 설정이다.

### Commons DBCP(pom.xml)

```html
<dependency>
	<groupId>commons-dbcp</groupId>
	<artifactId>commons-dbcp</artifactId>
	<version>1.4</version>
</dependency>
```

### Commons DBCP(root-context.xml)
```html
<bean id="dataSource" class="org.apache.commons.dbcp.BasicDataSource">
	<property name="driverClassName" value="oracle.jdbc.driver.OracleDriver"></property>
	<property name="url" value="jdbc:oracle:thin:@localhost:1521:xe"></property>
	<property name="username" value="hr"></property>
	<property name="password" value="java1234"></property>
</bean>
```

### HikariCP(pom.xml)
```
<dependency>
	<groupId>com.zaxxer</groupId>
	<artifactId>HikariCP</artifactId>
	<version>2.7.4</version>
</dependency>
```

### HikariCP(root-context.xml)

```html
<bean id="hikariConfig" class="com.zaxxer.hikari.HikariConfig">
	<property name="driverClassName" value="net.sf.log4jdbc.sql.jdbcapi.DriverSpy"></property>
	<property name="jdbcUrl" value="jdbc:log4jdbc:oracle:thin:@localhost:1521:xe"></property>
	<property name="username" value="hr"></property>
	<property name="password" value="java1234"></property>
</bean>
	
<bean id="dataSource" class="com.zaxxer.hikari.HikariDataSource" destroy-method="close">
	<constructor-arg ref="hikariConfig"></constructor-arg>
</bean>
```

### MyBatis XML Mapper(pom.xml)
```html
<dependency>
	<groupId>org.mybatis</groupId>
	<artifactId>mybatis</artifactId>
	<!-- <version>3.4.6</version> warning 때문에 -->
	<version>3.5.2</version>
</dependency>

<dependency>
	<groupId>org.mybatis</groupId>
	<artifactId>mybatis-spring</artifactId>
	<version>1.3.2</version>
</dependency>

<dependency>
	<groupId>org.springframework</groupId>
	<artifactId>spring-tx</artifactId>
	<version>${org.springframework-version}</version>
</dependency>

<dependency>
	<groupId>org.springframework</groupId>
	<artifactId>spring-jdbc</artifactId>
	<version>${org.springframework-version}</version>
</dependency>
```

## MyBatis XML Mapper(root-context.xml)
```
<bean id="sessionfactory" class="org.mybatis.spring.SqlSessionFactoryBean">
	<property name="dataSource" ref="dataSource"></property>
	<property name="mapperLocations" value="classpath*:mapper/*.xml"></property>
</bean>
	
<bean class="org.mybatis.spring.SqlSessionTemplate">
	<constructor-arg ref="sessionfactory"></constructor-arg>
</bean>
```

## MyBatis XML Mapper(mapper) : mapper.xml에 넣는 틀
```html
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="mybatis">

</mapper>
```

## log4jdbc.log4j2(log4jdbc.log4j2.properties)
```
log4jdbc.spylogdelegator.name=net.sf.log4jdbc.log.slf4j.Slf4jSpyLogDelegator
```
- 로깅을 위한 설정 파일인데 log4jdbc를 쓰려면 적는 것이다. 이거 꼭 src/main/resources폴더에 넣어야 한다. 

## log4jdbc.log4j2(pom.xml) > log4jdbc
```
<dependency>
	<groupId>org.bgee.log4jdbc-log4j2</groupId>
	<artifactId>log4jdbc-log4j2-jdbc4</artifactId>
	<version>1.16</version>
</dependency>
```


## Spring Security 
```
<dependency>
    <groupId>org.springframework.security</groupId>
    <artifactId>spring-security-web</artifactId>
    <version>5.0.7.RELEASE</version>
</dependency>
		
<dependency>
    <groupId>org.springframework.security</groupId>
    <artifactId>spring-security-config</artifactId>
    <version>5.0.7.RELEASE</version>
</dependency>
		
<dependency>
    <groupId>org.springframework.security</groupId>
    <artifactId>spring-security-core</artifactId>
    <version>5.0.7.RELEASE</version>
</dependency>
		
<dependency>
    <groupId>org.springframework.security</groupId>
    <artifactId>spring-security-taglibs</artifactId>
    <version>5.0.7.RELEASE</version>
</dependency>
```

## Spring Security 추가시 web.xml에 아래 부분을 한글 필터 아래쪽에 추가
```
<filter>
   <filter-name>springSecurityFilterChain</filter-name>
   <filter-class>org.springframework.web.filter.DelegatingFilterProxy</filter-class>
</filter>
	   
<filter-mapping>
    <filter-name>springSecurityFilterChain</filter-name>
    <url-pattern>/*</url-pattern>
</filter-mapping>
```	
