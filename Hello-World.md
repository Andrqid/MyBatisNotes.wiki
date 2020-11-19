&emsp;&emsp;学习 MyBatis 首先需要添加对应的库：
```xml
<!--MyBatis 库-->
<dependency>
	<groupId>org.mybatis</groupId>
	<artifactId>mybatis</artifactId>
	<version>3.5.6</version>
</dependency>

<!-- 数据库驱动 -->
<!-- https://mvnrepository.com/artifact/mysql/mysql-connector-java -->
<dependency>
	<groupId>mysql</groupId>
	<artifactId>mysql-connector-java</artifactId>
	<version>8.0.21</version>
</dependency>
```
&emsp;&emsp;首先是创建一个主配置文件：
```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE configuration
  PUBLIC "-//mybatis.org//DTD Config 3.0//EN"
  "http://mybatis.org/dtd/mybatis-3-config.dtd">
<configuration>
  <environments default="development">
    <environment id="development">
      <transactionManager type="JDBC"/>
      <!--这里关于数据源的配置项可以通过引用外部的配置文件来实现，后边会讲-->
      <dataSource type="POOLED">
        <property name="driver" value="${driver}"/>
        <property name="url" value="${url}"/>
        <property name="username" value="${username}"/>
        <property name="password" value="${password}"/>
      </dataSource>
    </environment>
  </environments>
  <mappers>
    <mapper resource="CustomerMapper.xml"/>
  </mappers>
</configuration>
```
&emsp;&emsp;然后再创建一个 SQL 映射配置文件 CustomerMapper.xml， 因为是在根目录下创建的，所以主配置文件引用的时候可以直接通过文件名：
```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper
  PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
  "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
  <!--命名控件，用于当前配置文件的标识-->
<mapper namespace="com.matthewz.mybatis_demo1.entity.Customer">
  <select id="getById" resultType="com.matthewz.mybatis_demo1.bean.Customer">
    select * from Customer where id = #{id}
  </select>
</mapper>
```
&emsp;&emsp;然后在 Java 代码中：
```java
	private static SqlSessionFactory initSqlSessionFactory() throws IOException {
		// 根据配置文件构建 SqlSessionFactory 对象 
		InputStream inputStream = Resources.getResourceAsStream("MyBatisConfig.xml");
		SqlSessionFactory sqlSessionFactory = new SqlSessionFactoryBuilder().build(inputStream);
		System.out.println("SqlSessionFactory = " + sqlSessionFactory);
		return sqlSessionFactory;
	}

	public static void main(String[] args) throws IOException {

		SqlSessionFactory sqlSessionFactory = initSqlSessionFactory();

		// 获取 session 对象，代表和数据库的一次会话，非线程安全
		SqlSession sqlSession = sqlSessionFactory.openSession();
		try {
			// 查询方式
			// 1. 通过命名空间+select元素的id来指定调用的sql语句，第二个参数为传入的查询参数#{id}
			Customer customer = sqlSession.selectOne("com.matthewz.mybatis_demo1.bean.Customer.selectCustomer", 2);
			System.out.println("query result = " + customer.toString());
		} finally {
			// 释放资源 
			sqlSession.close();
		}
		
	}
```
&emsp;&emsp;其实 MyBatis 还有一种新的调用方式，首先需要定义一个接口：
```java
public interface CustomerMapper {

	public Customer getById(int id);

}
```
&emsp;&emsp;然后将接口和先前的 sql 映射配置文件关联起来，这里主要是对映射文件作出修改：
```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper
  PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
  "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
  <!-- 首先命名空间需要指向定义的接口的全限定类名 -->
<mapper namespace="com.matthewz.mybatis_demo1.dao.CustomerMapper">
	<!-- id 属性需要指定为接口中对应的方法 -->
  <select id="getById" resultType="com.matthewz.mybatis_demo1.bean.Customer">
    select * from Customer where id = #{id}
  </select>
</mapper>
```
&emsp;&emsp;这里需要注意的是，select 标签配置的 sql 语句和它所关联的方法要匹配，比如 id->方法名、返回值类型以及传参。
## 主配置文件中的属性
```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE configuration
  PUBLIC "-//mybatis.org//DTD Config 3.0//EN"
  "http://mybatis.org/dtd/mybatis-3-config.dtd">
  <!-- configuration 标签下的子标签必须按一定的顺序声明，否则会报错 -->
<configuration>
 
  <!-- 声明 properties 标签，通过 resource 属性来引用工程内的配置文件，url 属性可以用来引用本地磁盘或者网络上的配置文件 -->
  <properties resource="jdbc_config.properties"></properties>
  
  <settings>
  	<!-- 将数据库中字段的下划线命名法转换成 Java 常用的驼峰命名法来封装数据，比如数据库中的字段是 last_name，可以在封装成对象时匹配上 Java 中的 lastName -->
  	<setting name="mapUnderscoreToCamelCase" value="true"/>
  </settings>
  
  <!-- 在 typeAliases 标签下添加  typeAlias 标签用来声明 Java 类的别名-->
  <!-- type 属性是必需的，默认情况下，别名为类名的小写（book），也可以通过 alias 属性来指定别名 -->
  <!-- 但其实别名是不区分大小写的。。。 -->
  <!-- 别名可以同时起多个 -->
  <!-- MyBatis 内建了许多类型的别名，比如基本数据类型就是在类前加上下划线（_int）， 包装类型就是类名首字母小写-->
  <typeAliases>	
  	<typeAlias type="com.matthewz.mybatis_demo1.bean.Book" alias="bo"/>
  	<!-- package 用于批量起别名，name 属性用来声明包名，包下面的类都会给起别名，都为类名的小写 -->
  	<!-- 如果包内有多个类的非限定类名相同，那么程序编译会报错，想要解决，就需要在相同的类上用 @Alias 注解来指定有冲突的类的别名 -->
  	<package name="com.matthewz.mybatis_demo1.bean"/>
  </typeAliases>

	<!-- environments 标签下可以配置若干个 environment 标签，通过 default 属性来指定当前 MyBatis 的运行环境-->
  <environments default="development">
  <!-- 每个 environment 标签代表一个运行环境，其 id 属性是唯一标识， 
  environment 标签中必须包含配置有 transactionManager 和 dataSource 2个标签 -->
    <environment id="development">
      <transactionManager type="JDBC"/>
      <dataSource type="POOLED">
        <property name="driver" value="${jdbc.driverClass}"/>
        <property name="url" value="${jdbc.jdbcUrl}"/>
        <property name="username" value="${jdbc.user}"/>
        <property name="password" value="${jdbc.password}"/>
      </dataSource>
    </environment>
  </environments>
  
  <!-- mappers 标签中通过 mapper 标签注册 sql 映射配置文件 -->
  <mappers>
  <!-- 可以通过 resource 属性来引用当前工程目录下的配置文件 -->
  <!-- 也可以通过 url 属性来引用本地磁盘上或者网络上的配置文件 -->
  <!-- 也可以通过 class 属性来指定工程中的 Java 类，但是有要求
  			1. 要么 Java 类中的方法是通过 MyBatis 的注解来映射了相应的 SQL 语句
  			2. 要么 与 Java 接口关联的 sql 映射文件需要放在和类相同的包路径下，并且接口名和映射文件名要一致 -->
    <mapper resource="CustomerMapper.xml"/>
    <mapper resource="PersonMapper.xml"/>
    <mapper resource="BookMapper.xml"/>
    
    <!-- 同时还可以通过 package 标签来指定对某个包下的类进行扫描，对包内的类的要求和上面用 class 
    属性来引用 Java 类是一样 -->
    <!-- <package name=""/> -->
  </mappers>
</configuration>
```


&emsp;&emsp;小结：xml 代码里主要介绍了以下几个标签：
- properties/property
- settings/setting
- typealiases/typealias/package
- environments/environment
- mappers/mapper/package

&emsp;&emsp;另外还有 databaseIdProvider 标签，这个是用于给不同的数据库起别名，进一步应用在不同数据库间区分 SQL 语句的，这里暂时不做介绍了，以后用得到再查。