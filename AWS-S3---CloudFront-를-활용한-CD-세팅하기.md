## 다양한 배포 방법 비교

### 1. Vercel

Vercel은 **프론트엔드 개발에 초점을 맞춘 클라우드 플랫폼**입니다.<br>
정적 웹사이트와 서버리스 함수를 제공하며, 글로벌 CDN과 자동 배포, 확장 기능을 통해 서버 관리의 복잡성을 줄여줍니다.

<br>
장점

- 빠르고 쉬운 배포 (CI/CD 자동화)
- 글로벌 CDN 기본 제공
- 기본적으로 무료 제공
<br>
단점

- 대규모 프로젝트나 트래픽이 많은 서비스의 경우 비용이 빠르게 증가
- 제한된 커스터마이징
- 서버리스 아키텍쳐의 한계점인 Coldstart(자주 실행되지 않는 함수나 기능의 경우 첫 실행이 굉장히 느림)

---

### 2. Netlify


Netlify는 **정적 웹사이트와 단일 페이지 애플리케이션(SPA)을 위한 호스팅에 최적화**되어 있으며, 개발자들에게 편리한 배포 환경을 제공합니다.

<br>
장점

- 매우 직관적인 인터페이스로 초보자도 쉽게 사용 가능
- 빠르고 쉬운 배포 (CI/CD 자동화)
- 모든 사이트에 대해 자동으로 HTTPS 제공
- 다양한 플러그인을 제공하며 배포 프로세스 확장 및 최적화 지원
<br>
단점

- AWS Lambda 기반의 서버리스 함수 사용으로 Vercel보다 더 긴 Coldstart 시간
- Vercel보다 좋지 않은 글로벌 CDN 성능
- 서버리스 함수 제한으로 복잡한 작업에서의 부적합

***

### 3. AWS S3 + cloudfront


- **S3**: 정적 리소스(HTML, CSS, JS) 저장소 역할
- **CloudFront**: 글로벌 CDN(Content Delivery Network)으로 빠른 리소스 제공
<br>

장점

- **고성능 CDN 제공:** 글로벌 엣지 네트워크로 빠르고 안정적인 콘텐츠 전달
- **확장성:** 대규모 트래픽 처리에 최적화
- **보안:** HTTPS 지원, AWS IAM 인증 통합 가능
- **자유로운 커스터마이징:** Lambda@Edge로 요청 라우팅 및 복잡한 리다이렉션 정책 설정 가능
<br>
단점

- 초기 설정 복잡 (S3 버킷 정책, CloudFront 캐시 정책 설정 필요)
- 다른 자동화 배포 서비스(Vercel, Netlify)에 비해 복잡한 관리 요구(CI/CD 직접 구축해야함)
- 유료 서비스(단, 프리 티어라면 1년동안 무료 제공, 사용량 제한)

***


### **Vercel, Netlify 대신** AWS S3 + CloudFront를 선택한 이유?

1.  **유연한 확장성**
    - 팀 회의 결과 팀원 대부분이 디프만 활동이 끝나도 계속 개발을 이어가는 것이 목표라 했던 만큼 지속적으로 기능을 확장하고 사용자를 유치할 예정
    - 따라서 향후 기능 확장과 트래픽 증가를 대비하여 Vercel, Netlify 보다는 확장성이 높은 AWS S3 + CloudFront 선택
2. **비용 효율성**
    - 프로젝트 초기 단계에서는 Vercel, Netlify의 무료 플랜도 적절하나, AWS 또한 프리 티어 계정으로 1년 동안 무료로 사용 가능
    - 장기적으로 보았을 때 대규모 트래픽이나 사용자 증가에 따라 비용 부담이 커질 경우 Vercel(GB당 $0.40), Netlify(GB당 $0.55) 에 비해 AWS CloudFront(GB당 $0.085) 가 훨씬 경제적
3. **커스터마이징**
    - AWS의 다른 서비스인 Lambda@Edge, WAF, Route 53 와 쉽게 통합 가능하고, 복잡한 아키텍쳐 구현 가능
    - 캐싱 동작, 보안 정책, 지리적 제한 등을 정확히 원하는 대로 구성 가능

***


## 배포 과정

### 1. AWS 계정 생성

이 부분은 계정 생성만 하면 되므로 따로 설명은 안하겠습니다!!

프리 티어의 경우 계정 생성하면 따로 설정할 필요 없이 프리 티어 계정으로 생성됩니다.
<br>
<br>

### 2. S3 버킷 생성

- 맨 위 오른쪽 지역을 “서울”로 변경합니다. (해외 서비스를 하지 않고 국내 서비스를 런칭할 계획이면)
    
