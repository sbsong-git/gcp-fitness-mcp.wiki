# MCP를 활용한 나만의 다이어트/건강 코치 만들기 : Google Fitness API와 Claude AI의 만남

## 들어가며

여름이 코앞에 왔습니다. 올해 초 쯤 목표한 것들과 결심이 잘 유지 되고 계신가요? 

저는 올해 초에 세운 다이어트 계획이 좌초(?)되고 표류(?)하게 된 것을 AI Assistant를 통하여 해결하게 된 경험을 한 뒤, 개인화 된 건강 관리를 도와줄 수 있는 AI 헬스 코칭에 대한 가능성을 발견하게 되었습니다.

단순하게 데이터를 수동으로 입력 하는 것이 아닌, 스마트워치와 피트니스 앱을 통해 자동으로 수집 되는 방대한 건강 데이터를 AI를 활용하여 지능적인 분석과 맞춤형 조언을 줄 수 있는 개인 건강 코치를 고용 할 수 있으면 어떨까요?

이번 글에서는 Anthropic의 **Model Context Protocol(MCP)**를 활용하여 Google Fitness API 데이터를 Claude AI와 연동하는 방법을 소개 하려고 합니다. 복잡한 서버 구축 없이도 개인의 건강 데이터를 AI와 자연스럽게 대화하며 분석할 수 있는 나만의 다이어트와 건강 관리를 도와주는 코치를 만드는 법을 함께 살펴보겠습니다.


## MCP란 무엇인가?

### MCP의 개념

Model Context Protocol(MCP)는 Anthropic에서 개발한 오픈 프로토콜로, AI 모델이 외부 데이터 소스와 도구에 연결될 수 있도록 표준화 된 방법을 제공합니다. 

