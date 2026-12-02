---
layout: post
title: "AI 데일리 브리핑 — 12월 3일: AWS, AI 에이전트 통제용 신규 서비스 3종 공개"
date: 2026-12-03 07:00:00 +0900
categories: daily
---

AWS가 re:Invent 2026 2일차에 AI 에이전트의 신원과 권한을 관리하는 서비스 3종과 오픈웨이트 코딩 모델 'Ergo'를 공개했습니다. 국내에서는 대입 수시 논술시험에서 스마트안경을 이용한 부정행위가 확산되며 대학가가 대응 매뉴얼을 마련하는 중이고, 중국 빅테크들은 삼성전자·SK하이닉스에 최장 10년짜리 D램 장기공급계약을 요청한 것으로 알려졌습니다. 또한 미국 내에서는 중국산 오픈웨이트 모델 규제를 둘러싸고 OpenAI·앤스로픽과 엔비디아·마이크로소프트·메타 등이 입장차를 보인 바 있어, 관련 배경을 함께 짚었습니다.

## 오늘의 헤드라인

### 1. AWS re:Invent 2026, AI 에이전트 '거버넌스' 3종 세트 공개
AWS는 11월 30일부터 12월 4일까지 라스베이거스에서 열리는 re:Invent 2026의 2일차(12월 1~2일)에 AI 에이전트를 통제하기 위한 신규 서비스 3종을 발표했습니다. 에이전트마다 전용 자격증명(식별 정보)을 부여하는 'AWS IAM for Agents', 외부에서 에이전트의 행동 범위를 제한하는 'AWS Greenlight'(프리뷰), AWS·애저·구글클라우드에 걸쳐 등록되지 않은 에이전트까지 탐지하는 'AWS Continuum'(게이티드 프리뷰)이 그것입니다. 동시에 코딩과 에이전트 작업에 특화된 오픈웨이트 모델 'Amazon Ergo'를 허깅페이스에 가중치 형태로 공개했고, 1.6Tbps 처리량을 지원하는 신형 네트워크 카드 'Nitro v7'과 신규 Graviton 인스턴스도 함께 발표했습니다.

맷 가먼 AWS CEO는 AI 에이전트를 AWS 서비스를 쓰는 "새로운 슈퍼유저"로 규정하며 "에이전틱 시대의 전체 스택을 제공하겠다"고 밝혔습니다. 사람이 아닌 소프트웨어 에이전트가 클라우드 자원에 직접 접근해 작업을 수행하는 사례가 늘면서, 누가(또는 무엇이) 어떤 권한으로 행동하는지를 추적·제한하는 문제가 업계 전반의 화두로 떠올랐다는 점에서 이번 발표의 의미가 있습니다.

### 2. 대입 수시 논술시험장서 스마트안경 부정행위 적발 — 대학가 대응 비상
올가을 연세대(10월 10일, 국내 입시에서 첫 실제 적발 사례)와 서울시립대 수시 논술시험에서 AI 기능이 탑재된 스마트안경을 이용한 부정행위가 잇따라 적발됐습니다. 서울시립대는 적발 학생들을 고소하고 3년간 응시자격을 박탈하는 조치를 내렸습니다. 교육부는 감독관용 대응 매뉴얼을 전국 대학에 배포했고, 한국대학교육협의회는 적발 시 10년간 다른 대학 입학까지 제한하는 공동 대응을 197개 회원대학과 추진하고 있습니다. 일부 대학은 토시·앞치마 착용, 지정 펜 사용 등 복장 규제까지 검토 중인 것으로 전해졌습니다.

착용형(웨어러블) AI 기기가 저렴해지고 소형화되면서 평가·인증 제도 자체가 시험대에 오르고 있다는 점에서 단순한 입시 부정 사건을 넘어서는 함의가 있습니다.

