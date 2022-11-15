### Login Service
- [kakao login api](https://developers.kakao.com/docs/latest/ko/kakaologin/common)
    - [restTemplate로 구현](https://mangchhe.github.io/springboot/2021/07/18/SpringKakaoLogin/)
    - [HttpURLConnect으로 구현](https://suyeoniii.tistory.com/79)
    - [현재 프로젝트 WebClient로 구현](https://velog.io/@rnqhstlr2297/Spring-Security%EC%99%80-JWT%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%9C-Soical-Login-%EA%B5%AC%ED%98%84-refresh-%ED%86%A0%ED%81%B0-%EA%B4%80%EB%A6%AC)

- JWT 사용
    - [JWT](https://potent-stop-a1b.notion.site/JWT-85a107dc49c94b05a6aa8736730b4f2c)

- 카카오 API 동작 흐름

![image](https://user-images.githubusercontent.com/66519915/185758198-d5ec3506-ded7-4f50-a1d2-2e2dd94f9e2d.png)

- 프로젝트 로그인 전체적인 흐름
![image](https://user-images.githubusercontent.com/66519915/186954409-ee8b7290-c2f7-4a7a-9913-ee79c241f40f.png)



### Stall Service

- 연관 관계 JpaRepository 검색  
 findby를 FK로 조회하는 경우 정해진 규칙에 따라 메소드명으로 작성해야 한다. 이러한 규칙을 알지 못해서 findby할 때 원하는 값이 나오지 않았음  
>findBy + {fk를 관리하는 entity의 필드명에서 첫글자를 대문자} + _ + {fk entity의 식별자 필드명에서 첫 글자를 대문자}  
 
[findby 외래키 조회 참고](https://pooney.tistory.com/83) 
 
***  
- JPA Null 처리  
단일 entity가 아닌 List로 받는 객체의 경우, null이 아닌 Empty List가 내려온다. 그래서 프로젝트를 진행하면서 if(객체==null) 값으로 DB에 값이 없으면 처리하도록 작성하였지만 에러가 표시되었다. 그래서 이를 해결하기 위해 JpaRepository에 findBy 리턴 값을 Optional로 바꾸고 null값이 아닌 .isEmpty를 이용해서 값이 비었는지를 확인하여 해결하였다.  
[JPA null 처리 참고](https://duooo-story.tistory.com/48)

***  
- JPA Update  
JPA Update를 할 때는 새로 생성할 때 처럼 똑같이 .save()가 사용되지만 JPA가 Insert와 Update를 구문하여 실행한다.  
[JPA Update 참고](https://brunch.co.kr/@anonymdevoo/37)

