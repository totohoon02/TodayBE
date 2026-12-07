Q. 질문

> Spring MVC에서 요청 전후에 공통 로직을 넣을 때 Filter와 HandlerInterceptor를 쓸 수 있습니다. 두 가지는 요청 처리 흐름에서 각각 어디에서 동작하고, 그 위치 차이 때문에 무엇이 달라지나요? 로그인 체크나 요청 로깅을 구현한다면 어느 쪽을 고르시겠어요?

질문 의도

> 두 기능의 정의를 외웠는지가 아니라, 요청이 서블릿 컨테이너 → DispatcherServlet → 컨트롤러로 흘러가는 구조를 이해하고 있는지 봅니다. 동작 위치가 다르기 때문에 접근할 수 있는 정보, 예외 처리 방식, 요청 객체 교체 가능 여부가 달라진다는 점을 연결해서 설명할 수 있으면 좋은 답변입니다.

# Filter & InterCeptor

- 필터는 서블릿 컨테이너에서 동작
- 인터셉터는 Spring MVC 내부에서 동작

### 요청 흐름

`HTTP 요청 → Filter 체인 → DispatcherServlet → Interceptor.preHandle → 컨트롤러 → Interceptor.postHandle → (뷰 렌더링) → Interceptor.afterCompletion → Filter 체인 복귀 → 응답`

- 모든 요청에 적용해야 하는 로직 -> Filter
- 어떤 컨트롤러가 호출되어야 하는지 알야아하는 로직 -> InterCeptor

### 예시

#### Filter

```java
public class LoginFilter implements Filter {

    @Override
    public void doFilter(
        ServletRequest request,
        ServletResponse response,
        FilterChain chain
    ) throws IOException, ServletException {

        HttpServletRequest req = (HttpServletRequest) request;

        String token = req.getHeader("Authorization");

        if (token == null) {
            throw new ServletException("로그인이 필요합니다.");
        }

        // 다음 필터 또는 서블릿으로 전달
        chain.doFilter(request, response);
    }
}
```

#### InterCeptor

```java
// 인터셉터 등록
@Configuration
public class WebConfig implements WebMvcConfigurer {

    @Override
    public void addInterceptors(InterceptorRegistry registry) {

        registry.addInterceptor(new LogInterceptor())
                .addPathPatterns("/user/**");
    }
}

// 디스페쳐서블릿에서
public class LogInterceptor implements HandlerInterceptor {

    @Override
    public boolean preHandle(
        HttpServletRequest request,
        HttpServletResponse response,
        Object handler
    ) {

        HandlerMethod method = (HandlerMethod) handler;

        System.out.println(method.getBeanType().getName()); // com.example.UserController
        System.out.println(method.getMethod().getName()); // userInfo
        System.out.println("컨트롤러 실행 전");

        return true;
    }

    @Override
    public void postHandle(
        HttpServletRequest request,
        HttpServletResponse response,
        Object handler,
        ModelAndView modelAndView
    ) {

        System.out.println("컨트롤러 실행 후");
    }

    @Override
    public void afterCompletion(
        HttpServletRequest request,
        HttpServletResponse response,
        Object handler,
        Exception ex
    ) {

        System.out.println("요청 처리 완료");
    }
}
```

- `DispatcherServlet`에서 요청 접수
- `HandlerMapping` URL에 해당하는 컨트롤러 메서드 검색
- `HandlerExecutionChain` 생성
- 컨트롤러 실행

# DispatcherServlet

- Spring MVC의 핵심, 프론트 컨트롤러
- HTTP 요청을 받아서 적절한 컨트롤러에 전달해 주는 중앙 관리자
- 스프링부트를 사용하면 자동으로 등록된다.
- 디스패처서블릿을 호출하는건 톰캣
