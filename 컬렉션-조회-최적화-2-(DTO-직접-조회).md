<p>
💡 <strong>OrderRepository와 OrderQueryRepository 분리</strong></p>
<p>일반 레포지토리와 조회용 레포지토리를 구분하는 이유는 다음과 같다.</p>
<ul>
<li>OrderRepository
<ul>
<li>Order 엔티티 조회 시 사용</li>
<li>핵심 비즈니스 로직 처리하기 위한 레포지토리</li>
</ul>
</li>
<li>OrderQueryRepository
<ul>
<li>클라이언트 화면과 의존관계가 있는 경우 사용</li>
<li>주로 DTO를 직접 조회할 때 사용
</li>
</ul>
</li>
</ul>
<h1>DTO 직접 조회</h1>
<p>컬렉션을 DTO로 직접 조회하기 위해서는, <strong>DTO에 포함된 컬렉션 수 만큼 추가로 쿼리를 작성</strong>해야 한다. 하나의 <strong>컬렉션마다 쿼리를 작성한 뒤에 합치는 과정</strong>이 필요하다.</p>
<p>컬렉션이 포함된 DTO를 쿼리로 직접 조회하기 위해서는, 쿼리를 나눠서 작성해야 한다. 아래와 같이 <code>OrderQueryDto</code>가 있고, 그 안에 <code>OrderItemQueryDto</code>가 있다고 가정해보자.</p>
<pre><code class="language-java">
@Data
public class OrderQueryDto {
    private Long orderId;
    private String name;
    private LocalDateTime orderDate;
    private OrderStatus orderStatus;
    private Address address;
    private List<OrderItemQueryDto> orderItems;

    public OrderQueryDto(Long orderId, String name, LocalDateTime orderDate, OrderStatus orderStatus, Address address) {
        this.orderId = orderId;
        this.name = name;
        this.orderDate = orderDate;
        this.orderStatus = orderStatus;
        this.address = address;
    }
}
</code></pre>
<pre><code class="language-java">
@Data
public class OrderItemQueryDto {
    private Long orderId;
    private String itemName;
    private int orderPrice;
    private int count;

    public OrderItemQueryDto(Long orderId, String itemName, int orderPrice, int count) {
        this.orderId = orderId;
        this.itemName = itemName;
        this.orderPrice = orderPrice;
        this.count = count;
    }
}
</code></pre>
<p>이에 대한 쿼리를 작성하기 위해서는 우선 x-to-one 관계의 데이터를 추출해온다. 이 쿼리로 인해 <code>orderItems</code>를 제외한 모든 데이터를 가져오게 된다.</p>
<pre><code class="language-java">private List<OrderQueryDto> findOrders() {
    return em.createQuery(
        "select new jpabook.jpashop.repository.order.query.OrderQueryDto(o.id, m.name, o.orderDate, o.status, d.address) " +
                " from Order o " +
                " join o.member m " +
                " join o.delivery d", **OrderQueryDto.class**
    ).getResultList();
}
</code></pre>
<p>이렇게 추출한 데이터에서 <code>orderItem</code>에 대한 정보도 가져오려고 한다. 그렇다면 한번 더 쿼리를 작성한다. 이렇게 작성한 쿼리는 파라미터를 이용해서 오직 <code>orderItems</code>에 대한 정보만 가져오게 된다.</p>
<pre><code class="language-java">private List<OrderItemQueryDto> findOrderItems(Long orderId) {
    return em.createQuery(
        &quot;select new jpabook.jpashop.repository.order.query.OrderItemQueryDto(oi.order.id, i.name, oi.orderPrice, oi.count) &quot; +
                &quot;from OrderItem oi &quot;+
                &quot;join oi.item i &quot;+
                &quot;where oi.order.id = :orderId&quot;,**OrderItemQueryDto.class**)
        .setParameter(&quot;orderId&quot;, orderId)
        .getResultList();
}
</code></pre>
<p>이렇게 만들어진 두 개의 쿼리를 합쳐서 반환하면 원하는 DTO를 조회할 수 있다.</p>
<pre><code class="language-java">public List<OrderQueryDto> findOrderQueryDtos() {
    List<OrderQueryDto> result = **findOrders**(); // 1번
		
		// 2번
    result.forEach(o -> {
        List<OrderItemQueryDto> orderItems = **findOrderItems**(o.getOrderId());
        o.setOrderItems(orderItems);
    });

    return result;
}
</code></pre>
<p>그러나 이렇게 조회하게 될 경우에도 N+1 문제를 피해갈 수 없다. 원하는 쿼리는 하나지만 총 1+N번의 쿼리를 실행하게 되기 때문이다.</p>