### 3. 중국 빅테크 3사, 삼성·SK하이닉스에 '10년 장기' D램 계약 요청
알리바바·텐센트·바이트댄스 등 중국 클라우드 업체들이 AI 서버 수요 급증에 대응해 삼성전자·SK하이닉스에 통상 3~5년보다 훨씬 긴 최장 10년(2035년까지) 서버용 D램 장기공급계약을 요청했다는 보도가 지난 10월 나왔습니다. 다만 두 회사 모두 2027~2028년 생산능력의 상당 부분을 이미 기존 대형 고객에 배정한 상태입니다. SK하이닉스는 14개 대형 고객에 절반 이상을, 삼성전자는 최대 80%까지 배정한 것으로 전해져 중국 측이 신규 물량을 확보하기는 쉽지 않은 상황입니다. 중국 측은 동시에 창신메모리(CXMT) 등 자국 공급망 다변화도 함께 추진하고 있는 것으로 알려졌습니다.

### 4. 中 오픈웨이트 AI 모델 美 규제 놓고 업계 의견 충돌 (배경)
트럼프 행정부가 문샷AI의 '키미 K3' 등 중국산 오픈웨이트 모델의 미국 내 사용을 규제하는 방안을 검토해온 것으로 전해졌습니다. OpenAI와 앤스로픽은 국가안보와 증류(distillation, 다른 모델의 출력을 학습해 성능을 베끼는 기법) 위험을 이유로 규제를 요청했고, 반대로 엔비디아·마이크로소프트·메타 등 20여 개 기업은 오픈웨이트 모델까지 포괄적으로 막아서는 안 된다는 연대서한을 제출했습니다. 백악관 AI 고문 데이빗 색스는 폐쇄형 모델 업체들의 규제 요청을 "경쟁을 규제로 해결하려는 자백"이라고 비판한 바 있습니다. 이 사안은 올해 7월 보도를 기준으로 하며, 이후 추가 전개는 아직 확인되지 않았습니다.

## 오늘의 딥다이브: AI 에이전트 시대, 왜 '신원과 권한 관리'가 화두가 됐나
AWS가 re:Invent 2026에서 공개한 IAM for Agents, Greenlight, Continuum 세 서비스는 모두 하나의 질문을 겨냥하고 있습니다. "사람이 아닌 AI 에이전트가 클라우드 자원을 직접 조작할 때, 누가 그 행동을 책임지고 통제할 것인가." 지금까지 클라우드의 접근 권한 관리(IAM, Identity and Access Management)는 사람 사용자나 서버 애플리케이션을 전제로 설계돼 있었습니다. 그런데 AI 에이전트는 스스로 판단해 여러 단계의 작업을 연쇄적으로 수행하고, 때로는 다른 에이전트를 호출하거나 새로운 리소스를 생성하기도 합니다. 기존의 정적인 권한 부여 방식으로는 이런 동적인 행동을 추적하기 어렵다는 문제가 있었습니다.

AWS IAM for Agents는 이런 배경에서 에이전트 하나하나에 고유한 자격증명을 부여해, 사람 계정의 권한을 빌려 쓰던 기존 방식에서 벗어나 에이전트의 행동을 개별적으로 추적할 수 있게 합니다. AWS Greenlight는 한발 더 나가 에이전트가 실제로 어떤 행동 범위까지 허용되는지를 외부에서 선언적으로 제한하는 역할을 합니다. 가장 눈에 띄는 것은 AWS Continuum으로, 이는 AWS뿐 아니라 애저·구글클라우드에 걸쳐 등록되지 않은(섀도) 에이전트까지 탐지하도록 설계됐습니다. 즉 한 클라우드 안에서만 관리하는 것이 아니라, 조직이 알지 못하는 사이 여러 클라우드에 퍼진 에이전트의 존재 자체를 찾아내려는 시도입니다.

맷 가먼 CEO가 에이전트를 "새로운 슈퍼유저"라고 표현한 것은 이 변화의 핵심을 짚습니다. 슈퍼유저는 강력한 권한을 가진 만큼 잘못 다루면 피해 범위도 크다는 뜻을 함께 담고 있습니다. 실제로 AI 에이전트가 실수로 혹은 악의적인 입력(프롬프트 인젝션 등)에 의해 권한을 넘어선 행동을 하면, 개별 명령 하나가 아니라 연쇄적인 작업 전체가 잘못된 방향으로 진행될 위험이 있습니다. 이번 발표는 그런 위험을 줄이기 위한 '통제 계층'을 클라우드 인프라 차원에서 표준화하려는 시도로 볼 수 있습니다.

