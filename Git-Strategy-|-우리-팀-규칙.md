<html>
<body>
<h2>프로젝트 시작하기</h2>
<!--StartFragment--><h3>초기 세팅</h3>
<pre><code class="language-bash"># 1. 저장소 클론
git clone 저장소.git
cd 폴더명
</code></pre>
<h3>브랜치 종류</h3>
<pre><code class="language-bash">main          # 최종 배포 (직접 작업 ❌)
  ↓
feature/기능명 # 기능 개발 (여기서 작업 ✅)
fix/버그명     # 버그 수정 (여기서 작업 ✅)
</code></pre>
<h3>작업 시작 전 (매번!)</h3>
<pre><code class="language-bash"># 1. main 브랜치로 이동
git checkout main
# 2. 최신 코드 받기
git pull origin main
# 3. 새 브랜치 생성 (기능 개발)
git checkout -b feature/login-page
# 또는 (버그 수정)
git checkout -b fix/button-error
</code></pre>
<h3>브랜치 이름 규칙</h3>
<pre><code class="language-bash"># ✅ 좋은 예
feature/login-page
feature/user-profile
fix/api-timeout
fix/css-layout
# ❌ 나쁜 예
feature/로그인페이지  # 한글 사용 X
feature/LOGIN        # 대문자 사용 X
mywork               # 의미 불명확
</code></pre>
<hr>
<h2>이슈 → 개발 → PR 흐름</h2>
<h3>전체 워크플로우</h3>
<pre><code>1. GitHub에서 이슈 생성
   ↓
2. 브랜치 생성 및 작업
   ↓
3. 커밋 &amp; 푸시
   ↓
4. PR(Pull Request) 생성
   ↓
5. 코드 리뷰 &amp; 수정
   ↓
6. Merge (병합)
</code></pre>
<h3>STEP 1: 이슈 생성</h3>
<ol>
<li>GitHub → Issues → New Issue</li>
<li>이슈 템플릿 선택</li>
<li>작성 예시:</li>
</ol>
<pre><code class="language-markdown">## 🏷️ 이슈 타입
- [x] 기능 추가 (Feature)
## 📋 설명
로그인 페이지를 구현합니다.
## ✅ 작업 내용
- [ ] 로그인 페이지 UI 작성
- [ ] 로그인 폼 컴포넌트 분리
- [ ] API 연동
</code></pre>
<h3>STEP 2: 브랜치 생성 &amp; 작업</h3>
<pre><code class="language-bash"># 이슈 번호가 #5라면
git checkout -b feature/login-page
# 코드 작성...
</code></pre>
<h3>STEP 3: 커밋 &amp; 푸시</h3>
<pre><code class="language-bash"># 변경 사항 확인
git status
# 파일 추가 (전체)
git add .
# 커밋
git commit -m &quot;feat: 로그인 페이지 UI 구현&quot;
# 푸시
git push origin feature/login-page
</code></pre>
<h3>STEP 4: PR 생성</h3>
<ol>
<li>
<p>GitHub에서 &quot;Compare &amp; pull request&quot; 버튼 클릭</p>
</li>
<li>
<p>PR 템플릿 작성</p>
<ul>
<li>
<p>모든 이슈가 생성되어 있기 때문에 PR 올릴 때 반드시 해당 이슈 번호로 연결하기</p>
<pre><code class="language-bash">## 관련 이슈
- Closes #17
</code></pre>
</li>
</ul>
</li>
<li>
<p>리뷰어 지정 (팀원 선택)</p>
</li>
</ol>
<h3>STEP 5: 코드 리뷰</h3>
<ul>
<li>팀원이 코드 확인 후 코멘트</li>
<li>수정 요청 있으면 수정 후 다시 Push</li>
</ul>
<h3>STEP 6: Merge</h3>
<ul>
<li>
<p>feature → main 머지</p>
</li>
<li>
<p>커밋메시지</p>
<pre><code class="language-bash">feat: 이슈 제목과 동일하게
</code></pre>
</li>
</ul>
<h2>브랜치 전략</h2>
<h3>전체 브랜치</h3>

main | 배포용
-- | --
feature/ | 기능 단위 별 작업 브랜치
hotfix/ | 비상
chore/ | 설정 관련 브랜치

<!--StartFragment--><h3>작업 브랜치</h3>

<ul>
<li>형식: <code>feature/&lt;기능&gt;-&lt;이니셜&gt;</code></li>
<li>버그: <code>hostfix/&lt;수정 부분&gt;-&lt;이니셜&gt;</code></li>
<li>세팅: <code>chore/&lt;내용&gt;-&lt;이니셜&gt;</code></li>
</ul>
<h2>커밋 규칙</h2>
<h3>형식</h3>
<pre><code class="language-bash">type: &lt;작업내용&gt;
</code></pre>
<h3>type 목록</h3>

type | 사용하는 곳
-- | --
feat | 기능 추가
fix | 버그 수정
refactor | 리팩토링(동작은 동일)
style | CSS/레이아웃
docs | 문서
chore | 설정


<!-- notionvc: ba391a9a-e12f-419c-9307-a1881398b2cc --><!--EndFragment-->
</body>
</html>

<!-- notionvc: a8f484d8-5897-40bb-902b-f119b94315f2 --><!--EndFragment-->
</body>
</html>