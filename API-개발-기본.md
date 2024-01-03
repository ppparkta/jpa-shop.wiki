# 회원 등록 API

REST API는 다음과 같이 일반 컨트롤러 디렉토리를 생성하고 api 디렉토리를 따로 생성하는 경우가 많음. 아래와 같은 디렉토리 구조에서 간단한 회원생성 로직을 구현함.

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/53573672-bcc5-4c6a-a964-a0b17ea60828/66f7ca8c-9452-4434-9718-25de3e2e0f84/Untitled.png)

```java
public class Member {
    @Id @GeneratedValue
    @Column(name="member_id")
    private Long id;
		@NotEmpty
    private String name;
    @Embedded
    private Address address;
    @OneToMany(mappedBy = "member")
    private List<Order> orders = new ArrayList<>();
}
```

```java
@PostMapping("/api/v1/members")
public CreateMemberResponse saveMemberV1(@RequestBody @Valid Member member){
    Long id = memberService.join(member);
    return new CreateMemberResponse(id);
}
```

## API 스펙을 위한 DTO 생성

<aside>
💡 API를 위해 엔티티를 수정하게 되면 문제가 생길 수 있다. API 스펙을 위한 별도의 DTO를 만들어야 한다.

</aside>

→ 하나의 도메인이 여러 곳에서 사용될 수 있기 때문에 DTO를 만들어서 사용해야 한다.

**<장점>**

1. 도메인이 변경돼도 API 스펙이 변하지 않는다.
2. API 마다 필요한 스펙이 다른데, DTO에 따라서 해당 스펙을 넣을 수 있다. → 유지보수에 장점이 있다.

```java
@Data
public static class CreateMemberResponse{
    private Long id;

    public CreateMemberResponse(Long id) {
        this.id = id;
    }
}

@Data
public static class CreateMemberRequest {
		@NotEmpty
    private String name;

    public String getName() {
        return name;
    }
}
```

```java
@PostMapping("/api/v2/members")
public CreateMemberResponse saveMemberV2(
							@RequestBody @Valid CreateMemberRequest memberRequest) {

    Member member = new Member();
    member.setName(memberRequest.getName());

    Long id = memberService.join(member);
    return new CreateMemberResponse(id);
}
```

<aside>
💡 **API 마다 DTO를 새로 만들어주는 것이 좋다!**

</aside>

# 회원 수정 API

아래는 강의를 듣기 전에 작성한 코드이다. 

```java
@PutMapping("/api/v2/members/{memberId}")
public UpdateMemberResponse updateMemberV2(@PathVariable("memberId")Long id,
                                           @RequestBody @Valid UpdateMemberRequest request){
    memberService.update(id, request.getName());
    return new UpdateMemberResponse(id, request.getName());
}
```

## 커맨드와 쿼리 분리

강의를 수강한 뒤에 다시 작성해본 코드이다. update메서드에 커맨드와 쿼리를 분리하여 업데이트 커맨드만 작성했기 때문에, 컨트롤러에서 쿼리를 불러온다.

```java
@PutMapping("/api/v2/members/{memberId}")
public UpdateMemberResponse updateMemberV2(@PathVariable("memberId")Long id,
                                           @RequestBody @Valid UpdateMemberRequest request){
    memberService.update(id, request.getName());
    Member findMember = memberService.findMember(id);
    return new UpdateMemberResponse(findMember.getId(), findMember.getName());
}
```

→ 이러한 방식은 스타일일 뿐이다. 그러나 내가 기존에 짠 코드의 경우 쿼리 없이 사용자의 정보를 가져오기 때문에 구색 맞추기 식의 코드를 작성한건 아닐지 고민해볼 필요가 있다. 

# 회원 조회 API

```java
@GetMapping("/api/v1/members")
public List<Member> membersV1() {
    return memberService.findMembers();
}
```

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/53573672-bcc5-4c6a-a964-a0b17ea60828/bb43d872-dc0a-4f89-87ab-f09289a9bd47/Untitled.png)

응답 값으로 엔티티를 직접 반환함. 

- 엔티티의 모든 값이 노출됨
- 응답 스펙을 맞추기 위한 로직이 추가됨
- 엔티티가 변경되면 API 스펙이 변경됨

## 확장성을 고려한 리스트 처리

```java
@GetMapping("/api/v2/members")
public Result membersV2() {
    List<Member> findMembers = memberService.findMembers();
    List<MemberDto> collect = findMembers.stream()
            .map(m -> new MemberDto(m.getName()))
            .collect(Collectors.toList());
    return new Result(collect);
}

@Data
@AllArgsConstructor
static class Result<T> {
    private T data;
}
```

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/53573672-bcc5-4c6a-a964-a0b17ea60828/b65e20cc-9341-4c08-8e47-eedad7bd1980/Untitled.png)

<aside>
💡 리스트로 묶은 Dto를 그대로 반환하는 것이 아니라 **템플릿 함수를 만들어서 묶어 보내주는 것이 확장성 측면에서 훨씬 더 이득**임

</aside>

→ ex) count, sum 등…

여기서 작성한 예시에서는 리스트의 내용은 data라는 필드에 저장시키고, Result 클래스의 확장을 고려함

## 확장성 예시

```java
@GetMapping("/api/v2/members")
public Result membersV2() {
    List<Member> findMembers = memberService.findMembers();
    List<MemberDto> collect = findMembers.stream()
            .map(m -> new MemberDto(m.getName()))
            .collect(Collectors.toList());
    return new Result(collect.size(), collect);
}

@Data
@AllArgsConstructor
static class Result<T> {
    private int count;
    private T data;
}
```

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/53573672-bcc5-4c6a-a964-a0b17ea60828/acedb5c4-efeb-4fb3-a613-debb568e4fe6/Untitled.png)