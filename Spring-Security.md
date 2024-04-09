## Spring Security

인증, 권한 관리 그리고 데이터 보호 기능을 포함하여 웹 개발 과정에서 필수적인 사용자 관리 기능을 구현하는데 도움을 주는 Spring의 프레임워크

개발자들이 보안 관련 기능(로그인, 로그아웃, 세션 관리, 권한 관리)을 효율적이고 신속하게 구현할 수 있도록 도와줌

### 사용 방법

- Spring Security 적용

```groovy
// Security
implementation 'org.springframework.boot:spring-boot-starter-security'
```

- Spring Security 제외 해제

기존

```java
@SpringBootApplication(exclude = SecurityAutoConfiguration.class)
public class SpringAuthApplication {

	public static void main(String[] args) {
		SpringApplication.run(SpringAuthApplication.class, args);
	}

}
```

제외 해제 후

```java
@SpringBootApplication
public class SpringAuthApplication {

	public static void main(String[] args) {
		SpringApplication.run(SpringAuthApplication.class, args);
	}

}
```

- Spring Security 설정

```java
package com.sparta.springauth.config;

import org.springframework.boot.autoconfigure.security.servlet.PathRequest;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.Customizer;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.web.SecurityFilterChain;

@Configuration
@EnableWebSecurity // Spring Security 지원을 가능하게 함
public class WebSecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        // CSRF 설정
        http.csrf((csrf) -> csrf.disable());

        http.authorizeHttpRequests((authorizeHttpRequests) ->
                authorizeHttpRequests
                        .requestMatchers(PathRequest.toStaticResources().atCommonLocations()).permitAll() // resources 접근 허용 설정
                        .anyRequest().authenticated() // 그 외 모든 요청 인증처리
        );

        // 로그인 사용
        http.formLogin(Customizer.withDefaults());

        return http.build();
    }
}
```

- **CSRF**(사이트 간 요청 위조, Cross-site request forgery)
    - 공격자가 인증된 브라우저에 저장된 쿠키의 세션 정보를 활용하여 웹 서버에 사용자가 의도하지 않은 요청을 전달하는 것
    - CSRF 설정이 되어 있는 경우 html에서 CSRF 토큰을 넘겨주어야 요청을 수신 가능
    - 쿠키 기반의 취약점을 이용한 공격
    - disable 가능


### Spring Security 아키텍처

빨간색 상자 부분
![2024020810295225942](https://github.com/moneymerge/moneymerge-BE/assets/99391320/576206c0-b644-415d-bd28-d48b86ee29cb)

1. 사용자의 요청이 서버로 들어옴
2. `AuthenticationFilter`가 요청을 가로채고 `AuthenticationManager`로 요청을 위임
3. `AuthenticationManager`는 등록된 `AuthenticationProvider`를 조회하며 인증을 요구
4. `AuthenticationProvider`가 실제 데이터를 조회하여 `UserDetails` 결과를 돌려줌
5. 결과는 `SecurityContextHolder`에 저장이 되어 저장된 유저 정보를 `Controller`에서 사용할 수 있게 됨


### 내부 구조
<img src="https://github.com/moneymerge/moneymerge-BE/assets/99391320/cb41e302-cab3-4c7c-9b73-72ff1ba2da15" width="500" height="350"/>
<img src="https://github.com/moneymerge/moneymerge-BE/assets/99391320/f502aa15-7077-4f0e-bb1c-a6ede6e88eac" width="500" height="450"/>

- `Spring Security`의 필터인 `AbstractAuthenticationProcessingFilter`
- 사용자가 `username`과 `password`를 제출하면 인증된 사용자 정보가 담기는 객체인 `Authentication`을 만들어 `AuthenticationManager`에게 넘겨 인증을 시도
- 실패하면 `SecurityContextHolder`를 비움
- 성공하면 `SecurityContextHolder`에 `Authentication`을 세팅


![Untitled](https://github.com/moneymerge/moneymerge-BE/assets/99391320/04bd2a18-bac5-4f19-9bfd-bf4e3ffb8930)

- `SecurityContext`는 인증이 완료된 사용자의 상세 정보(`Authentication`)를 저장
- `Authentication`은 현재 인증된 사용자를 나타냄
    - `principal`: 사용자를 식별. 일반적으로 `UserDetails` 인스턴스
    - `credentials`: 주로 비밀번호로 대부분 사용자 인증에 사용한 후 버림
    - `authorities`: 사용자에게 부여한 권한을 `GrantedAuthority`로 추상화하여 사용

```java
<UserDetails>
@Override
public Collection<? extends GrantedAuthority> getAuthorities() {
    UserRoleEnum role = user.getRole();
    String authority = role.getAuthority(); // ROLE_ADMIN 등 ROLE_PREFIX

    SimpleGrantedAuthority simpleGrantedAuthority = new SimpleGrantedAuthority(authority);
    Collection<GrantedAuthority> authorities = new ArrayList<>();
    authorities.add(simpleGrantedAuthority);

    return authorities;
}

Authentication authentication = new UsernamePasswordAuthenticationToken(userDetails, null, userDetails.getAuthorities());
```


- `UserDetailsService`:  사용자를 조회하고 검증한 후 `UserDetails`를 반환
- `UserDetails`: 검증된 `UserDetails`는 `UsernamePasswordAuthenticationToken` 타입의 `Authentication`을 만들 때 사용됨



### @AuthenticationPrincipal

```java
@Controller
@RequestMapping("/api")
public class ProductController {

    @GetMapping("/products")
    public String getProducts(@AuthenticationPrincipal UserDetailsImpl userDetails) {
        // Authentication 의 Principal 에 저장된 UserDetailsImpl 을 가져옵니다.
        User user =  userDetails.getUser();
        System.out.println("user.getUsername() = " + user.getUsername());

       return "redirect:/";
    }
}
```

- Authentication의 Principal에 저장된 UserDetailsImpl을 가져올 수 있음
- UserDetailsImpl에 저장된 인증된 사용자인 User 객체를 사용할 수 있음
