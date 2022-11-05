- project 
    - config : 프로젝트 설정 파일
    - common : 모든 도메인에서 사용 가능한 기능들
    - domain : 도메인 단위의 폴더
        - command: CUD 관련 로직
            - application
                - controller : API 상호작용과 엔드포인트
                - dto : 파라미터 등으로 사용 될 객체
                - exception : CUD 관련 에러처리
                - service : 서비스 구현로직 ( CUD )
            - domain
                - model : 도메인 엔티티
                - repository : 해당 도메인의 값을 변경하기 위해 필요한 기능들 정의 (  cud 기능이나 서비스를 구현하기 위한 기능 )
                - service : 외부적으로 필요한 기능들 정의 / 도메인 엔티티 자체에 싣기 무거운 로직들을 구현하기도 함
                - exception : 도메인 관련 에러처리
            - infra : 외부 서비스 호출
                - repository : domain에 정의된 <repository> 기능을 구현하기 위해 필요한 외부 접근 서비스 구현
                - service : 외부적으로 필요한 기능들 정의 구현체 
        - query : 조회 관련 로직
            - controller : 조회에 관련된 컨트롤러 구현
            - dto : UI에 관련된 dto파일들
            - exception : 조회 관련  에러처리
            - service : 서비스 구현로직 ( 조회 )
            - repository : 서비스 인터페이스






