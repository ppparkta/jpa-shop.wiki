<h1>엔티티 직접 노출</h1>
<p>지연로딩으로 인해 연관된 엔티티가 <strong>프록시 객체로 호출</strong>되었다. 프록시 객체에서 실제 데이터를 불러오기 위해서 다음과 같이 <strong>강제 초기화를 거친 뒤에 엔티티를 반환</strong>했다.</p>
<p>→ 이 경우에도 엔티티가 아니라 DTO를 반환하면 문제가 해결된다! 엔티티를 직접 노출하는 방식은 가급적 피해야 한다.</p>
<pre><code class="language-java">@GetMapping(&quot;/api/v1/orders&quot;)
public List&lt;Order&gt; ordersV1() {
    List&lt;Order&gt; all = orderRepository.findAll(new OrderSearch());
    for (Order order : all) {
        // x대일 관계 강제 초기화
        order.getMember().getName();
        order.getDelivery();
        // 일대다 관계 OrderItem 강제 초기화
        List&lt;OrderItem&gt; orderItems = order.getOrderItems();
        // Item 강제 초기화
        orderItems.stream().forEach(o-&gt;o.getItem().getName());
    }
    return all;
}
</code></pre>
<h3>프록시 객체 이슈</h3>
<p><code>문제</code></p>
<p><a href="http://localhost:8080/api/v1/orders">http://localhost:8080/api/v1/orders</a> api를 호출하면 다음과 같이 delivery 값이 null로 나오는 문제가 발생했다.</p>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/53573672-bcc5-4c6a-a964-a0b17ea60828/6e2fc1d8-ba0f-4551-af33-be2f80d3d737/Untitled.png" alt="Untitled"></p>
<p>
<code>원인</code> <br>
이 부분으로 인해 문제가 생겼다. delivery 부분이 Null로 나오는 문제였다.</p>
<pre><code class="language-java">order.getDelivery();
</code></pre>
<p><code>해결</code><br>
Address는 값타입이라서 프록시 객체여도 불러와질거라고 생각했는데, 클래스로 분리되어 있기 때문에 <strong>값타입 클래스도 그래프 탐색으로 강제초기화를 해야만 값이 제대로 불러와졌다.</strong></p>
<h1>엔티티 DTO 변환</h1>
<p>일대다 관계에서 엔티티를 DTO로 변환하기 위해서는 모든 속성을 DTO로 변경해야 한다. 아래의 코드를 작성했다.</p>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/53573672-bcc5-4c6a-a964-a0b17ea60828/5ba8dfca-9ed8-432a-ab02-c35fed50c67c/Untitled.png" alt="Untitled"></p>
<pre><code class="language-java">@GetMapping(&quot;/api/v2/orders&quot;)
public List&lt;OrderDto&gt; ordersV2() {
    List&lt;Order&gt; orders = orderRepository.findAll(new OrderSearch());
    List&lt;OrderDto&gt; collect = orders.stream()
            .map(order -&gt; new OrderDto(order))
            .collect(Collectors.toList());
    return collect;
}

@Data
static class OrderDto{
    private Long orderId;
    private String name;
    private LocalDateTime orderDate;
    private OrderStatus orderStatus;
    private Address address;
    private List&lt;OrderItem&gt; orderItems;
    public OrderDto(Order order) {
        orderId = order.getId();
        name = order.getMember().getName();
        orderDate = order.getOrderDate();
        orderStatus = order.getStatus();
        address = order.getDelivery().getAddress();
        order.getOrderItems().stream().forEach(oi-&gt;oi.getItem().getName());
        orderItems = order.getOrderItems();
    }
}
</code></pre>
<p>이 코드에 문제가 있었다. <strong>OrderDto 내에 OrderItem 엔티티가 그대로 들어가는 점</strong>이었다. 엔티티를 DTO로 바꿀 때 엔티티와 DTO의 연결을 모두 끊고 단독으로 만들어야 한다. DTO안에 엔티티가 들어가 있다면 Dto로 만들어도 여전히 엔티티가 변경될 때 api 스펙이 변경될 우려가 있다.</p>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/53573672-bcc5-4c6a-a964-a0b17ea60828/61369674-baa7-4e08-acbe-ec9b9685e754/Untitled.png" alt="Untitled"></p>
<pre><code class="language-java">@GetMapping(&quot;/api/v2/orders&quot;)
public List&lt;OrderDto&gt; ordersV2() {
    List&lt;Order&gt; orders = orderRepository.findAll(new OrderSearch());
    List&lt;OrderDto&gt; collect = orders.stream()
            .map(order -&gt; new OrderDto(order))
            .collect(Collectors.toList());
    return collect;
}

@Data
static class OrderDto{
    private Long orderId;
    private String name;
    private LocalDateTime orderDate;
    private OrderStatus orderStatus;
    private Address address;
    private List&lt;OrderItemDto&gt; orderItems;
    public OrderDto(Order order) {
        orderId = order.getId();
        name = order.getMember().getName();
        orderDate = order.getOrderDate();
        orderStatus = order.getStatus();
        address = order.getDelivery().getAddress();
        List&lt;OrderItemDto&gt; orderItemDtos = order.getOrderItems().stream()
                .map(oi-&gt; new OrderItemDto(oi))
                .collect(Collectors.toList());
        orderItems = orderItemDtos;
    }
}

@Data
static class OrderItemDto {
    private String itemName;
    private int orderPrice;
    private int count;

    public OrderItemDto(OrderItem oi) {
        itemName = oi.getItem().getName();
        orderPrice = oi.getOrderPrice();
        count = oi.getCount();
    }
}
</code></pre>
<p>수정 후 <strong>OrderItem도 DTO로 만들었다</strong>. OrderItem 안에 있는 Item 정보는 필요한 것만 뽑아내어 기존 api보다 간결한 결과물을 만들었다.</p>
<p>이렇게 만들어진 API가 호출될 때 실행되는 쿼리는 다음과 같다.</p>
<ul>
<li>
<p>하이버네이트 로그</p>
<pre><code class="language-java">2023-12-31 16:14:27.885 DEBUG 27384 --- [nio-8080-exec-2] org.hibernate.SQL                        : 
    select
        order0_.order_id as order_id1_6_,
        order0_.delivery_id as delivery4_6_,
        order0_.member_id as member_i5_6_,
        order0_.order_date as order_da2_6_,
        order0_.status as status3_6_ 
    from
        orders order0_ 
    inner join
        member member1_ 
            on order0_.member_id=member1_.member_id limit ?
