- [선택 이유](https://github.com/woowacourse-teams/2023-zipgo/wiki/%5BBE%5D-%EC%A7%91%EA%B3%A0-%EB%B0%B1%EC%97%94%EB%93%9C%EA%B0%80-%EC%82%AC%EC%9A%A9%ED%95%98%EB%8A%94-CI-CD-%ED%88%B4)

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

# Querydsl
***

Spring Boot + Spring Data JPA를 조합해서 사용할 때 대부분의 상황에서 모자란 기능은 없지만, 한계는 명확히 존재합니다. JPA가 JdbcTemplate 만큼 복잡한 쿼리에 대해서 잘 지원해주지 않기 때문인데요. 

이런 문제를 Querydsl로 해소시켜줄 수 있습니다. 이는 자바 언어의 한계를 넘어서 쿼리를 문자열 그 자체가 아닌, 실제 자바 코드로 작성할 수 있게끔 도와줍니다.

## 더 이상 실수는 용납하지 않는다.
```java
@Override
@Query(
    "SELECT pf FROM PetFood pf" +
       "JOIN FETCH pf.brand b" +
       "JOIN FETCH pf.primaryIngredients pi"
)
List<PetFood> findPetFoods();
```

위 문법은 치명적인 오류가 있습니다. 바로 "(큰따옴표) 앞에 공백을 추가하지 않았다는 것입니다. 이는 개발자가 육안으로 찾아내지 못한다면, IDE는 물론, 컴파일 시점에도 파악할 수 없는 예외로 간주되기 때문에 무조건 런타임까지 가서야 파악할 수 있게됩니다.

하지만 Querydsl은 다음과 같은 문법으로 위 문제를 해결해줍니다.

```java
public List<PetFood> findPetFoods() {
    return queryFactory.selectFrom(petFood)
        .join(petFood.brand b)
        .fetchJoin()
        .join(petFood.primaryIngredients pi)
        .fetchJoin()
}
```

위는 jpql 쿼리와 `똑같이` 동작하는 코드입니다. 다만 자바 코드로 쿼리를 작성하기 때문에 IDE와 컴파일러가 파악할 수 있습니다. 또한 부가적인 기능으로 자동완성 기능을 지원합니다.

## 우리 아이가 달라졌어요
요구사항이 항상 순탄하지만은 않았습니다. 특히 필터링 관련 동적쿼리 요구사항과 jpa 내부에서 발생하는 문제들을 해결하기 위해 쿼리가 매우 복잡해지는 상황이 빈번하게 일어났습니다.

아래는 저희가 만난 실제 쿼리입니다.

```java
@Query("""
    SELECT pf FROM PetFood pf
           JOIN FETCH pf.brand b
           JOIN FETCH pf.primaryIngredients pi
           JOIN FETCH pf.functionalities f
           WHERE (:brandsName IS NULL OR b.name IN :brandsName)
           AND (:standards IS NULL OR
               (:unitedStates = true AND pf.hasStandard.unitedStates = true)
               OR (:europe = true AND pf.hasStandard.europe = true))
           AND (:primaryIngredientList IS NULL OR pi.name IN :primaryIngredientList)
           AND (:functionalityList IS NULL OR f.name IN :functionalityList)
    """
    )
    List<PetFood> findPetFoods(
            @Param("brandsName") List<String> brandsName,
            @Param("standards") Boolean standards,
            @Param("unitedStates") Boolean unitedStates,
            @Param("europe") Boolean europe,
            @Param("primaryIngredientList") List<String> primaryIngredientList,
            @Param("functionalityList") List<String> functionalityList
    );
```

저희 집고팀은 저런 괴물 쿼리를 두고만 볼 수는 없었습니다. 집고팀이 Querydsl을 도입한 결과 위 쿼리는 다음과 같이 변했습니다.

```java
@Repository
@RequiredArgsConstructor
@Transactional(readOnly = true)
public class PetFoodQueryRepositoryImpl implements PetFoodQueryRepository {

    private final JPAQueryFactory queryFactory;

    public List<PetFood> findPagingPetFoods(
            List<String> brandsName,
            List<String> standards,
            List<String> primaryIngredientList,
            List<String> functionalityList,
            Long lastPetFoodId,
            int size
    ) {
        return queryFactory
                .selectDistinct(petFood)
                .from(petFood)
                .join(petFood.brand, brand)
                .fetchJoin()
                .join(petFood.petFoodPrimaryIngredients, petFoodPrimaryIngredient)
                .join(petFood.petFoodFunctionalities, petFoodFunctionality)
                .where(
                        isLessThan(lastPetFoodId),
                        isContainBrand(brandsName),
                        isMeetStandardCondition(standards),
                        isContainPrimaryIngredients(primaryIngredientList),
                        isContainFunctionalities(functionalityList)
                )
                .orderBy(petFood.id.desc())
                .limit(size)
                .fetch();
    }

    private BooleanExpression isLessThan(Long lastPetFoodId) {
        if (lastPetFoodId == null) {
            return null;
        }
        return petFood.id.loe(lastPetFoodId);
    }

    private BooleanExpression isContainBrand(List<String> brandsName) {
        if (brandsName.isEmpty()) {
            return null;
        }
        return petFood.brand.name.in(brandsName);
    }

    private BooleanExpression isMeetStandardCondition(List<String> standards) {
        if (standards.isEmpty()) {
            return null;
        }
        for (String standard : standards) {
            if (standard.equals("미국")) {
                return petFood.hasStandard.unitedStates.isTrue();
            }
            if (standard.equals("유럽")) {
                return petFood.hasStandard.europe.isTrue();
            }
        }
        return null;
    }

    private BooleanExpression isContainPrimaryIngredients(List<String> primaryIngredientList) {
        if (primaryIngredientList.isEmpty()) {
            return null;
        }
        return petFood.petFoodPrimaryIngredients.any()
                .primaryIngredient.name.in(primaryIngredientList);
    }

    private BooleanExpression isContainFunctionalities(List<String> functionalityList) {
        if (functionalityList.isEmpty()) {
            return null;
        }
        return petFood.petFoodFunctionalities.any()
                .functionality.name.in(functionalityList);
    }

}
```

애플리케이션 코드가 생기면서 코드 양 자체는 약간 늘어났지만, 대신 누가 봐도 이전코드보다 이해하기 쉽게 변했습니다. 코드가 늘어났다고 해서 성능이 낮아지거나 하지도 않습니다.

