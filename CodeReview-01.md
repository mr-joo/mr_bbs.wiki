#### input type="submit"
 - form에 있는 데이터를 전달해주기 위해 사용
 - 데이터를 전달해줄 필요가 없다면 'a'태그를 사용

#### service 기능 추가
 - 제목, 내용 입렵 길이 제한 확인 후 DB에 전달

#### 인터페이스 사용 이유

#### redirect와 forward 차이
 - redirect : 다른 웹컨테이너에 있는 주소로 이동 가능, 새로운 요청을 생성 > 다음 url로 전달 > 최초 요청한 정보는 다음 url에서 유효하지 않음
 - forward : 동일한 웹컨테이너에 있는 주소로 이동 가능, 다음 이동할 url로 정보는 그대로 전달 > 최초 요청한 정보가 다음 url에서 유효

#### mapper 설정
 >
    <bean id="sqlSessionFactory" class="org.mybatis.spring.SqlSessionFactoryBean">
        <property name="dataSource" ref="dataSource"></property>
        <property name="mapperLocations">
            <list>
                <value>classpath:BbsMapper.xml</value>
            </list>
        </property>
    </bean>

list 사용에서 classpath 사용으로 변경 > list를 사용하면 mapper가 늘어날 때마다 추가해줘야 함

 >
    <bean id="sqlSessionFactory" class="org.mybatis.spring.SqlSessionFactoryBean">
        <property name="dataSource" ref="dataSource"></property>
        <property name="mapperLocations" value="classpath*:*.xml">
        </property>
    </bean>

#### controller에서 postServiceImpl을 @Autowired
 >
    @Autowired
    private PostServiceImpl postServiceImpl;
PostServiceImpl이 아니라 PostService를 @Autowired 해야함 > 서비스뿐이 아니라 주입받는 녀석들은 다 인터페이스를 쓰는게 좋음
 >
    @Autowired
     private PostService postService;

#### ssl 설정

#### @RequestMapping(value="", method=RequestMethod.GET/POST) 대신 @GetMapping, @PostMapping 사용 가능
 - Spring 4.3q부터 지원
 - handlebars-spring-boot-starter 덕분에 컨트롤러에서 문자열을 반환할때 앞의 path와 뒤의 파일 확장자는 자동으로 지정