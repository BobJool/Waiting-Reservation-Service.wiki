# Config Server 설정(Git Private Repo 사용)

- 작성 시간 20250115 12:33
    
    간단 설명
    
    config-repo에 있는 민감한 정보들이 모인 .yml파일을
    
    **Organizations BobJool의** **private-repository**인 [config-repo](https://github.com/BobJool/config-repo)로 이주(migration)시켜 외부에 config 파일을 노출시키지 않도록 합니다.
    
    현재 반영된 부분은,
    
    priate-repository로 restaurant-service.yml을 이주시켜 적용된 부분입니다.
    
    반영해야될 부분은,
    
    local 설정에서 private-key를 가져와 인증하기 때문에,
    
    이것을 저희 **Organizations BobJool의 Key**경로를 통해 인증하는 부분입니다.
    
    최종적으론,
    
    config-server는 private repository config-repo를 바라보고, 외부에 노출되지 않으면서 모든 config에 대한 변경을 실시간으로 반영할 수 있게 되는 것입니다.
    
    ## 추가되는 부분

[[/resources/images/20250126-Config-Server-setting-1.png]]
    
    config-repo 경로가 아닌, 보이시는 홈 경로에 기존에 config-server의 resources/config-repo 경로에 있던 .yml파일을 옮겨주어야 합니다.
    
    저의 경우 PR 진행이 필요 없다고 생각하여 Restaurant-service.yml 파일을 Add File로 작성해주었습니다.
    
    아래와 같이 기존에 작성되있던 부분을 복사하여 사용하시면 됩니다.
    
    여기서의 변경점은 없습니다.

[[/resources/images/20250126-Config-Server-setting-2.png]]
    
    ## 기존의 Config-Server 및 각 도메인에서 변경, 삭제되는 부분

[[/resources/images/20250126-Config-Server-setting-3.png]]
    
    ### 삭제
    
    cofnig 서버 → config-repo 내부 restaurant-service.yml 삭제
    
    restaurant 서버 → application-dev.yml 파일 삭제
    
    ### 기존 설정 변경 부분
    
    config Server→
    
    config Server에서 local에 있는 config-repo를 보는 것이 아닌,
    
    저희 BobJool의 private Repository인 config-repo를 바라보게 변경한 부분입니다.
    
    - Config Server resources/application.yml 변경 설명
        
        `native`→ `git`
        
        (Local 환경 → git 환경)
        
        `search-locations: classpath:/config-repo  *# 리소스 폴더의 디렉토리 경로*`
        
        →
        
        `git:  uri: git@github.com:BobJool/config-repo.git`
        
        해당 .yml파일의 경로 변경
        
        `profiles:`  
        
        `active: native`
        
        →
        
        `private-key: ~/.ssh/id_rsa`
        
        `clone-on-start: true` 
        
        (변경 전)과거 dev 설정이 없이 적용 시키기 위해 native로 되어있던 profiles를 지워주었습니다.
        
        (변경 후)현재 git에 접근하기 위한 private-key는 동일하게 생성되는 위치인 홈디렉토리/.ssh에 있는 id_rsa키를 사용해주게 되었습니다.(파일명 knwon_hosts)
        
        → 이 부분을 이후 git의 deploy keys 설정으로 변경하여 최종적으론 모든 민감정보가 외부에 노출되지 않도록 하려 합니다….만 학습이 필요할 것 같습니다 ㅎㅎ;
        
        clone-on-start: true의 경우, Config Server가 실행될 때 위 uri인 config-repo Repository를 clone합니다. 이후 요청시 로컬에 clone된 config-repo를 사용하므로 요청이 빨라진다거나, 변경사항이 있을 때 반영이 편리합니다. (삭제하여도 사용에 이상이 없는 설정입니다.)

[[/resources/images/20250126-Config-Server-setting-4.png]]

[[/resources/images/20250126-Config-Server-setting-5.png]]
        
    - Restaurant Server  resources/application.yml 변경 설명
        
        테스트를 위해 profiles가 dev를 보던 부분을, dev profiles 파일을 삭제하고 기존에 dev에 있던 내용을 반영하였습니다.

[[/resources/images/20250126-Config-Server-setting-6.png]]
        
    
---

[[/resources/images/20250126-Config-Server-setting-7.png]]
    
    https://cloud.spring.io/spring-cloud-config/multi/multi__spring_cloud_config_server.html 

[[/resources/images/20250126-Config-Server-setting-8.png]]
    
    ssh-keygen -m PEM -t ecdsa -b 256

    ssh-keygen -t rsa -C 


[[/resources/images/20250126-Config-Server-setting-9.png]]
    
- 작성시간 20250120 15:14
    
    
    # 개발 환경
    
    현재 개발 환경입니다.
    
    ## config-server

[[/resources/images/20250126-Config-Server-setting-10.png]]

[[/resources/images/20250126-Config-Server-setting-11.png]]
    
    - config-server의 .yml파일은 git의 BobJool/config-repo.git 을 참조하도록 되어있습니다.
    - config-server에서 관리해주던 client server인 restaurant-service의 .yml파일을 주석처리해주어, local에서 완전히 분리하였습니다.(PR시 삭제예정)
    - prod.yml파일은 현재 사용하지 않고, 추후 어떻게 변경될 지 몰라 주석처리만 해주었습니다.
    
     
    
    ## restaurant server

[[/resources/images/20250126-Config-Server-setting-12.png]]

[[/resources/images/20250126-Config-Server-setting-13.png]]
    
    .yml파일 하나만 존재하는 상태로, configserver를 바라봅니다.
    
    # private repository config-repo

[[/resources/images/20250126-Config-Server-setting-14.png]]
    
    현재 세개의 branch로 분리하였으며, main == dev 환경으로 확인을 위한 예시 변수가 다를뿐 그 외 조건은 같습니다.
    
    prod 브런치의 경우 운영환경에서 사용하게 될 브런치입니다.
    
    - main branch의 application.yml 사용

[[/resources/images/20250126-Config-Server-setting-13.png]]
        
    
    spring: application: name: {서비스 명}
    
    의 서비스명을 브런치에서 사용하고 싶은 .yml파일과 동일하게 해야합니다.

[[/resources/images/20250126-Config-Server-setting-15.png]]
    
    현재 label: main 이므로, main 브런치의 restaurant.service.yml이 사용됩니다.

[[/resources/images/20250126-Config-Server-setting-16.png]]
    
    개발환경에서 label(브런치명)을 dev로 변경하면, dev에 있는 restaurant-service.yml이 사용됩니다.

[[/resources/images/20250126-Config-Server-setting-17.png]]
    
    마찬가지로, prod로 변경할 경우 prod 브런치에 있는 .yml이 사용될텐데, 이 부분은 깃 변수처리가 되어있어, 배포시 확인해봐야할 것 같습니다.
    
    그리고, 현재 dev 브런치를 사용하고 있을 때, 환경변수를 변경하려면 해당 브런치에 있는 .yml파일을 변경 후 refresh 하는 것으로 설정을 반영하게 됩니다.
    
    변경 이전 example 변수

[[/resources/images/20250126-Config-Server-setting-18.png]]
    
    example 변수 변경 후 커밋

[[/resources/images/20250126-Config-Server-setting-19.png]]
    
    refresh 명령어 사용

[[/resources/images/20250126-Config-Server-setting-20.png]]
    
    config-repo의 변경된 부분 적용

[[/resources/images/20250126-Config-Server-setting-21.png]]