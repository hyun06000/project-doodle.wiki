프로젝트의 원활한 협업을 위한 convention을 정의한 페이지 입니다.

# Git convention
## Branch convention
- 브랜치 이름은 `kebab-case`로 작성합니다.  
- `<phase> - <role> - <name>`의 형태로 작성합니다.  
    - `phase`는 해당 브랜치의 현제 개발 상태를 말하며 `dev`(개발중), `stage`(배포전), `release`(배포완료) 가 올 수 있습니다.  
    - `role`은 해당 브랜치의 역할을 말하며 `feature`(기능 추가), `debug`(디버깅), `hotfix`(핫픽스), `refactor`(리펙터링) 등이 올 수 있습니다.  
    - `name`은 해당 브랜치의 이름입니다.  
  
    ex) `dev-feature-canvas`, `stage-refactor-dbconnection` 
  
## Commit message convention 
- Commit message 는 `[job] message <: target>` 으로 구성됩니다.  
    - `job`은 대문자로 시작하는 동사 원형이며 해당 버전에서 진행한 대표적인 작업을 표현합니다.  
        `Add`(추가), `Del`(삭제), `Modify`(수정),`Move`(이동) 등이 올 수 있습니다.  
    - `message`는 `job`의 목적어이며 해당 버전의 진행상황을 간략하게 표현합니다.  
        `new file`, `deprecated feature`, `log message`, `utils`. 
    - `<: target>` 은 필요시 작성하며 필수 사항은 아닙니다. 해당 버전 내용의 정확한 대상을 지칭합니다.  
        `EDA.ipynb`, `Dataloader class`, `Invalid values -> Invalid type`, `to ../utility` 
  
    ex) `[Add] new file : EDA.ipynb`, `[Move] utils : to "../utility"` 
  
# Code convention  
## Common
- 선언과 호출을 같은 파일에서 하지 않습니다.
- 파이썬의 경우 패키지의 시작을 `__init__.py`로 명시하여 작성합니다.
## Variable naming  
- 변수명은 명사구로 표현합니다.  
- `snake_case`를 사용합니다.  
- 필요한 경우 자료형의 약어를 접미사로 붙여줍니다.  
- python의 경우 보안을 위한 경우가 아닌 경우 `_` 혹은 `__`를 접미사로 사용하지 않습니다.  
  
## Function naming
- 함수명은 명령형 동사구로 표현합니다.
- `snake_case`를 사용합니다.  
- `boolean`을 리턴하는 경우 `is_`를 사용하여 시작합니다.
        ex) `is_existing_user_name`  
- `lambda function`의 명시적 선언은 지양하지만 필요한 경우 `_fn`을 이용하여 끝냅니다.
        ex) norm_fn = lambda x : (x-min)/(max-min)  

## Class naming
- 클래스 이름은 행위자로 정하며 `er` 혹은 `or`로 끝나도록 합니다.
        ex) `GameGenerator`, `ModelTrainer`
- 클래스의 이름은 `PascalCase`를 사용합니다.
- 인스턴스의 이름은 `callable`객체의 경우 function naming을 그렇지 않은 경우 variable naming을 따릅니다.
- 메소드의 이름은 function naming을 따릅니다.