= {auto-config}된 스프링 MVC 구성 제어하기
honeymon, <ihoneymon@gmail.com>
v0.0.1, 2018/03/13

:spring: 스프링
:conf:
:auto-config: 자동{config}

== {auto-config}된 {spring} MVC {conf} 조작하기

{auto-config}된 {spring} MVC {conf}을 큰 변경없이 추가적인 조작을 가하려면 다음과 같은 형태로 {conf}한다.

[source,java]
----
@Configuration
public class WebMvcConfig implements WebMvcConfigurer, WebMvcRegistrations {    // <1>
}
----
<1> ``WebMvcConfigurer`` 는 {auto-config}된 {spring} MVC {conf}에 ``Formatter``, ``MessageConverter`` 등을 추가등록할 수 있다. ``WebMvcRegistrations``는 ``RequestMappingHandlerMapping``, ``RequestMappingHandlerAdapter``와 ``ExceptionHandlerExceptionResolver``를 재정의할 때 사용한다.

[NOTE]
====
``WebMvcConfigurer``와 ``WebMvcRegistrations`` 소스를 살펴보면 메서드들을 ``default`` 메서드로 선언했다. 필요한 메서드만 구현해서 사용하라는 의미다. 
{spring} 부트 1.5 에서는 ``default`` 선언이 없었기에 ``WebMvcConfigurer``를 사용하려면 인터페이스에 선언된 인터페이스를 모두 구현해야 했다. 그래서 그런 불편함을 해소하고자
``WebMvcConfigurerAdapter`` 라는 추상 클래스를 제공했다. 이 추상 클래스를 상속받아 필요한 메서드만 오버라이드했으면 됐다. 그러나 {spring} 부트 2.0부터 {spring} 5.0을 사용하면서 
자바 8부터 지원하기로 결정하면서 ``WebMvcConfigurer`` 메서드들에 ``default``가 추가되었다. 그 덕분에 ``WebMvcConfigurer``를 구현하려는 클래스에서 굳이 모든 메서드를
구현해야하는 강제력이 사라졌다. 이렇게 되면서 ``WebMvcConfigurerAdapter`` 클래스가 {spring} 부트 2.0에서 제외(Deprecated)되었다.
====


== {spring} MVC {conf} 제어권한 가지기
{auto-config}된 {spring} MVC {conf}을 개발자가 완벽히 제어하는 방법은 다음과 같다. 

. ``@Configuration`` 과 ``@EnableWebMvc``를 함께 선언

[source,java]
----
@Configuration
@EnableWebMvc
public class WebMvcConfig {}
----

[NOTE]
====
``@EnableWebMvc``를 선언하면  ``WebMvcConfigurationSupport``에서 {conf}한 {spring} MVC {conf}을 불러온다.
====

. ``@Configuration`` 과 ``@EnableWebMvc``를 함께 선언한 클래스가 ``WebMvcConfigurer`` 인터페이스 구현

[source,java]
----
@Configuration
@EnableWebMvc
public class WebMvcConfig implements WebMvcConfigurer {
    @Override
    public void addFormatters(FormatterRegistry formatterRegistry) {
        formatterRegistry.addConverter(new MyConverter());
    }

    @Override
    public void configureMessageConverters(List<HttpMessageConverter> converters) {
        converters.add(new MyHttpMessageConverter());
    }
}
----

위처럼 선언하면 ``WebMvcConfigurationSupport``에서 {auto-config}한 {spring} MVC {conf}에 ``Formatter``, ``MessageConverter`` 등을 추가적으로 등록할 수 있다.

. ``@EnableWebMvc`` 없이 {spring} MVC {conf}을 변경하는 방법

[source,java]
----
@Configuration
public class WebMvcConfig extends WebMvcConfigurationSupport {

    @Bean
    @Override
    public RequestMappingHandlerMapping requestMappingHandlerMapping() {
        return super.requestMappingHandlerMapping();
    }
}
----

== 정리
{spring} MVC {auto-config}은 ``WebMvcAutoConfiguration``가 담당한다. 이 {conf}이 활성화되는 조건 중에 ``WebMvcConfigurationSupport`` 타입의 빈을 찾을 수 없을 때 라는 조건이 있다.

[source,java]
----
@Configuration
@ConditionalOnWebApplication(type = Type.SERVLET)
@ConditionalOnClass({ Servlet.class, DispatcherServlet.class, WebMvcConfigurer.class })
@ConditionalOnMissingBean(WebMvcConfigurationSupport.class) // <1>
@AutoConfigureOrder(Ordered.HIGHEST_PRECEDENCE + 10)
@AutoConfigureAfter({ DispatcherServletAutoConfiguration.class,
		ValidationAutoConfiguration.class })
public class WebMvcAutoConfiguration {
}
----
<1> 바로 이 조건.

그런데 위에서 거론했던 ``@EnableWebMvc``를 {spring} MVC {conf}을 위한 클래스에 선언하면 ``WebMvcConfigurationSupport``을 불러와 {spring} MVC를 {conf}한다. 이 과정에서 ``WebMvcConfigurationSupport``가 컴포넌트로 등록되어 ``@ConditionalOnMissingBean(WebMvcConfigurationSupport.class)`` 조건을 만족시키지 못하게 되어 ``WebMvcAutoConfiguration``는 비활성화 된다. 이와 유사하게 ``WebMvcConfigurationSupport``를 확장한 클래스에 ``@Configuration``를 선언하면 동일하게 적용된다.