같은 날 공개된 오픈웨이트 모델 'Amazon Ergo'와 1.6Tbps급 네트워크 카드 'Nitro v7'도 같은 맥락에서 읽을 필요가 있습니다. 에이전트가 늘어날수록 처리해야 할 트래픽과 연산량도 커지는데, AWS는 이를 뒷받침하는 하드웨어 인프라(네트워크 카드, 서버 인스턴스)와 에이전트 전용 모델을 함께 내놓으며 "에이전틱 시대의 전체 스택"을 자사 생태계 안에서 제공하겠다는 전략을 분명히 했습니다. 통제 서비스와 인프라·모델을 동시에 묶어 내놓은 것은, 클라우드 사업자가 에이전트의 '실행 환경'과 '감시 체계'를 함께 쥐는 것이 다음 경쟁의 핵심이 될 것이라는 판단을 보여줍니다.

다만 Greenlight와 Continuum이 모두 프리뷰 또는 게이티드 프리뷰 단계라는 점은 이 기술이 아직 실험적 성격을 띠고 있음을 시사합니다. 여러 클라우드에 걸친 에이전트 탐지가 실제로 얼마나 정확하게 작동할지, 그리고 경쟁 클라우드 사업자들(마이크로소프트 애저, 구글클라우드)이 유사한 통제 체계를 어떻게 내놓을지가 앞으로 지켜볼 지점입니다.

## 소스
- [TechTimes - AWS re:Invent 2026: Garman Says AI Agent Traffic Bursts Over 100 Gbps, Nitro v7 Card Hits 1,600 Gbps](https://www.techtimes.com/articles/331995/20261202/aws-reinvent-2026-garman-says-ai-agent-traffic-bursts-over-100-gbps-nitro-v7-card-hits-1600-gbps.htm)
- [Forbes - AWS Gives AI Agents Their Own IDs To Get Them Out Of The Pilot Stage](https://www.forbes.com/sites/jonmarkman/2026/12/02/aws-gives-ai-agents-their-own-ids-to-get-them-out-of-the-pilot-stage/)
- [NewsLantern - AWS re:Invent 2026 Day Two: Aurora Database Branching for AI Agents](https://newslantern.com/news/26383/2026-12-02/aws-re-invent-2026-day-two-aurora-database-branching-for-ai-agents)
- [Logicata - 31 Announcements From AWS re:Invent 2026 Keynote](https://www.logicata.com/blog/31-announcements-aws-reinvent-2026-keynote/)
- [SBS - 수시 논술시험장 스마트안경 부정행위](https://biz.sbs.co.kr/amp/article/20000344480)
- [서울신문 - 관련 보도](https://www.seoul.co.kr/news/newsView.php?id=20261014008009)
- [세계일보 - 관련 보도](https://www.segye.com/newsView/20261118517040)
- [SamMobile - Chinese tech giants want long-term memory contracts from Samsung](https://www.sammobile.com/news/chinese-tech-giants-buy-samsung-memory-chips-long-time/)
- [AndroidHeadlines - Samsung poised to offer long-term memory contracts to Chinese tech firms](https://www.androidheadlines.com/2026/10/samsung-poised-to-offer-long-term-memory-contracts-to-chinese-tech-firms.html)
- [딜사이트 - 관련 보도](https://dealsite.co.kr/articles/169685)
- [Axios - OpenAI, Anthropic push Trump admin on open models from China](https://axios.com/2026/07/22/openai-anthropic-open-models-trump-china)
- [Fox Business - Nvidia, Microsoft urge US to avoid broad restrictions on open AI models](https://foxbusiness.com/technology/nvidia-microsoft-urge-us-avoid-broad-restrictions-open-ai-models)
- [Axios - Anthropic open-weight ban China, Dario Amodei](https://axios.com/2026/07/27/anthropic-open-weight-ban-china-dario-amodei)
</content>
