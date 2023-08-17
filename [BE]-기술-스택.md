# Java 17
***
Java 17을 선택해야 하는 근거는 다양한 기술적, 생산적인 이유가 있습니다. 우선 17에서 제공하는 기능들은 다음과 같습니다.

## JDK 17
|Type|Features|Content|
|:---:|:---|:---|
|패키지|향상된 의사 난수 생성기|의사 난수 생성기(Pseudo-Random Number Generator)를 위한 새로운 인터페이스 타입과 구현을 제공|
|패키지|신규 Mac OS 렌더링 파이프라인|Apple 메탈 API를 사용하는 Mac OS용 Java  파이프라인을 구현|
|기능|**텍스트 블록 기능 추가**|기존 String을 여러 줄 작성할 때 사용 가능한 기능, 가독성 있는 코드 지원|
|기능|Switch 표현식 기능 향상|Switch 문 이용 시 값을 반환하여 이용 가능 하며, 람다 스타일 구문을 사용 가능|
|기능|**Record Data class 추가**|immutable 객체를 생성하는 새로운 유형의 클래스로 기존 toString, equals, hashCode Method에 대한 구현을 자동 제공|
|기능|Instanceof 매칭|이전 버전 경우 Instanceof 내부에서 객체를 캐스팅 하는 과정이 필요하였으나, 캐스팅 과정을 내부에서 지원할 수 있도록 변경|
|기능|NumberFormat 클래스 기능 향상|기존 숫자 Format 클래스(NumberFormat) 내 Method 추가(getCompactNumberInstance)|
|기능|DateTimeFormatter 클래스 기능 향상|기존 날짜 Format 클래스(DateTimeFormatter) 내 패턴 Method 형식 추가("B")|
|기능|봉인(Sealed) 클래스|무분별한 상속을 막기 위한 목적으로 등장한 기능으로 지정한 클래스 외 상속을 허용하지 않으며, 지정한 클래스 외 상속 불가능|
|기능|Stream.toList() 기능 추가|기존, Stream을 List로 변환 시 Collectors에서 기능을 찾아 사용했다면 Java17 부터는 Collectors호출 없이 toList()만으로 변환이 가능|

> 참조 : https://techblog.gccompany.co.kr/%EC%9A%B0%EB%A6%AC%ED%8C%80%EC%9D%B4-jdk-17%EC%9D%84-%EB%8F%84%EC%9E%85%ED%95%9C-%EC%9D%B4%EC%9C%A0-ced2b754cd7

이젠 저희가 Java 17을 사용하는 이유에 대해서 살펴보겠습니다.

## 텍스트 블록
***
JDK 15부터 지원하는 새로운 기능입니다. "(큰 따옴표) 3개를 앞뒤로 붙여주게 된다면 일반 문자열보다 훨씬 가독성이 좋은 형태로 작성할 수 있게 됩니다. 이로 인해 jpql 또는 native query, json 등의 문자열을 훨씬 보기 좋게 작성할 수 있습니다.

```java
@Override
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
""")
List<PetFood> findPetFoods(
            @Param("brandsName") List<String> brandsName,
            @Param("standards") Boolean standards,
            @Param("unitedStates") Boolean unitedStates,
            @Param("europe") Boolean europe,
            @Param("primaryIngredientList") List<String> primaryIngredientList,
            @Param("functionalityList") List<String> functionalityList
    );
```

> 위 예시는 이해를 돕기 위한 극단적인 에시입니다. 저희 집고팀은 복잡한 쿼리를 절대 저렇게 사용하지 않습니다^^!

## Record Data Class 추가
***
Record Data Class는 JDK 14 버전부터 공개된 Immutable(불변) 객체를 생성하는 새로운 유형의 클래스입니다. Record의 특징은 다음과 같습니다.

* getter/setter, toString, equals&hashcode 메서드가 자체적으로 구현되어 있다.
* 불변 객체이기 때문에 모든 값은 생성자로 생성된다.
* Data Transfer Object와 같은 용도로 활용하기 매우 편리하다.

Record Data Class를 사용한 예시는 다음과 같습니다.

```java
public record CreateReviewRequest(
        @NotNull(message = "Null이 올 수 없습니다. 올바른 값인지 확인해주세요.")
        Long petFoodId,

        @Max(5)
        @Min(1)
        Integer rating,

        @Size(max = 255, message = "255자 미만의 메시지를 작성해주세요.")
        String comment,

        @NotBlank(message = "Null 또는 공백이 포함될 수 없습니다. 올바른 값인지 확인해주세요.")
        String tastePreference,

        @NotBlank(message = "Null 또는 공백이 포함될 수 없습니다. 올바른 값인지 확인해주세요.")
        String stoolCondition,
        List<String> adverseReactions
) {

    public Review toEntity(Pet pet, PetFood petFood) {
        return Review.builder()
                .pet(pet)
                .petFood(petFood)
                .rating(rating())
                .comment(comment)
                .tastePreference(TastePreference.from(tastePreference()))
                .stoolCondition(StoolCondition.from(stoolCondition()))
                .build();
    }

}
```

## Stream toList 메서드 지원
***
Stream.toList() 기능은 JDK 16부터 공개되었습니다. 기존의 collect(Collectors.toList()). collect(Collectors.toList()) 문법을 toList() 메서드 하나로 줄여서 더 간결해집니다. 사용 예시는 다음과 같습니다.

```java
public record BreedsResponses(List<BreedsResponse> breeds) {

    public static BreedsResponses from(List<Breeds> breeds) {
        return new BreedsResponses(
                breeds.stream()
                        .map(breed -> new BreedsResponse(breed.getId(), breed.getName()))
                        .toList()
        );
    }

    public record BreedsResponse(long id, String name) {

    }

}
```

한가지 걸리는점은 collect(Collectors.toList())와 toList()의 반환 값 구현 방법이 다르다는 것인데, 전자는 수정이 가능하며, 후자는 수정이 불가능합니다.

하지만 저희 팀에서는 persentation 레이어가 반환된 컬렉션에 대해서 값을 수정하지 않도록 논의가 이어졌기에, 기존의 collect(Collectors.toUnmodifiableList())를 대체할 수 있습니다.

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