![](https://github.com/sbsong-git/gcp-fitness-mcp/blob/main/img/what-is-mcp.png?raw=true)

출처 : MCP란 무엇인가? API와 비교했을 때 어떤 장점이 있는가 | https://www.claudemcp.com/ko/blog/mcp-vs-api

> "MCP를 USB-C 포트에 비유할 수 있습니다. USB-C가 다양한 기기를 표준화된 방식으로 연결하듯, MCP는 AI 모델과 데이터 소스를 표준화 된 방식으로 연결합니다."

### MCP의 주요 장점

- **표준화된 연결**: 다양한 데이터 소스를 일관된 방식으로 AI 모델에 연결
- **보안성**: 안전한 데이터 교환을 위한 프로토콜 수준의 보안
- **확장성**: 새로운 데이터 소스 추가가 용이
- **실시간 연동**: 실시간으로 최신 데이터에 접근 가능

## 왜 건강 데이터에 MCP를 활용해야 할까?

### 기존 방식의 한계

기존에는 건강 데이터를 분석하기 위해:
- 복잡한 API 개발이 필요
- 데이터를 수동으로 내보내고 가공해야 함
- AI와의 연동을 위해 별도의 중간 서버가 필요

### MCP를 통한 혁신

MCP를 활용하면:
- **직접적인 대화**: "지난 한 달간의 수면 패턴을 분석해줘"라고 Claude에 직접 요청
- **실시간 분석**: 최신 건강 데이터를 바탕으로 즉시 인사이트 제공 - "어제 운동한 시간을 기준으로 오늘 식단을 작성해 줘"
- **개인화된 조언**: 개인의 데이터 패턴을 기반으로 한 맞춤형 건강 조언 - "과체중 위험군에게 도움되는 운동 방법을 알려줘"

이러한 개인 건강 데이터를 활용한 보다 더 사용자 중심의 진단과 조언이 가능한 나만의 AI 헬스 코치를 가질 수 있습니다.

## 구현 과정

### 1. 개발 환경 준비

먼저 필요한 도구들을 준비합니다:

```bash
# Python 라이브러리 설치
pip install mcp google-auth google-auth-oauthlib google-api-python-client

# Claude Desktop 앱 설치 (Windows/macOS)
https://claude.ai/download
```

### 2. Google Fitness API 설정

Google Cloud Console에서:
1. 새 프로젝트 생성

2. Fitness API 활성화

![](https://github.com/sbsong-git/gcp-fitness-mcp/blob/main/img/01.png?raw=true)

![](https://github.com/sbsong-git/gcp-fitness-mcp/blob/main/img/02.png?raw=true)

3. OAuth 2.0 클라이언트 ID 생성

![](https://github.com/sbsong-git/gcp-fitness-mcp/blob/main/img/03.png?raw=true)

![](https://github.com/sbsong-git/gcp-fitness-mcp/blob/main/img/04.png?raw=true)

4. 애플리케이션 유형/이름 설정 후 만들기 선택

![](https://github.com/sbsong-git/gcp-fitness-mcp/blob/main/img/05.png?raw=true)

5. 인증 정보 json 파일 다운로드

![](https://github.com/sbsong-git/gcp-fitness-mcp/blob/main/img/06.png?raw=true)


6. 파일 명을 credentials.json 으로 변경 후 MCP Fitness App 폴더를 만든 뒤 복사/이동


### 3. MCP 서버 구현

핵심이 되는 MCP 서버를 Python으로 구현합니다:

[fitness-mcp-server.py](https://github.com/sbsong-git/gcp-fitness-mcp/blob/main/fitness-mcp-server.py)

### 4. Claude Desktop 연동

Claude Desktop 설정 파일 (claude_desktop_config.json) 을 만들고 MCP 서버 설정을 등록합니다:

```json
{
  "mcpServers": {
    "google-fitness": {
      "command": "python",
      "args": ["path/to/your/fitness_mcp_server.py"]
    }
  }
}
```

Claude Desktop 설정 파일 위치

- macOS: ~/Library/Application Support/Claude/claude_desktop_config.json

- Windows: %APPDATA%\Claude\claude_desktop_config.json


### 5. Claude Desktop에 MCP 서버 등록

1. Claude Desktop 앱을 실행한 후, 앱 메뉴에서 "Settings..."를 선택합니다.

![](https://github.com/sbsong-git/gcp-fitness-mcp/blob/main/img/07.png?raw=true)

2. 왼쪽 바에서 "Developer"를 클릭한 다음 "Edit Config"를 클릭합니다. 

![](https://github.com/sbsong-git/gcp-fitness-mcp/blob/main/img/08.png?raw=true)

3. claude_desktop_config.json 설정 파일을 열어 위에서 제공한 MCP 설정 내용을 업데이트합니다.

![](https://github.com/sbsong-git/gcp-fitness-mcp/blob/main/img/09.png?raw=true)


### 6. Google 계정 연동 
1. Calude Desktop 재시작 후 대화 시작

![](https://github.com/sbsong-git/gcp-fitness-mcp/blob/main/img/10.png?raw=true)

(명시적으로 MCP를 사용한다고 표기 해 주는 것이 좋습니다)

2. MCP가 동작하며 별도의 브라우저가 열린 다음, Google 인증 절차가 시작됩니다.

![](https://github.com/sbsong-git/gcp-fitness-mcp/blob/main/img/11.png?raw=true)

![](https://github.com/sbsong-git/gcp-fitness-mcp/blob/main/img/12.png?raw=true)

![](https://github.com/sbsong-git/gcp-fitness-mcp/blob/main/img/13.png?raw=true)

![](https://github.com/sbsong-git/gcp-fitness-mcp/blob/main/img/13_a.png?raw=true)

(설정 완료 되면 위와 같은 메세지가 브라우저 상에서 표시 됩니다)


3. 데이터가 수집되며 클로드가 분석을 시작합니다.

![](https://github.com/sbsong-git/gcp-fitness-mcp/blob/main/img/14.png?raw=true)

![](https://github.com/sbsong-git/gcp-fitness-mcp/blob/main/img/15.png?raw=true)


## 실제 사용 경험

### 자연스러운 대화형 분석

MCP 연동 후 Claude와 나눌 수 있는 대화:

**사용자**: "이번 주 내 활동량은 어땠어?"

**Claude**: 걸음 수 데이터를 확인해보겠습니다. 

*[get_steps_data 도구 실행]*

이번 주 평균 일일 걸음 수는 8,247보였습니다. 주말에 활동량이 다소 줄어든 것으로 보입니다:
- 월요일: 9,832보 
- 화요일: 8,456보
- ...
- 일요일: 6,123보

WHO에서 권장하는 일일 10,000보에 조금 못 미치는 수준이네요. 주말 활동량을 늘려보시는 것이 어떨까요?

### 고급 분석 기능

구현된 시스템에서는 다음과 같은 분석이 가능합니다:

1. **활동 트렌드 분석**: 주간/월간 활동량 변화 추이
2. **수면 품질 평가**: 수면 시간, 깊은 수면 비율 분석
3. **건강 목표 추천**: 개인 데이터 기반 맞춤형 목표 설정
4. **상관관계 분석**: 활동량과 수면 품질의 상관관계 파악

![](https://github.com/sbsong-git/gcp-fitness-mcp/blob/main/img/16.png?raw=true)

(기존 분석 데이터에서 수면 품질 대체 데이터를 추가 한 결과물)


## 구현 시 주의사항

### 1. 데이터 프라이버시

건강 데이터는 매우 민감한 개인정보입니다:
- OAuth 2.0을 통한 안전한 인증
- 로컬 환경에서의 데이터 처리
- 필요한 최소한의 권한만 요청

### 2. API 제한사항

Google Fitness API의 제약사항을 고려해야 합니다:
- 일일 요청 한도 준수
- 데이터 가용성 확인 (사용자가 실제로 데이터를 기록하고 있는지)
- API 버전 업데이트 대응

### 3. 오류 처리

안정적인 서비스를 위한 오류 처리:
- 네트워크 연결 오류
- 인증 만료 처리
- 데이터 부재 상황 대응

## MCP를 통한 헬스케어 AI 코칭의 확장 가능성

### 다른 헬스케어 플랫폼 연동

MCP의 표준화된 방식 덕분에 다른 플랫폼 추가도 고려 해 볼 수 있습니다:
- Apple Health
- Samsung Health  
- Fitbit API
- Oura Ring API

### AI 분석 고도화

더욱 정교한 건강 분석을 위해:
- 머신러닝 모델 통합
- 개인화된 건강 예측
- 이상 패턴 감지 알림

## 2026년 Google Fitness API 지원 중단 대응

Google은 2026년 Fitness API 지원 중단을 발표했습니다. 이에 대한 대응 방안으로:

### Health Connect API로의 전환

- **Health Connect API**: Android 플랫폼 통합 건강 데이터 저장소
- **장점**: 더 풍부한 데이터 접근, 플랫폼 통합성
- **과제**: REST API가 아닌 Android 전용 API

### 마이그레이션 전략

1. **단계적 전환**: 현재 시스템을 유지하며 Health Connect 연동 준비
2. **하이브리드 접근**: Android 브릿지 앱을 통한 Health Connect 데이터 접근
3. **대체 플랫폼 연동**: 다른 헬스케어 플랫폼과의 연동 강화

## MCP를 활용한 헬스케어 AI 코칭을 만들고 난 뒤에 느낀 것들

### 개발 과정에서 얻은 교훈들

1. **MCP의 강력함**: 복잡한 API 연동을 단순한 도구로 추상화
2. **사용자 경험의 혁신**: 자연어로 데이터와 대화하는 새로운 패러다임
3. **확장성**: 하나의 프레임워크로 다양한 데이터 소스 통합 가능

### 실제 사용 효과는 굉장했다!

- **데이터 분석 시간 단축**: 수동 분석 대비 90% 시간 절약
- **인사이트 품질 향상**: AI의 패턴 인식으로 놓치기 쉬운 트렌드 발견
- **지속적인 동기부여**: 대화형 피드백으로 건강 관리 동기 유지

## 마무리

스마트워치가 개발 되고 난 뒤로, 헬스데이터를 이용한 많은 서비스들이 시장에 선보였습니다. 그 중에 기억이 남았던 것은, 다이어트 앱 중에서 추가적인 비용 (월 5만원 정도의 구독제)을 지불하여 개인 코칭을 받을수 있는 솔루션이었습니다.  비록 구독 비용과 피드백 퀄리티의 하락으로 해지 했지만, 개인 코칭을 받는 다는 느낌은 확실히 동기부여에 도움을 주었습니다.
이제 GenAI 를 기반으로 한 LLM 모델은 특정 분야에 특화된 모델을 필두로, 다양한 피드백을 사용자에게 제공하고 있습니다. 특히, MCP를 활용한 Google Fitness API 연동은 개인 건강 데이터 관리의 새로운 패러다임을 제시하고 있습니다.
복잡한 기술적 장벽 없이도 AI와 자연스럽게 대화하며 건강 데이터를 분석하고 개인화된 조언을 받을 수 있는 시대가 열린 것입니다.

건강한 삶을 위한 데이터 기반의 건강 코칭, 이제 AI와 함께 시작해보세요!

---

### 관련 자료

- [Anthropic MCP 공식 문서](https://docs.anthropic.com/en/docs/agents-and-tools/mcp)
- [Google Fitness API 가이드](https://developers.google.com/fit)
- [Claude Desktop 다운로드](https://claude.ai/download)

### 소스 코드

이 프로젝트의 전체 소스 코드는 [GitHub 리포지토리](https://github.com/sbsong-git/gcp-fitness-mcp) 에서 확인하실 수 있습니다.


---

*이 글은 개인적인 프로젝트 경험을 바탕으로 작성되었으며, 실제 구현 시 각자의 환경에 맞는 조정이 필요할 수 있습니다.*