<img width="1587" alt="스크린샷 2025-02-11 오후 2 54 43" src="https://github.com/user-attachments/assets/a35c3ae9-d923-4210-a87c-40497a55824d" />

<br>
 
- aws 로그인 후 검색창에 **S3** 검색 후 접속합니다.

- **오른쪽 버킷 만들기 버튼**을 클릭합니다.
    
![스크린샷 2025-02-11 오후 2 50 15](https://github.com/user-attachments/assets/0a3dde9e-7d2d-4aae-aba8-3bd13e722f2f)


- **버킷 이름을 작성**하고 및 버킷을 세팅합니다. (각각 읽어보고 해야하는데 저는 초기 설정되어 있는 값 그대로 사용했습니다!!)
    
<img width="692" alt="스크린샷 2025-02-11 오후 2 52 09" src="https://github.com/user-attachments/assets/74628d73-4d90-4426-879e-d95b032d531b" />

<br>

 
<img width="692" alt="스크린샷 2025-02-11 오후 2 54 00" src="https://github.com/user-attachments/assets/d1cf4d70-b9f3-4918-b69d-42cee28fb0a3" />

<br>

**퍼블릭 액세스**는 차단으로 설정했는데, s3로 접속하는게 아닌 **cloudfront**를 통해 접속할 것이기 때문에 엑세스를 차단해둡니다.
    

버킷이 성공적으로 생성되었다면 아래와 같이 표시될 것입니다.
<img width="1383" alt="스크린샷 2025-02-11 오후 2 57 03" src="https://github.com/user-attachments/assets/ea93c43d-6d7d-47be-b2eb-eb05fde68749" />

<br><br>

### 3. 빌드된 정적 파일 S3에 업로드

- 생성된 버킷을 클릭합니다.

- 객체라고 적힌 부분에 빌드 파일을 업로드합니다.
    
<img width="1383" alt="스크린샷 2025-02-11 오후 2 58 54" src="https://github.com/user-attachments/assets/bcdc292a-f6c5-4108-9d03-3601190f37c0" />

<br>

**이때 빌드 파일이 없다면 본인 프로젝트 디렉토리에서 `npm run build` 명령어를 터미널에 작성하면 빌드파일이 cra 같은 경우에는 ./build, vite 경우에는 ./dist 파일, webpack은 본인이 설정한 빌드 파일로 생성됩니다.**
**폴더가 생성되면 해당 폴더로 접속해서 모든 파일을 드래그해서 객체 부분에 끌어오면 자동으로 업로드가 됩니다.**



파일 업로드가 잘 되었다면 아래와 같이 바뀐 모습을 확인할 수 있습니다.
<img width="1383" alt="스크린샷 2025-02-11 오후 3 04 57" src="https://github.com/user-attachments/assets/b758e0dc-cc76-4e29-972d-f2bfd1d58dcf" />
 
<br><br>

### 4. CloudFront 배포 생성

- 검색창에 **CloudFront**를 검색합니다.

- 요금이나 프리 티어 조건등을 확인하고 오른쪽 **CloudFront 배포 생성 버튼**을 클릭합니다.
    
<img width="1173" alt="스크린샷 2025-02-11 오후 3 06 42" src="https://github.com/user-attachments/assets/dbd6c3f6-bc7a-4b2c-b307-8e33adf6a5f7" />

<br>

- 맨 위 **Origin domain**을 클릭한 후 방금 생성했던 버킷을 클릭해줍니다.
    
    
![스크린샷 2025-02-11 오후 3 09 29](https://github.com/user-attachments/assets/3580871b-4932-4375-975f-e15004215162)

<br>

- 원본 엑세스 제어 설정(권장)을 클릭합니다. (s3 버킷에 접근 제한을 걸어 cloudfront에서만 접근 가능하게 설정) 그 다음 **Create new OAC** 를 클릭한 후 **Create 버튼**을 클릭합니다.
   
    
<img width="1081" alt="스크린샷 2025-02-11 오후 3 18 27" src="https://github.com/user-attachments/assets/9064715f-abd3-4108-9ab0-957dcc7223a2" />

<br>

- **Enable Origin Shield** 를 **“예”** 로 선택한 다음 지역을 **서울**로 동일하게 설정합니다. (네트워크 성능을 높여줌)
    
<img width="904" alt="스크린샷 2025-02-11 오후 3 14 10" src="https://github.com/user-attachments/assets/be081044-c634-4107-9289-2330595879e6" />

<br>

- 기본 캐시 동작 중 **뷰어만 Redirect HTTP to HTTPS** 로 설정합니다. (http로 접속할때 https 로 접속하게 만들어주는 기능)
    
<img width="195" alt="스크린샷 2025-02-11 오후 3 15 18" src="https://github.com/user-attachments/assets/a211a067-5214-4133-8f3a-1144b3168b2c" />

<br>

- 기본값 루트 객체에 **index.html**을 작성합니다. (기본 경로를 요청할때 index.html로 리다이렉트 시켜주는 기능)
    
   
<img width="960" alt="스크린샷 2025-02-11 오후 3 21 22" src="https://github.com/user-attachments/assets/2ad98012-8d68-49bb-8219-949952f685f8" />

<br>

- 배포 생성 버튼을 클릭합니다.

<br><br>

### 5. S3 버킷 정책 업데이트

- 생성하고 나면 아래와 같은 메세지가 나오는데 **정책 복사를 누른 뒤** s3로 이동합니다.
    
   
<img width="765" alt="스크린샷 2025-02-11 오후 3 24 08" src="https://github.com/user-attachments/assets/43663bc6-c252-4e8a-a56d-3b6f40daede0" />

<br>

- 아까 생성했던 버킷을 클릭한 후 **권한 탭을 클릭한 뒤 아래로 내린 뒤 버킷 정책의 편집 버튼을 눌러줍니다.**
    
    
<img width="1378" alt="스크린샷 2025-02-11 오후 3 26 25" src="https://github.com/user-attachments/assets/0d08fdff-6d79-4cfe-a13b-4af1f6e95b82" />

<br>

- 아까 복사해뒀던 정책을 붙여넣기 하고 **저장 버튼을 클릭**합니다.
<br><br>

### 6. 배포 URL 확인 및 에러페이지 설정

- cloudfront 로 다시 돌아가서 방금 생성한 id를 클릭하면 배포 도메인 이름이 나옵니다.

- 접속해보면 잘 배포가 되어 있는 모습을 확인할 수 있습니다.

- 그 다음 오류 페이지 설정으로 이동하여 **사용자 정의 오류 응답 생성을 클릭**한다.

- HTTP error code를 403을 클릭한 후 아래와 같이 /index.html 로 설정한 후 200으로 만들어주면 잘못된 url로 접속해도 랜딩페이지로 이동시켜주는 모습을 확인할 수 있습니다.
    
<img width="1400" alt="스크린샷 2025-02-11 오후 3 32 02" src="https://github.com/user-attachments/assets/0a1379ac-b625-48d3-b4de-695b42ba3b04" />

<br><br>

### 7. GitHub Actions으로 리액트 프로젝트 자동배포하기 (YML 파일 작성)

- 우선 자동배포를 하지 않는다면 프로젝트에 변동 사항이 생겼을때 변경한 후 s3 빌드 파일에 드래그 하는 수작업이 필요합니다. ⇒ 굉장히 불편하니 main 브랜치로 푸시하면 자동으로 s3에 빌드 파일을 올려주는 것이 바로 자동배포를 하는 이유입니다.

- 먼저 yml 파일을 설정해줍니다.
    - 프로젝트 최상단의 .github 폴더를 생성하고, 해당 폴더 내부에 workflows 폴더를 구성하고, 해당 폴더 내부에 deploy.yml 파일을 생성합니다. (이때 workflows 꼭 소문자에 이름 똑같이 설정해야합니다…! 저는 대문자로 하니까 인식을 못해서 소문자로 다시 바꿨습니다)
        
  
<img width="260" alt="스크린샷 2025-02-11 오후 3 37 15" src="https://github.com/user-attachments/assets/c871345f-ab95-4b3c-8792-640b587ca78c" />

<br>

- yml 파일을 작성해줍니다. (상세 설명을 주석으로 달아두었습니다!!)
<br>

```yaml
name: CI Deployment Workflow

# on 키워드를 통해 push 및 pull request 이벤트를 트리거로 지정 => 어떤 이벤트가 발생하면 알아차리기 위함
# branches 를 main으로 설정해 main 브랜치에 대한 변경이 있을 때 워크플로우가 실행되도록 함.
on:
  push:
    branches:
      - main

# CI 작업 흐름 정의
jobs:
  build:
    name: react build & deploy
    # runner가 실행될 환경을 지정
    runs-on: ubuntu-latest
    
    # name은 단계별로 실행되는 액션들의 설명을 담은 것으로, 나중에 github action에서 workflow에 표시됩니다.
    # uses 키워드로 Action을 불러올 수 있습니다.
    steps:
      
      # 레포지토리에 접근하여 현재 커밋된 코드를 가져옴
      - name: checkout the code
        uses: actions/checkout@v3
      
      # workflow가 실행될 때 필요한 파일 중에서 거의 바뀌지 않는 파일들을 GitHub의 캐시에 올려놓고 CI 서버로 내려받음.
      # 프로젝트에서 자주 바뀌지 않는 수많은 패키지를 매번 다운받아 올리면 시간도 오래걸리고 네트워크 대역폭을 많이 사용하게되기 때문.
      - name: Get npm cache directory
        id: npm-cache-dir
        run: |
          echo "::set-output name=dir::$(npm config get cache)"
      - uses: actions/cache@v3
        id: npm-cache
        with:
          path: ${{ steps.npm-cache-dir.outputs.dir }}
          key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}
          restore-keys: |
            ${{ runner.os }}-node-

      # node.js 환경 설정 (프로젝트 버전에 맞게)
      - name: Set up Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '22'
          
          
      # pnpm 을 패키지 매니저로 사용하므로 pnpm 다운
      - name: Install pnpm
        run: npm install -g pnpm
      
      # dependencies 설치
      - name: Install dependencies
        run: pnpm install
      
      # project 빌드
      - name: Build the project
        run: pnpm run build

      
      # AWS 자격 증명 설정
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v3 # 요즘은 v3를 많이 사용하는 추세(v1은 이제 사용 권장되지 않음, v2와 v3는 OIDC 차이 | OIDC 기반 보안 인증이 가능하거나 최신 AWS CLI 기능이 필요할 때 추천)
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }} # Github secret에 올려둔 access key 사용
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }} # Github secret에 올려둔 secret access key 사용
          aws-region: ap-northeast-2 # 지역에 맞게 설정
      
      # S3에 build 파일을 업로드
      - name: Upload to S3
        run: |
          aws s3 sync ./dist s3://${{ secrets.AWS_BUCKET_NAME }} --region ap-northeast-2

      
      # 기존 캐시 무효화
      - name: Invalidate CloudFront Cache
        run: |
          aws cloudfront create-invalidation --distribution-id ${{ secrets.AWS_CLOUDFRONT_ID }} --paths "/*"
```
<br>
위의 주석을 읽어보면서 프로젝트에 맞는 yml 파일을 설정하시면 됩니다!!
<br>

- GitHub secret 설정
    
    위의 yml 파일에서 사용하는 secret key들을 설정하기 위해 깃허브 해당 레포지터리의 설정 탭으로 이동합니다.
    
    좌측 사이드바의 Secrets and variables 를 클릭한 후 Actions를 클릭한 후 New repository secret를 클릭하여 위의 yml 파일에서 사용했던 secret key들을 등록해줍니다.
    
<img width="1138" alt="스크린샷 2025-02-11 오후 3 45 25" src="https://github.com/user-attachments/assets/b4a94aa4-f514-4a46-9cfd-e664f7a79821" />

<br>

**AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY 는 aws의 IAM 서비스에서 확인 가능합니다.**

IAM 서비스에서 사용자 생성 후 만들면 엑세스 키와 비밀 엑세스 키가 나오는데 이 값들을 secrets 에 등록합니다.
<br><br>


**주의할 점 : 이 값들은 절대 어디에 올리면 안되고 github secret키에만 등록해서 사용해야 합니다.**

**잘못되면 해킹 당할수도 있어요..!**

**secret key는 생성하면 딱 1번만 볼 수 있으므로 어디에 메모를 하던가 바로 secrets 키로 등록해야 합니다.**
<br>


**AWS_CLOUDFRONT_ID는 CloudFront 배포의 ID입니다. CloudFront 접속해서 복사 붙여넣기 후 사용하시면 됩니다.**

**AWS_BUCKET_NAME은 s3 버킷 이름입니다. s3 접속해서 버킷 이름 복사 붙여넣기 후 사용하시면 됩니다.**

---

## 마무리

<img width="1705" alt="스크린샷 2025-02-11 오후 3 53 41" src="https://github.com/user-attachments/assets/805c9571-9b07-4478-8b7a-aeb9bd2c48e1" />

<br>

잘 설정이 되었다면 위와 같이 성공한 모습을 확인할 수 있습니다!!

<br><br>

---

## 참고글

https://velog.io/@kcj_dev96/S3Cloudfront%EB%A5%BC-%ED%99%9C%EC%9A%A9%ED%95%9C-%EC%A0%95%EC%A0%81-%EC%9B%B9-%EB%B0%B0%ED%8F%AC#3-%EB%B9%8C%EB%93%9C%EB%90%9C-%EC%A0%95%EC%A0%81-%ED%8C%8C%EC%9D%BC%EC%9D%84-s3-%EB%B2%84%ED%82%B7%EC%97%90-%EC%97%85%EB%A1%9C%EB%93%9C

https://velog.io/@roycewon/%EC%95%88%EC%A0%84%ED%95%9C-S3-%EB%B2%84%ED%82%B7-%EC%A0%95%EC%B1%85-%EC%84%A4%EC%A0%95CloudFront-ACM-%EC%82%AC%EC%9A%A9## 