Order-Member-Delivery | x-to-one 한번에 쿼리
-- | --
OrderItem 1 | 컬렉션의 첫번째 원소 쿼리
OrderItem 2 | 컬렉션의 두번째 원소 쿼리


<h2><strong>Collectors.groupingBy(…)</strong></h2>
<p>
💡 스트림의 요소를 그룹화한다. (…) 안에 들어가는 값을 기준으로 그룹화한다.</p>
<p></p>
<p>아래의 코드에서는 orderId를 기준으로 그룹화한다.</p>
<p>예를 들어 orderId가 1인 OrderItem이 두 개 있다면 Map<1L, List<OrderItemQueryDto>> 가 된다.</p>
<pre><code class="language-java">
Map<Long, List<OrderItemQueryDto>> orderItemMap = orderItems.stream()
  .collect(Collectors.groupingBy(orderItemQueryDto -> orderItemQueryDto.getOrderId()));
</code></pre>
<h2>정리</h2>
<ul>
<li>합치는 메서드 1번, 컬렉션 1번 쿼리 실행</li>
<li>x-to-one 관계 먼저 조회.
<ul>
<li>여기서 얻은 식별자 orderId로 x-to-Many 관계인 <code>orderItem</code>을 한꺼번에 조회</li>
</ul>
</li>
<li>Map을 사용해서 매칭 성능 향상
<ul>
<li>key 기준으로 그룹화</li>
<li>key로 매핑</li>
</ul>
</li>
</ul>
<h1>DTO 직접 조회 - 플랫 데이터 최적화</h1>
<p>DTO에 있던 컬렉션을 플랫한 데이터로 변환환 뒤에 쿼리가 아닌 코드를 이용해서 원하는 API 스펙으로 변경하는 방법이다.</p>
<pre><code class="language-java">@Data
@EqualsAndHashCode(of=&quot;orderId&quot;)
public class OrderQueryDto {
</code></pre>
<pre><code class="language-java">@Data
public class **OrderFlatDto** {
    private Long orderId;
    private String name;
    private LocalDateTime orderDate;
    private OrderStatus orderStatus;
    private Address address;

