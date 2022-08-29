프로젝트의 원활한 협업을 위한 convention을 정의한 페이지 입니다.

# Git conbention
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