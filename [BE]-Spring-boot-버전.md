# Spring Boot 3.1.X
***
22년 11월에 Spring Boot 3.x버전이 공식적으로 릴리즈되었습니다. 집사의고민팀은 3.1.1버전을 사용하기로 했는데요, 그 근거가 꽤나 현실적이었습니다.

## End of Support
***

![image](https://github.com/woowacourse-teams/2023-zipgo/assets/94087228/6dfea754-c8be-41a5-b145-f100da2c2886)

위 사진을 보면 Spring Boot 2.x대의 가장 최신 버전인 Spring Boot 2.7버전대의 지원기간이 23년 11월 18일까지입니다. 당장 우아한테크코스를 수료하기 전에 Spring Boot에서 공식적으로 지원을 종료할 수도 있다는 이야기입니다.

반면, 3.1 버전대의 경우 지원 기간이 2024년 5월 18일까지 지원합니다. 물론 3.2 버전대의 지원기간이 가장 길지만, 해당 버전이 정식 릴리즈되지 않았기 때문에 논외로 구분합니다.

# JPA
***
JPA는 자바 진영에서 ORM 기술 표준으로 사용되는 인터페이스 모음입니다. JPA를 사용하는 이유는 다음과 같습니다.

## 객체지향과 데이터베이스 사이의 패러다임 불일치 해결
***
기존 자바 진영에서 개발할 때 SQL을 사용하는 부분에서 객체지향과 SQL의 패러다임의 불일치가 일어났는데, JPA는 말끔하게 해결해 줄 수 있습니다.

![image](https://github.com/woowacourse-teams/2023-zipgo/assets/94087228/0fb3b14e-1e77-450c-b271-2a534ff0e3d6)


## 생산성 증가
***
JPA는 DDL, DML(query method 사용 시) 자동으로 생성해줍니다. 그래서 매우 간단한 메서드로도 해당 도메인의 CRUD가 모두 가능합니다. 또한 SQL을 작성하고 JDBC API를 사용하는 반복적인 일을 대신 처리해줍니다.

```java
@NoRepositoryBean
public interface JpaRepository<T, ID> extends ListCrudRepository<T, ID>, ListPagingAndSortingRepository<T, ID>, QueryByExampleExecutor<T> {
	void flush();
	<S extends T> S saveAndFlush(S entity);
	<S extends T> List<S> saveAllAndFlush(Iterable<S> entities);

	void deleteAllInBatch(Iterable<T> entities);
	void deleteAllByIdInBatch(Iterable<ID> ids);
	void deleteAllInBatch();

	T getReferenceById(ID id);

	@Override
	<S extends T> List<S> findAll(Example<S> example);
	@Override
	<S extends T> List<S> findAll(Example<S> example, Sort sort);
        ...
}

```