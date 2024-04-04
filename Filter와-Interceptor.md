### Filter와 Interceptor
- Servlet이 제공하는 기능
- 공통 관심사(Cross Cutting Concern)때문에 등장
---
## Filter
![spring-request-lifecycle](https://github.com/moneymerge/moneymerge-BE/assets/99391320/89f81dfa-712a-4f5a-b3de-32aea2b9c1df)

- Client로부터 오는 요청과 응답에 대한 최초/최종 단계의 위치이며 이를 통해 요청과 응답의 정보를 변경하거나 부가적인 기능을 추가
- 인증, 인가와 같이 범용적으로 처리해야 하는 작업들에 활용됨
- 비즈니스 로직과 분리하여 관리 가능

### Filter Chain
- 필터는 여러 개가 Chain 형식으로 묶여서 처리될 수 있음
- `filterChain.doFilter(request, response);` 다음 필터로 제어를 전달
- `doFilter()` 실제 필터링 작업을 수행하는 주요 메서드
- 더 이상 호출할 Filter가 없으면 servlet이 호출

### Filter Interface
```
package jakarta.servlet;

import java.io.IOException;

public interface Filter {
	
	// default
	public default void init(FilterConfig filterConfig) {
	}

	public void doFilter(
		SevletRequest request, 
		SevletResponse response,
		FilterChain chain
	) throws IOException, ServletException;
	
	// default
	public default void destroy() {
	}
}
```
- Filter Interface를 implements하여 구현하고 등록하면 **Servlet Container가 Filter를 Singletom 객체로 생성 및 관리**한다.

- `init()`
    - Filter르 초기화
    - Servlet Container가 생성될 때 호출
    - default method이므로 구현하지 않아도 됨
- `doFilter()`
    - Client에서 요청이 올 때마다 호출
    - 내부에 필터 로직을 구현
- `destroy()`
    - 필터를 종료하는 메서드
    - Servlet Container가 종료될 때 호출
    - default method이므로 구현하지 않아도 됨

### 예시 코드
- Filter 구현체
```
@Slf4j
public class CustomFilter implements Filter {

    @Override
    public void doFilter(
		ServletRequest request, 
		ServletResponse response, 
		FilterChain chain
    ) throws IOException, ServletException {
	       
	// Filter에서 수행할 Logic
	HttpServletRequest httpRequest = (HttpServletRequest) request;
	String requestURI = httpRequest.getRequestURI();
				
	try {
		log.info("request URI={}", requestURI);
		chain.doFilter(request, response); // chain 이 없으면 Servlet을 바로 호출
	} catch(Exception e) {
		throw e;
	}
			
    }

}
```

- 필터 등록

```java
@Configuration
public class WebConfig {
		
	@Bean
	public FilterRegistrationBean customFilter() {
		FilterRegistrationBean<Filter> filterRegistrationBean = new FilterRegistrationBean<>();
		filterRegistrationBean.setFilter(new CustomFilter()); // Filter 등록
		filterRegistrationBean.setOrder(1); // Filter 순서 설정
		filterRegistrationBean.addUrlPatterns("/*"); // 전체 URL에 Filter 적용
				
		return filterRegistrationBean;
	}
}
```

- 필터로 인증처리
```
import jakarta.servlet.*;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import jakarta.servlet.http.HttpSession;
import lombok.extern.slf4j.Slf4j;
import org.springframework.util.PatternMatchUtils;

@Slf4j
public class LoginFilter implements Filter {

    private static final String[] whiteListURL = {"/", "/user/signup", "/login", "logout"};

    @Override
    public void doFilter(
		ServletRequest request, 
		ServletResponse response, 
		FilterChain chain
    ) throws IOException, ServletException {
	      
	// 다양한 기능을 사용하기 위해 다운 캐스팅
	HttpServletRequest httpRequest = (HttpServletRequest) request;
	String requestURI = httpRequest.getRequestURI();

	// 다양한 기능을 사용하기 위해 다운 캐스팅
	HttpServletResponse httpResponse = (HttpServletResponse) response;

	try {
		log.info("로그인 필터 로직 실행");
					
		// 인증 필터 로직
		// 로그인을 체크 해야하는 URL인지 검사
		// whiteListURL이 아닌경우 true 반환
		// 즉, 로그인 여부를 확인해야하는 URL인 경우
		if (isLoginPath(requestURI)) {
						
			// 로그인 확인 -> 로그인하면 session에 값이 저장되어 있다는 가정.
			// 세션이 존재하면 가져온다. 세션이 없으면 session = null
			HttpSession session = httpRequest.getSession(false);
						
			// 로그인하지 않은 사용자인 경우
			if (session == null || session.getAttribute("sessionKey값") == null) {
		throw new RuntimeException("로그인 해주세요.");
			}

		}
					
		// 1번경우 : whiteListURL에 등록된 URL 요청이면 바로 chain.doFilter()
		// 2번경우 : 필터 로직 통과 후 다음 필터 호출 chain.doFilter()
		// 다음 필터 없으면 Servlet -> Controller 호출
		chain.doFilter(request, response);

	} catch(Exception e) {
		// 예외처리
	}

    }
	
	// 로그인 여부를 확인하는 URL인지 체크하는 메서드
	private boolean isLoginPath(String requestURI) {
		// request URI가 whiteListURL에 포함되는지 확인
		// 포함되면 !true = false 반환
		// 포함되지 않으면 !false = true 반환
		return !PatternMatchUtils.simpleMatch(whiteListURL, requestURI);
	}

}
```
---
## Interceptor
- `Spring interceptor`는 `Dispatcher Servlet`과 `Controller` 사이에 호출된다.
- Filter와 같이 인증 역할을 수행할 수 있다.
- Servlet Filter와 마찬가지로 Chain으로 구성된다. 
    - 더 편리하고 다양한 기능을 제공한다.

### Spring Interceptor Interface
```
public interface HandlerInterceptor {

	// Controller 호출 전
	default boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler)
		throws Exception {

		return true;
	}
	
	// Controller 호출 후
	default void postHandle(HttpServletRequest request, HttpServletResponse response, Object handler,
		@Nullable ModelAndView modelAndView) throws Exception {
	}

	// 요청 완료 이후
	default void afterCompletion(HttpServletRequest request, HttpServletResponse response, Object handler,
		@Nullable Exception ex) throws Exception {
	}
}
```

### Interceptor의 기능
- 어떤 Controller(Handler)가 호출되었는지 호출 정보를 받을 수 있다.
- 어떤 ModelAndView 객체가 반환되는지 Response 정보를 받을 수 있다.

1. `preHandler()`: Controller 호출 전 (HandlerAdapter 호출 전)
2. `postHandler()`: Controller 호출 후 (HandlerAdapter 호출 후)
3. `afterCompletion()`: 요청 완료 이후 (View가 Rendering된 이후)
    a. 예외 상황이 발생하면 어떤 Exception인지 출력 가능

### 설정 예시
```
@Configuration
public class WebConfig implements WebMvcConfigurer {

	@Override
	public void addInterceptors(InterceptorRegistry registry) {
		registry.addInterceptor(new CustomInterceptor())
			.order(1)
			.addPathPatterns("/**")
			.excludePathPatterns("/error");
	}
}
```