    private String itemName;
    private int orderPrice;
    private int count;
}
</code></pre>
<pre><code class="language-java">@GetMapping(&quot;/api/v6/orders&quot;)
public List&lt;OrderQueryDto&gt; ordersV6() {
    List&lt;OrderFlatDto&gt; flats = orderQueryRepository.findAllByDto_flat();
    return flats.stream()
            .collect(Collectors.groupingBy(o-&gt;new OrderQueryDto(o.getOrderId(), o.getName(), o.getOrderDate(), o.getOrderStatus(),o.getAddress()),
                    mapping(o-&gt;new OrderItemQueryDto(o.getOrderId(), o.getItemName(), o.getOrderPrice(), o.getCount()), toList())
            )).entrySet().stream()
            .map(e-&gt;new OrderQueryDto(e.getKey().getOrderId(), e.getKey().getName(), e.getKey().getOrderDate(), e.getKey().getOrderStatus(), e.getKey().getAddress(), e.getValue()))
            .collect(toList());
}
</code></pre>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/53573672-bcc5-4c6a-a964-a0b17ea60828/b5ad251a-e3cf-4dcb-bc7d-990bd4c01db1/Untitled.png" alt="Untitled"></p>
<h2>정리</h2>
<ul>
<li>쿼리는 단 한번 나감</li>
<li>조인으로 인해 DB에서 어플리케이션에 전달하는 데이터에 중복 데이터가 추가됨
<ul>
<li>→ 상황에 따라 v5보다 더 느릴 수 있음</li>
</ul>
</li>
<li>어플리케이션에서 추가 작업이 큼</li>
<li>페이징 불가능</li>
</ul>
<h1>API 개발 고급 정리</h1>
<ul>
<li><strong>엔티티 조회</strong>
<ul>
<li>엔티티를 조회해서 그대로 반환 (v1)</li>
<li>엔티티 조회 후 DTO로 변환 (v2)</li>
<li>페치 조인으로 쿼리 수 최적화 (v3)</li>
<li>컬렉션 페이징과 한계 돌파 (v3.1)
<ul>
<li>컬렉션은 페치 조인 시 페이징 불가능</li>
<li>toOne 관계는 페치 조인으로 쿼리 수 최적화</li>
<li>컬렉션은 페치 조인 대신 지연 로딩 유지, default_batch_fetch_size 사용</li>
</ul>
</li>
</ul>
</li>
<li><strong>DTO 직접 조회</strong>
<ul>
<li>JPA에서 DTO 직접 조회 (v4)</li>
<li>컬렉션 조회 최적화
<ul>
<li>일대다 관계 컬렉션은 in 절 활용해서 메모리에 미리 조회해서 최적화(v5)</li>
</ul>
</li>
<li>플랫 데이터 최적화
<ul>
<li>join 결과 그대로 조회 후 어플리케이션에서 원하는 모양으로 직접 변환 (v6)</li>
</ul>
</li>
</ul>
</li>
</ul>
<p><strong>권장 순서</strong></p>
<ol>
<li>엔티티 조회 방식으로 우선 접근
<ol>
<li>페치 조인으로 쿼리 수 최적화</li>
<li>컬렉션 최적화
<ol>
<li>페이징 필요o → default_batch_fetch_size</li>
<li>페이징 필요x → 페치 조인 사용</li>
</ol>
</li>
</ol>
</li>
<li>엔티티 조회 방식으로 해결 안 되면 DTO 조회 방식 사용</li>
<li>DTO 조회 방식으로 해결 안 되면 NativeSQL or 스프링 jdbcTemplate</li>
</ol>
<p>
💡 엔티티 조회 방식은 페치 조인이나 <code>default_batch_fetch_size</code> 같이 코드를 거의 수정하지 않고 옵션만 약간 변경해서 다양한 성능 최적화를 시도할 수 있다.
반면에 DTO를 직접 조회하는 방식은 성능을 최적화 하거나 성능 최적화 방식을 변경할 때 많은 코드를 변경해야 한다.
그걸로도 해결 안 되는 부분은 캐싱으로 해결하는게 좋음
*엔티티는 직접 캐싱하면 안 된다. 캐시는 무조건 DTO로 변환해서 DTO를 캐시해야 한다.</p>
<p></p>
<h1>소감</h1>
<p>실전 프로젝트에는 엔티티가 정말 무수히 많을텐데 내가 잘 적용할 수 있을까 하는 걱정과 동시에 각 엔티티 간의 연관관계 파악을 잘 해야겠다는 생각이 들었습니다.</p>
<p>다양한 프로젝트 경험하면서 실전으로 익히며 오늘 배운 내용을 되새겼으면 좋겠습니다. ORM 강의에서 배운 내용이 정말 중요해보이는데, 기억이 많이 흐릿해져서 복습하면 좋을 것 같습니다.</p>