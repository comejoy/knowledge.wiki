# spring cloud Eureka客户端注册
## @EnableEurekaClient与@EnableDiscoveryClient区别
spring cloud的注册中心有多种方式实现（Eureka、zookpeer、consul等等）。EnableDiscovery是基于spring-cloud-commons实现的，可适用于所有的注册中心，EnableEurekaClient是基于spring-cloud-netflix实现的，专门针对Eureka作为注册中心时使用。
## @EnableEurekaClient源码
````
package org.springframework.cloud.netflix.eureka;

import java.lang.annotation.Documented;
import java.lang.annotation.ElementType;
import java.lang.annotation.Inherited;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;

@Target({ElementType.TYPE})
@Retention(RetentionPolicy.RUNTIME)
@Documented
@Inherited
public @interface EnableEurekaClient {
}
````