Hibernate: 
    select
        order0_.order_id as order_id1_6_,
        order0_.delivery_id as delivery4_6_,
        order0_.member_id as member_i5_6_,
        order0_.order_date as order_da2_6_,
        order0_.status as status3_6_ 
    from
        orders order0_ 
    inner join
        member member1_ 
            on order0_.member_id=member1_.member_id limit ?
2023-12-31 16:14:27.888 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([order_id1_6_] : [BIGINT]) - [4]
2023-12-31 16:14:27.889 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([delivery4_6_] : [BIGINT]) - [5]
2023-12-31 16:14:27.889 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([member_i5_6_] : [BIGINT]) - [1]
2023-12-31 16:14:27.890 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([order_da2_6_] : [TIMESTAMP]) - [2023-12-31T16:14:23.270207]
2023-12-31 16:14:27.890 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([status3_6_] : [VARCHAR]) - [ORDER]
2023-12-31 16:14:27.890 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([order_id1_6_] : [BIGINT]) - [11]
2023-12-31 16:14:27.890 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([delivery4_6_] : [BIGINT]) - [12]
2023-12-31 16:14:27.890 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([member_i5_6_] : [BIGINT]) - [8]
2023-12-31 16:14:27.890 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([order_da2_6_] : [TIMESTAMP]) - [2023-12-31T16:14:23.294523]
2023-12-31 16:14:27.890 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([status3_6_] : [VARCHAR]) - [ORDER]
2023-12-31 16:14:27.895 TRACE 27384 --- [nio-8080-exec-2] org.hibernate.type.CollectionType        : Created collection wrapper: [jpabook.jpashop.domain.Order.orderItems#4]
2023-12-31 16:14:27.895 TRACE 27384 --- [nio-8080-exec-2] org.hibernate.type.CollectionType        : Created collection wrapper: [jpabook.jpashop.domain.Order.orderItems#11]
2023-12-31 16:14:27.898 DEBUG 27384 --- [nio-8080-exec-2] org.hibernate.SQL                        : 
    select
        member0_.member_id as member_i1_4_0_,
        member0_.city as city2_4_0_,
        member0_.street as street3_4_0_,
        member0_.zipcode as zipcode4_4_0_,
        member0_.name as name5_4_0_ 
    from
        member member0_ 
    where
        member0_.member_id=?
Hibernate: 
    select
        member0_.member_id as member_i1_4_0_,
        member0_.city as city2_4_0_,
        member0_.street as street3_4_0_,
        member0_.zipcode as zipcode4_4_0_,
        member0_.name as name5_4_0_ 
    from
        member member0_ 
    where
        member0_.member_id=?
2023-12-31 16:14:27.898 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicBinder      : binding parameter [1] as [BIGINT] - [1]
2023-12-31 16:14:27.900 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([city2_4_0_] : [VARCHAR]) - [서울]
2023-12-31 16:14:27.900 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([street3_4_0_] : [VARCHAR]) - [1]
2023-12-31 16:14:27.900 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([zipcode4_4_0_] : [VARCHAR]) - [1111]
2023-12-31 16:14:27.900 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([name5_4_0_] : [VARCHAR]) - [userA]
2023-12-31 16:14:27.900 TRACE 27384 --- [nio-8080-exec-2] org.hibernate.type.CollectionType        : Created collection wrapper: [jpabook.jpashop.domain.Member.orders#1]
2023-12-31 16:14:27.900 DEBUG 27384 --- [nio-8080-exec-2] org.hibernate.SQL                        : 
    select
        delivery0_.delivery_id as delivery1_2_0_,
        delivery0_.city as city2_2_0_,
        delivery0_.street as street3_2_0_,
        delivery0_.zipcode as zipcode4_2_0_,
        delivery0_.status as status5_2_0_ 
    from
        delivery delivery0_ 
    where
        delivery0_.delivery_id=?
Hibernate: 
    select
        delivery0_.delivery_id as delivery1_2_0_,
        delivery0_.city as city2_2_0_,
        delivery0_.street as street3_2_0_,
        delivery0_.zipcode as zipcode4_2_0_,
        delivery0_.status as status5_2_0_ 
    from
        delivery delivery0_ 
    where
        delivery0_.delivery_id=?
2023-12-31 16:14:27.901 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicBinder      : binding parameter [1] as [BIGINT] - [5]
2023-12-31 16:14:27.901 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([city2_2_0_] : [VARCHAR]) - [서울]
2023-12-31 16:14:27.901 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([street3_2_0_] : [VARCHAR]) - [1]
2023-12-31 16:14:27.901 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([zipcode4_2_0_] : [VARCHAR]) - [1111]
2023-12-31 16:14:27.901 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([status5_2_0_] : [VARCHAR]) - [null]
2023-12-31 16:14:27.902 DEBUG 27384 --- [nio-8080-exec-2] org.hibernate.SQL                        : 
    select
        orderitems0_.order_id as order_id5_5_0_,
        orderitems0_.order_item_id as order_it1_5_0_,
        orderitems0_.order_item_id as order_it1_5_1_,
        orderitems0_.count as count2_5_1_,
        orderitems0_.item_id as item_id4_5_1_,
        orderitems0_.order_id as order_id5_5_1_,
        orderitems0_.order_price as order_pr3_5_1_ 
    from
        order_item orderitems0_ 
    where
        orderitems0_.order_id=?
Hibernate: 
    select
        orderitems0_.order_id as order_id5_5_0_,
        orderitems0_.order_item_id as order_it1_5_0_,
        orderitems0_.order_item_id as order_it1_5_1_,
        orderitems0_.count as count2_5_1_,
        orderitems0_.item_id as item_id4_5_1_,
        orderitems0_.order_id as order_id5_5_1_,
        orderitems0_.order_price as order_pr3_5_1_ 
    from
        order_item orderitems0_ 
    where
        orderitems0_.order_id=?
2023-12-31 16:14:27.903 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicBinder      : binding parameter [1] as [BIGINT] - [4]
2023-12-31 16:14:27.905 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([order_it1_5_1_] : [BIGINT]) - [6]
2023-12-31 16:14:27.905 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([count2_5_1_] : [INTEGER]) - [1]
2023-12-31 16:14:27.905 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([item_id4_5_1_] : [BIGINT]) - [2]
2023-12-31 16:14:27.905 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([order_id5_5_1_] : [BIGINT]) - [4]
2023-12-31 16:14:27.905 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([order_pr3_5_1_] : [INTEGER]) - [10000]
2023-12-31 16:14:27.905 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([order_id5_5_0_] : [BIGINT]) - [4]
2023-12-31 16:14:27.905 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([order_it1_5_0_] : [BIGINT]) - [6]
2023-12-31 16:14:27.905 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([order_it1_5_1_] : [BIGINT]) - [7]
2023-12-31 16:14:27.905 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([count2_5_1_] : [INTEGER]) - [2]
2023-12-31 16:14:27.905 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([item_id4_5_1_] : [BIGINT]) - [3]
2023-12-31 16:14:27.905 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([order_id5_5_1_] : [BIGINT]) - [4]
2023-12-31 16:14:27.905 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([order_pr3_5_1_] : [INTEGER]) - [20000]
2023-12-31 16:14:27.905 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([order_id5_5_0_] : [BIGINT]) - [4]
2023-12-31 16:14:27.906 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([order_it1_5_0_] : [BIGINT]) - [7]
2023-12-31 16:14:27.906 DEBUG 27384 --- [nio-8080-exec-2] org.hibernate.SQL                        : 
    select
        item0_.item_id as item_id2_3_0_,
        item0_.name as name3_3_0_,
        item0_.price as price4_3_0_,
        item0_.stock_quantity as stock_qu5_3_0_,
        item0_.artist as artist6_3_0_,
        item0_.etc as etc7_3_0_,
        item0_.author as author8_3_0_,
        item0_.isbn as isbn9_3_0_,
        item0_.actor as actor10_3_0_,
        item0_.director as directo11_3_0_,
        item0_.dtype as dtype1_3_0_ 
    from
        item item0_ 
    where
        item0_.item_id=?
Hibernate: 
    select
        item0_.item_id as item_id2_3_0_,
        item0_.name as name3_3_0_,
        item0_.price as price4_3_0_,
        item0_.stock_quantity as stock_qu5_3_0_,
        item0_.artist as artist6_3_0_,
        item0_.etc as etc7_3_0_,
        item0_.author as author8_3_0_,
        item0_.isbn as isbn9_3_0_,
        item0_.actor as actor10_3_0_,
        item0_.director as directo11_3_0_,
        item0_.dtype as dtype1_3_0_ 
    from
        item item0_ 
    where
        item0_.item_id=?
2023-12-31 16:14:27.906 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicBinder      : binding parameter [1] as [BIGINT] - [2]
2023-12-31 16:14:27.907 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([dtype1_3_0_] : [VARCHAR]) - [B]
2023-12-31 16:14:27.907 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([name3_3_0_] : [VARCHAR]) - [JPA1 BOOK]
2023-12-31 16:14:27.907 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([price4_3_0_] : [INTEGER]) - [10000]
2023-12-31 16:14:27.907 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([stock_qu5_3_0_] : [INTEGER]) - [99]
2023-12-31 16:14:27.907 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([author8_3_0_] : [VARCHAR]) - [null]
2023-12-31 16:14:27.907 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([isbn9_3_0_] : [VARCHAR]) - [null]
2023-12-31 16:14:27.907 TRACE 27384 --- [nio-8080-exec-2] org.hibernate.type.CollectionType        : Created collection wrapper: [jpabook.jpashop.domain.item.Item.categories#2]
2023-12-31 16:14:27.907 DEBUG 27384 --- [nio-8080-exec-2] org.hibernate.SQL                        : 
    select
        item0_.item_id as item_id2_3_0_,
        item0_.name as name3_3_0_,
        item0_.price as price4_3_0_,
        item0_.stock_quantity as stock_qu5_3_0_,
        item0_.artist as artist6_3_0_,
        item0_.etc as etc7_3_0_,
        item0_.author as author8_3_0_,
        item0_.isbn as isbn9_3_0_,
        item0_.actor as actor10_3_0_,
        item0_.director as directo11_3_0_,
        item0_.dtype as dtype1_3_0_ 
    from
        item item0_ 
    where
        item0_.item_id=?
Hibernate: 
    select
        item0_.item_id as item_id2_3_0_,
        item0_.name as name3_3_0_,
        item0_.price as price4_3_0_,
        item0_.stock_quantity as stock_qu5_3_0_,
        item0_.artist as artist6_3_0_,
        item0_.etc as etc7_3_0_,
        item0_.author as author8_3_0_,
        item0_.isbn as isbn9_3_0_,
        item0_.actor as actor10_3_0_,
        item0_.director as directo11_3_0_,
        item0_.dtype as dtype1_3_0_ 
    from
        item item0_ 
    where
        item0_.item_id=?
2023-12-31 16:14:27.907 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicBinder      : binding parameter [1] as [BIGINT] - [3]
2023-12-31 16:14:27.908 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([dtype1_3_0_] : [VARCHAR]) - [B]
2023-12-31 16:14:27.908 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([name3_3_0_] : [VARCHAR]) - [JPA2 BOOK]
2023-12-31 16:14:27.908 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([price4_3_0_] : [INTEGER]) - [20000]
2023-12-31 16:14:27.908 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([stock_qu5_3_0_] : [INTEGER]) - [98]
2023-12-31 16:14:27.908 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([author8_3_0_] : [VARCHAR]) - [null]
2023-12-31 16:14:27.908 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([isbn9_3_0_] : [VARCHAR]) - [null]
2023-12-31 16:14:27.908 TRACE 27384 --- [nio-8080-exec-2] org.hibernate.type.CollectionType        : Created collection wrapper: [jpabook.jpashop.domain.item.Item.categories#3]
2023-12-31 16:14:27.908 DEBUG 27384 --- [nio-8080-exec-2] org.hibernate.SQL                        : 
    select
        member0_.member_id as member_i1_4_0_,
        member0_.city as city2_4_0_,
        member0_.street as street3_4_0_,
        member0_.zipcode as zipcode4_4_0_,
        member0_.name as name5_4_0_ 
    from
        member member0_ 
    where
        member0_.member_id=?
Hibernate: 
    select
        member0_.member_id as member_i1_4_0_,
        member0_.city as city2_4_0_,
        member0_.street as street3_4_0_,
        member0_.zipcode as zipcode4_4_0_,
        member0_.name as name5_4_0_ 
    from
        member member0_ 
    where
        member0_.member_id=?
2023-12-31 16:14:27.908 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicBinder      : binding parameter [1] as [BIGINT] - [8]
2023-12-31 16:14:27.909 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([city2_4_0_] : [VARCHAR]) - [진주]
2023-12-31 16:14:27.909 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([street3_4_0_] : [VARCHAR]) - [2]
2023-12-31 16:14:27.909 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([zipcode4_4_0_] : [VARCHAR]) - [1112]
2023-12-31 16:14:27.909 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([name5_4_0_] : [VARCHAR]) - [userB]
2023-12-31 16:14:27.909 TRACE 27384 --- [nio-8080-exec-2] org.hibernate.type.CollectionType        : Created collection wrapper: [jpabook.jpashop.domain.Member.orders#8]
2023-12-31 16:14:27.909 DEBUG 27384 --- [nio-8080-exec-2] org.hibernate.SQL                        : 
    select
        delivery0_.delivery_id as delivery1_2_0_,
        delivery0_.city as city2_2_0_,
        delivery0_.street as street3_2_0_,
        delivery0_.zipcode as zipcode4_2_0_,
        delivery0_.status as status5_2_0_ 
    from
        delivery delivery0_ 
    where
        delivery0_.delivery_id=?
Hibernate: 
    select
        delivery0_.delivery_id as delivery1_2_0_,
        delivery0_.city as city2_2_0_,
        delivery0_.street as street3_2_0_,
        delivery0_.zipcode as zipcode4_2_0_,
        delivery0_.status as status5_2_0_ 
    from
        delivery delivery0_ 
    where
        delivery0_.delivery_id=?
2023-12-31 16:14:27.909 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicBinder      : binding parameter [1] as [BIGINT] - [12]
2023-12-31 16:14:27.909 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([city2_2_0_] : [VARCHAR]) - [진주]
2023-12-31 16:14:27.909 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([street3_2_0_] : [VARCHAR]) - [2]
2023-12-31 16:14:27.909 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([zipcode4_2_0_] : [VARCHAR]) - [1112]
2023-12-31 16:14:27.909 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([status5_2_0_] : [VARCHAR]) - [null]
2023-12-31 16:14:27.910 DEBUG 27384 --- [nio-8080-exec-2] org.hibernate.SQL                        : 
    select
        orderitems0_.order_id as order_id5_5_0_,
        orderitems0_.order_item_id as order_it1_5_0_,
        orderitems0_.order_item_id as order_it1_5_1_,
        orderitems0_.count as count2_5_1_,
        orderitems0_.item_id as item_id4_5_1_,
        orderitems0_.order_id as order_id5_5_1_,
        orderitems0_.order_price as order_pr3_5_1_ 
    from
        order_item orderitems0_ 
    where
        orderitems0_.order_id=?
Hibernate: 
    select
        orderitems0_.order_id as order_id5_5_0_,
        orderitems0_.order_item_id as order_it1_5_0_,
        orderitems0_.order_item_id as order_it1_5_1_,
        orderitems0_.count as count2_5_1_,
        orderitems0_.item_id as item_id4_5_1_,
        orderitems0_.order_id as order_id5_5_1_,
        orderitems0_.order_price as order_pr3_5_1_ 
    from
        order_item orderitems0_ 
    where
        orderitems0_.order_id=?
2023-12-31 16:14:27.910 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicBinder      : binding parameter [1] as [BIGINT] - [11]
2023-12-31 16:14:27.910 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([order_it1_5_1_] : [BIGINT]) - [13]
2023-12-31 16:14:27.910 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([count2_5_1_] : [INTEGER]) - [1]
2023-12-31 16:14:27.910 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([item_id4_5_1_] : [BIGINT]) - [9]
2023-12-31 16:14:27.910 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([order_id5_5_1_] : [BIGINT]) - [11]
2023-12-31 16:14:27.910 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([order_pr3_5_1_] : [INTEGER]) - [10000]
2023-12-31 16:14:27.910 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([order_id5_5_0_] : [BIGINT]) - [11]
2023-12-31 16:14:27.910 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([order_it1_5_0_] : [BIGINT]) - [13]
2023-12-31 16:14:27.910 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([order_it1_5_1_] : [BIGINT]) - [14]
2023-12-31 16:14:27.910 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([count2_5_1_] : [INTEGER]) - [2]
2023-12-31 16:14:27.911 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([item_id4_5_1_] : [BIGINT]) - [10]
2023-12-31 16:14:27.911 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([order_id5_5_1_] : [BIGINT]) - [11]
2023-12-31 16:14:27.911 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([order_pr3_5_1_] : [INTEGER]) - [20000]
2023-12-31 16:14:27.911 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([order_id5_5_0_] : [BIGINT]) - [11]
2023-12-31 16:14:27.911 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([order_it1_5_0_] : [BIGINT]) - [14]
2023-12-31 16:14:27.911 DEBUG 27384 --- [nio-8080-exec-2] org.hibernate.SQL                        : 
    select
        item0_.item_id as item_id2_3_0_,
        item0_.name as name3_3_0_,
        item0_.price as price4_3_0_,
        item0_.stock_quantity as stock_qu5_3_0_,
        item0_.artist as artist6_3_0_,
        item0_.etc as etc7_3_0_,
        item0_.author as author8_3_0_,
        item0_.isbn as isbn9_3_0_,
        item0_.actor as actor10_3_0_,
        item0_.director as directo11_3_0_,
        item0_.dtype as dtype1_3_0_ 
    from
        item item0_ 
    where
        item0_.item_id=?
Hibernate: 
    select
        item0_.item_id as item_id2_3_0_,
        item0_.name as name3_3_0_,
        item0_.price as price4_3_0_,
        item0_.stock_quantity as stock_qu5_3_0_,
        item0_.artist as artist6_3_0_,
        item0_.etc as etc7_3_0_,
        item0_.author as author8_3_0_,
        item0_.isbn as isbn9_3_0_,
        item0_.actor as actor10_3_0_,
        item0_.director as directo11_3_0_,
        item0_.dtype as dtype1_3_0_ 
    from
        item item0_ 
    where
        item0_.item_id=?
2023-12-31 16:14:27.911 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicBinder      : binding parameter [1] as [BIGINT] - [9]
2023-12-31 16:14:27.911 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([dtype1_3_0_] : [VARCHAR]) - [B]
2023-12-31 16:14:27.912 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([name3_3_0_] : [VARCHAR]) - [SPRING1 BOOK]
2023-12-31 16:14:27.912 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([price4_3_0_] : [INTEGER]) - [20000]
2023-12-31 16:14:27.912 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([stock_qu5_3_0_] : [INTEGER]) - [199]
2023-12-31 16:14:27.912 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([author8_3_0_] : [VARCHAR]) - [null]
2023-12-31 16:14:27.912 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([isbn9_3_0_] : [VARCHAR]) - [null]
2023-12-31 16:14:27.912 TRACE 27384 --- [nio-8080-exec-2] org.hibernate.type.CollectionType        : Created collection wrapper: [jpabook.jpashop.domain.item.Item.categories#9]
2023-12-31 16:14:27.912 DEBUG 27384 --- [nio-8080-exec-2] org.hibernate.SQL                        : 
    select
        item0_.item_id as item_id2_3_0_,
        item0_.name as name3_3_0_,
        item0_.price as price4_3_0_,
        item0_.stock_quantity as stock_qu5_3_0_,
        item0_.artist as artist6_3_0_,
        item0_.etc as etc7_3_0_,
        item0_.author as author8_3_0_,
        item0_.isbn as isbn9_3_0_,
        item0_.actor as actor10_3_0_,
        item0_.director as directo11_3_0_,
        item0_.dtype as dtype1_3_0_ 
    from
        item item0_ 
    where
        item0_.item_id=?
Hibernate: 
    select
        item0_.item_id as item_id2_3_0_,
        item0_.name as name3_3_0_,
        item0_.price as price4_3_0_,
        item0_.stock_quantity as stock_qu5_3_0_,
        item0_.artist as artist6_3_0_,
        item0_.etc as etc7_3_0_,
        item0_.author as author8_3_0_,
        item0_.isbn as isbn9_3_0_,
        item0_.actor as actor10_3_0_,
        item0_.director as directo11_3_0_,
        item0_.dtype as dtype1_3_0_ 
    from
        item item0_ 
    where
        item0_.item_id=?
2023-12-31 16:14:27.912 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicBinder      : binding parameter [1] as [BIGINT] - [10]
2023-12-31 16:14:27.912 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([dtype1_3_0_] : [VARCHAR]) - [B]
2023-12-31 16:14:27.912 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([name3_3_0_] : [VARCHAR]) - [SPRING2 BOOK]
2023-12-31 16:14:27.912 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([price4_3_0_] : [INTEGER]) - [40000]
2023-12-31 16:14:27.912 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([stock_qu5_3_0_] : [INTEGER]) - [298]
2023-12-31 16:14:27.912 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([author8_3_0_] : [VARCHAR]) - [null]
2023-12-31 16:14:27.912 TRACE 27384 --- [nio-8080-exec-2] o.h.type.descriptor.sql.BasicExtractor   : extracted value ([isbn9_3_0_] : [VARCHAR]) - [null]
2023-12-31 16:14:27.912 TRACE 27384 --- [nio-8080-exec-2] org.hibernate.type.CollectionType        : Created collection wrapper: [jpabook.jpashop.domain.item.Item.categories#10]
</code></pre>
</li>
</ul>

Order | Order 조회 2개 반환
-- | --
Member1 | Order1에 대한 Member
Delivery1 | Order1에 대한 Delivery
OrderItems1 | Order1에 대한 OrderItem1
Item1 | OrderItem1에 대한 Item1
Item2 | OrderItem1에 대한 Item2
Member2 | Order2에 대한 Member
Delivery2 | Order2에 대한 Delivery
OrderItems2 | Order2에 대한 OrderItem2
Item3 | OrderItem2에 대한 Item3
Item4 | OrderItem2에 대한 Item4


<p>하나의 API를 호출하기 위해서 굉장히 많은 쿼리가 호출됐다. 이렇게 컬렉션을 조회하는 경우에는 어떻게 성능 최적화를 시킬 수 있을까?</p>
<h1>컬렉션에서 페치(fetch) 조인 최적화</h1>
<p>앞선 x대일 페치조인 최적화와 마찬가지로 <code>join fetch</code>를 사용하여 쿼리를 작성했다.</p>
<pre><code class="language-java">@GetMapping(&quot;/api/v3/orders&quot;)
public List&lt;OrderDto&gt; ordersV3() {
    List&lt;Order&gt; orders = orderRepository.**findAllWithItem()**;
    for (Order order : orders) {
        System.out.println(&quot;order ref = &quot;+ order + &quot; order id = &quot; + order.getId());
    }
    List&lt;OrderDto&gt; collect = orders.stream()
            .map(order -&gt; new OrderDto(order))
            .collect(Collectors.toList());
    return collect;
}
</code></pre>
<pre><code class="language-java">public List&lt;Order&gt; findAllWithItem() {
    return em.createQuery(
            &quot;select o from Order o &quot;+
                    &quot; join fetch o.member m &quot;+
                    &quot; join fetch o.delivery d &quot;+
                    &quot; join fetch o.orderItems oi &quot;+
                    &quot; join fetch oi.item i &quot;, Order.class
    ).getResultList();
}
</code></pre>
<h2>distinct</h2>
<h3>일대다 쿼리 시 중복된 데이터(객체) 발생</h3>
<p>그런데 이렇게 작성하면 <strong>Order객체 두개</strong>와 <strong>OrderItem 네개</strong>를 조인하기 때문에 테이블의 레코드 수가 총 네개가 나오게 된다. 따라서 <strong>Order 객체는 실제로 두 개지만 조회되는 횟수는 네 번</strong>이 된다.</p>
<pre><code class="language-sql">select * from orders;
select * from order_item;

select * from orders o
join order_item oi
on o.order_id = oi.order_id;
</code></pre>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/53573672-bcc5-4c6a-a964-a0b17ea60828/14e259d9-9ec4-433f-961d-13bedaf436c2/Untitled.png" alt="실제 데이터베이스에서 쿼리 입력 시 결과"></p>
<p>실제 데이터베이스에서 쿼리 입력 시 결과</p>
<p>위의 그림에서 마지막 표를 보면 ORDER_ID 4와 11이 각 두번 씩 호출된 것을 확인할 수 있다.</p>
<ul>
<li>
<p>하이버네이트 로그</p>
<pre><code class="language-sql">2023-12-31 16:38:19.620 DEBUG 30532 --- [nio-8080-exec-2] org.hibernate.SQL                        : 
select
    order0_.order_id as order_id1_6_0_,
    member1_.member_id as member_i1_4_1_,
    delivery2_.delivery_id as delivery1_2_2_,
    orderitems3_.order_item_id as order_it1_5_3_,
    item4_.item_id as item_id2_3_4_,
    order0_.delivery_id as delivery4_6_0_,
    order0_.member_id as member_i5_6_0_,
    order0_.order_date as order_da2_6_0_,
    order0_.status as status3_6_0_,
    member1_.city as city2_4_1_,
    member1_.street as street3_4_1_,
    member1_.zipcode as zipcode4_4_1_,
    member1_.name as name5_4_1_,
    delivery2_.city as city2_2_2_,
    delivery2_.street as street3_2_2_,
    delivery2_.zipcode as zipcode4_2_2_,
    delivery2_.status as status5_2_2_,
    orderitems3_.count as count2_5_3_,
    orderitems3_.item_id as item_id4_5_3_,
    orderitems3_.order_id as order_id5_5_3_,
    orderitems3_.order_price as order_pr3_5_3_,
    orderitems3_.order_id as order_id5_5_0__,
    orderitems3_.order_item_id as order_it1_5_0__,
    item4_.name as name3_3_4_,
    item4_.price as price4_3_4_,
    item4_.stock_quantity as stock_qu5_3_4_,
    item4_.artist as artist6_3_4_,
    item4_.etc as etc7_3_4_,
    item4_.author as author8_3_4_,
    item4_.isbn as isbn9_3_4_,
    item4_.actor as actor10_3_4_,
    item4_.director as directo11_3_4_,
    item4_.dtype as dtype1_3_4_ 
from
    orders order0_ 
inner join
    member member1_ 
        on order0_.member_id=member1_.member_id 
inner join
    delivery delivery2_ 
        on order0_.delivery_id=delivery2_.delivery_id 
inner join
    order_item orderitems3_ 
        on order0_.order_id=orderitems3_.order_id 
inner join
    item item4_ 
        on orderitems3_.item_id=item4_.item_id
Hibernate: 
select
    order0_.order_id as order_id1_6_0_,
    member1_.member_id as member_i1_4_1_,
    delivery2_.delivery_id as delivery1_2_2_,
    orderitems3_.order_item_id as order_it1_5_3_,
    item4_.item_id as item_id2_3_4_,
    order0_.delivery_id as delivery4_6_0_,
    order0_.member_id as member_i5_6_0_,
    order0_.order_date as order_da2_6_0_,
    order0_.status as status3_6_0_,
    member1_.city as city2_4_1_,
    member1_.street as street3_4_1_,
    member1_.zipcode as zipcode4_4_1_,
    member1_.name as name5_4_1_,
    delivery2_.city as city2_2_2_,
    delivery2_.street as street3_2_2_,
    delivery2_.zipcode as zipcode4_2_2_,
    delivery2_.status as status5_2_2_,
    orderitems3_.count as count2_5_3_,
    orderitems3_.item_id as item_id4_5_3_,
    orderitems3_.order_id as order_id5_5_3_,
    orderitems3_.order_price as order_pr3_5_3_,
    orderitems3_.order_id as order_id5_5_0__,
    orderitems3_.order_item_id as order_it1_5_0__,
    item4_.name as name3_3_4_,
    item4_.price as price4_3_4_,
    item4_.stock_quantity as stock_qu5_3_4_,
    item4_.artist as artist6_3_4_,
    item4_.etc as etc7_3_4_,
    item4_.author as author8_3_4_,
    item4_.isbn as isbn9_3_4_,
    item4_.actor as actor10_3_4_,
    item4_.director as directo11_3_4_,
    item4_.dtype as dtype1_3_4_ 
from
    orders order0_ 
inner join
    member member1_ 
        on order0_.member_id=member1_.member_id 
inner join
    delivery delivery2_ 
        on order0_.delivery_id=delivery2_.delivery_id 
inner join
    order_item orderitems3_ 
        on order0_.order_id=orderitems3_.order_id 
inner join
    item item4_ 
        on orderitems3_.item_id=item4_.item_id
</code></pre>
</li>
</ul>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/53573672-bcc5-4c6a-a964-a0b17ea60828/26b9cf63-b099-4995-a22f-298950eac931/Untitled.png" alt="Untitled"></p>
<p>더군다나 주소를 확인해보면 중복된 두 객체가 주소까지 일치하는 완전히 같은 객체인 것을 확인할 수 있다.</p>
<h3>데이터 중복 시 distinct 적용하기</h3>
<p>
📌 데이터베이스의 특성으로 인해 쿼리 시 <strong>중복된 객체가 생성되는 문제</strong>를 해결하는 방법이 있다. 쿼리에 <code>distinct</code>를 사용하는 것이다. <code>distinct</code>는 <strong>객체의 중복 제거</strong> 역할을 한다.</p>

<pre><code class="language-java">public List&lt;Order&gt; findAllWithItem() {
    return em.createQuery(
            &quot;select **distinct** o from Order o &quot;+
                    &quot; join fetch o.member m &quot;+
                    &quot; join fetch o.delivery d &quot;+
                    &quot; join fetch o.orderItems oi &quot;+
                    &quot; join fetch oi.item i &quot;, Order.class
    ).getResultList();
}
</code></pre>
<ul>
<li>
<p>하이버네이트 로그</p>
<pre><code class="language-java">select
    distinct order0_.order_id as order_id1_6_0_,
    member1_.member_id as member_i1_4_1_,
    delivery2_.delivery_id as delivery1_2_2_,
    orderitems3_.order_item_id as order_it1_5_3_,
    item4_.item_id as item_id2_3_4_,
    order0_.delivery_id as delivery4_6_0_,
    order0_.member_id as member_i5_6_0_,
    order0_.order_date as order_da2_6_0_,
    order0_.status as status3_6_0_,
    member1_.city as city2_4_1_,
    member1_.street as street3_4_1_,
    member1_.zipcode as zipcode4_4_1_,
    member1_.name as name5_4_1_,
    delivery2_.city as city2_2_2_,
    delivery2_.street as street3_2_2_,
    delivery2_.zipcode as zipcode4_2_2_,
    delivery2_.status as status5_2_2_,
    orderitems3_.count as count2_5_3_,
    orderitems3_.item_id as item_id4_5_3_,
    orderitems3_.order_id as order_id5_5_3_,
    orderitems3_.order_price as order_pr3_5_3_,
    orderitems3_.order_id as order_id5_5_0__,
    orderitems3_.order_item_id as order_it1_5_0__,
    item4_.name as name3_3_4_,
    item4_.price as price4_3_4_,
    item4_.stock_quantity as stock_qu5_3_4_,
    item4_.artist as artist6_3_4_,
    item4_.etc as etc7_3_4_,
    item4_.author as author8_3_4_,
    item4_.isbn as isbn9_3_4_,
    item4_.actor as actor10_3_4_,
    item4_.director as directo11_3_4_,
    item4_.dtype as dtype1_3_4_ 
from
    orders order0_ 
inner join
    member member1_ 
        on order0_.member_id=member1_.member_id 
inner join
    delivery delivery2_ 
        on order0_.delivery_id=delivery2_.delivery_id 
inner join
    order_item orderitems3_ 
        on order0_.order_id=orderitems3_.order_id 
inner join
    item item4_ 
        on orderitems3_.item_id=item4_.item_id
Hibernate: 
select
    distinct order0_.order_id as order_id1_6_0_,
    member1_.member_id as member_i1_4_1_,
    delivery2_.delivery_id as delivery1_2_2_,
    orderitems3_.order_item_id as order_it1_5_3_,
    item4_.item_id as item_id2_3_4_,
    order0_.delivery_id as delivery4_6_0_,
    order0_.member_id as member_i5_6_0_,
    order0_.order_date as order_da2_6_0_,
    order0_.status as status3_6_0_,
    member1_.city as city2_4_1_,
    member1_.street as street3_4_1_,
    member1_.zipcode as zipcode4_4_1_,
    member1_.name as name5_4_1_,
    delivery2_.city as city2_2_2_,
    delivery2_.street as street3_2_2_,
    delivery2_.zipcode as zipcode4_2_2_,
    delivery2_.status as status5_2_2_,
    orderitems3_.count as count2_5_3_,
    orderitems3_.item_id as item_id4_5_3_,
    orderitems3_.order_id as order_id5_5_3_,
    orderitems3_.order_price as order_pr3_5_3_,
    orderitems3_.order_id as order_id5_5_0__,
    orderitems3_.order_item_id as order_it1_5_0__,
    item4_.name as name3_3_4_,
    item4_.price as price4_3_4_,
    item4_.stock_quantity as stock_qu5_3_4_,
    item4_.artist as artist6_3_4_,
    item4_.etc as etc7_3_4_,
    item4_.author as author8_3_4_,
    item4_.isbn as isbn9_3_4_,
    item4_.actor as actor10_3_4_,
    item4_.director as directo11_3_4_,
    item4_.dtype as dtype1_3_4_ 
from
    orders order0_ 
inner join
    member member1_ 
        on order0_.member_id=member1_.member_id 
inner join
    delivery delivery2_ 
        on order0_.delivery_id=delivery2_.delivery_id 
inner join
    order_item orderitems3_ 
        on order0_.order_id=orderitems3_.order_id 
inner join
    item item4_ 
        on orderitems3_.item_id=item4_.item_id
</code></pre>
</li>
</ul>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/53573672-bcc5-4c6a-a964-a0b17ea60828/fcda6a12-82af-475b-aa83-a193e0364d08/Untitled.png" alt="Untitled"></p>
<h2>distinct 주의사항 (페이징 불가능!!!)</h2>
<p>
📌 <strong>일대다 연관관계</strong>가 걸려있는 상황에서 distinct 키워드를 사용하면 <strong>데이터베이스에서 페이징 처리를 할 수 없다.</strong> (x-to-one은 상관 없음)</p>
<p>
<pre><code class="language-java">public List&lt;Order&gt; findAllWithItem() {
    return em.createQuery(
            &quot;select distinct o from Order o &quot;+
                    &quot; join fetch o.member m &quot;+
                    &quot; join fetch o.delivery d &quot;+
                    &quot; join fetch o.orderItems oi &quot;+
                    &quot; join fetch oi.item i &quot;, Order.class
    ).setFirstResult(1).setMaxResults(100).getResultList();
}
</code></pre>
<p>위와 같이 페이징 처리를 한 쿼리를 작성하게 되면 0번 데이터를 제외한 1번 데이터부터 차례대로 데이터가 나온다.</p>
<p>그러나 JPQL에서 distinct는 JPA 내에서 처리하기 때문에 <strong>데이터베이스에서 페이징 처리를 하지 않고 어플리케이션에서 모든 데이터를 불러온 뒤에 정렬하여 데이터를 내보낸다.</strong></p>
<p>→ 데이터가 많다면 어플리케이션에 과부하가 올 수 있다. 따라서 <strong>일대다 관계에서 distinct 키워드로 쿼리를 작성했다면 페이징 처리는 하지 않아야 한다</strong>.</p>
<pre><code class="language-java">HHH000104: firstResult/maxResults specified with collection fetch; applying in memory!
</code></pre>
<p>
📌 <strong>컬렉션 페치 조인은 1개만 사용할 수 있다.</strong> 두 개 이상의 컬렉션에 페치 조인을 사용하면 안 된다. 데이터가 부정합하게 조회될 수 있다.</p>
<p>
<h1>컬렉션에서 DTO 직접 조회</h1>
<ul>
<li>컬렉션을 페치 조인하면 페이징이 불가능하다. (어플리케이션에서 페이징 하기때문에)</li>
<li>그렇다면 컬렉션 엔티티를 페이징하려면 어떻게 해야할까?</li>
</ul>
<p>아래의 코드를 봐 보자. 기존의 데이터를 바탕으로 offset에 0을 넣고 api를 호출했을 때의 결과를 정리했다.</p>
<pre><code class="language-java">@GetMapping(&quot;/api/v3.1/orders&quot;)
public List&lt;OrderDto&gt; ordersV3_page(
        @RequestParam(value=&quot;offset&quot;, defaultValue = &quot;0&quot;) int offset,
        @RequestParam(value=&quot;limit&quot;, defaultValue = &quot;100&quot;) int limit) {
    List&lt;Order&gt; orders = orderRepository.findAllWithMemberDelivery(offset, limit);

    List&lt;OrderDto&gt; result = orders.stream()
            .map(o-&gt;new OrderDto(o))
            .collect(Collectors.toList());

    return result;
}
</code></pre>

Order + Member + Delivery | fetch join 사용한 x-to-one 연관관계 쿼리
-- | --
OrderItem1 | 주문상품1
Item1 | 주문상품1 내 상품1
Item2 | 주문상품1 내 상품2 
OrderItem2 | 주문상품2 
Item3 | 주문상품2 내 상품3 
Item4 | 주문상품2 내 상품4 

<p>총 7번의 쿼리가 나가게 된다.</p>
<h2>Default batch fetch size (페이징과 한계 돌파)</h2>
<p>이번에는 <strong>application.yml</strong>에 다음과 같은 옵션을 추가했다. <strong>default_batch_fetch_size</strong>는 일대다 조회 시 몇개의 데이터를 즉시로딩으로 가지고 올 것인지 설정하는 값이다.</p>
<pre><code class="language-java">spring:
  datasource:
    url: jdbc:h2:tcp://localhost/~/jpashop
    username: sa
    password:
    driver-class-name: org.h2.Driver

  jpa:
    hibernate:
      ddl-auto: create
    properties:
      hibernate:
        show_sql: true
        format_sql: true
        **default_batch_fetch_size: 100**

logging:
  level:
    org.hibernate.SQL: debug
    org.hibernate.type: trace
</code></pre>
<p>해당 옵션을 100으로 두면 100개의 데이터를 즉시로딩으로 가지고 오고, 101번째 데이터에 조회하려고 할 때 200개의 데이터를 즉시로딩으로 가져온다.</p>
<p>따라서 앞의 쿼리를 그대로 실행시키면 그 결과는 다음과 같다.</p>

Order + Member + Delivery | fetch join 사용한 x-to-one 연관관계 쿼리 
-- | --
OrderItem | 주문상품1~100 
Item | 상품 1~100 

<p>이 설정은 엔티티에서 BatchSize를 이용해서 직접 적용시킬 수도 있다.</p>
<pre><code class="language-java">**@BatchSize(size=1000)**
@OneToMany(mappedBy = &quot;order&quot;, cascade = CascadeType.ALL)
private List&lt;OrderItem&gt; orderItems = new ArrayList&lt;&gt;();
</code></pre>
<h2>정리</h2>
<p>컬렉션에서 fetch join을 사용하지 않고 성능 최적화를 하면서, 페이징까지 가능하게 하는 방법은 다음과 같다.</p>
<p>
💡 <strong>컬렉션 조회 성능최적화 정리</strong></p>
<ol>
<li>x-to-one 관계는 모두 <strong>페치 조인</strong>한다. (즉시로딩)</li>
<li>컬렉션은 지연 로딩으로 조회한다.</li>
<li>지연로딩 성능 최적화를 위해 default_batch_fetch_size를 설정한다.
<ol>
<li>max 값 1000개!  100~1000 사이를 권장함</li>
</ol>
</li>
</ol>
<p>
💡 <strong>장점</strong></p>
<ul>
<li>쿼리 호출 수가 <strong>1+N 에서 1+1로 최적화</strong></li>
<li>조인보다 <strong>DB데이터 전송량</strong>이 최적화</li>
<li>페치 조인과 비교하여 쿼리 호출 수가 약간 증가하지만, DB데이터 전송량이 감소</li>
<li>컬렉션 페치 조인은 페이징이 불가능하지만 <strong>이 방법은 페이징 가능</strong>
</li>
</ul>
<p>
💡 x-to-One 관계는 페치 조인해도 페이징에 영향을 주지 않는다. 따라서 <strong>x-to-one 관계는 페치 조인</strong>으로 쿼리 수를 줄이는 것으로 해결한다.
나머지는 <strong>hibernate.default_batch_fetch_size</strong>로 최적화하자.</p>