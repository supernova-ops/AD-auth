# AD-auth

AWS 환경에서 SAML 인증을 통해 LiteLLM의 개인별 처리를 구현할 때 필요한 핵심 요소들을 인프라, 인증/식별, 데이터/관리 3가지 카테고리로 나누어 정리해 드릴게요.
1. 인프라 및 네트워크 요소 (Infrastructure)
LiteLLM이 AWS 위에서 안정적으로 돌아가고 AD와 통신하기 위한 물리적/논리적 구성 요소입니다.
 * Identity Provider (IdP): 기업 내 Active Directory (AD) 또는 Azure AD (Entra ID). 사용자 정보의 원천입니다.
 * AWS IAM Identity Center (구 AWS SSO): SAML 2.0 프로토콜을 통해 기업 AD와 AWS 간의 신뢰 관계를 맺어주는 서비스입니다.
 * Application Load Balancer (ALB): * 사용자의 요청을 처음 받는 관문입니다.
   * 핵심 기능: ALB의 '인증(Authenticate)' 액션을 사용하여 SAML 인증을 강제하고, 인증된 사용자 정보를 뒷단으로 넘겨줍니다.
 * LiteLLM Proxy Server: EC2, ECS(Fargate), 또는 EKS 위에서 구동되는 실제 LiteLLM 엔진입니다.
2. 인증 및 식별 요소 (Auth & Identity)
사용자가 누구인지 알아내고 그 정보를 LiteLLM에 전달하는 매개체들입니다.
 * SAML Assertion: AD 인증 성공 후 발급되는 XML 데이터입니다. 여기에 사용자의 이메일(Email), 성함, 소속 그룹(Group) 정보가 담깁니다.
 * HTTP Custom Headers: * ALB나 API Gateway가 SAML 토큰을 해석한 뒤, LiteLLM이 읽기 쉬운 형태로 변환한 값입니다.
   * 예: X-User-Email, X-User-Role, x-amzn-oidc-data 등.
 * JWT (JSON Web Token): 인증 정보를 안전하게 주고받기 위해 인코딩된 토큰 형태입니다.
3. 개인별 처리 및 제어 요소 (Management & Data)
식별된 사용자를 바탕으로 실제 '제한'과 '추적'을 담당하는 요소입니다.
 * LiteLLM 데이터베이스 (PostgreSQL): * 가장 중요한 요소입니다. 사용자별 설정값(설정된 예산, 현재까지 쓴 비용)을 저장합니다.
   * LiteLLM Proxy는 이 DB가 있어야만 재시작 후에도 개인별 사용량을 기억합니다.
 * Virtual Keys (가상 키): * AD 사용자 1명당 1개의 가상 키를 할당하거나, 사용자 ID 자체를 키로 활용합니다.
 * Quotas & Budgets (할당량): * max_budget: 개인별 월간/일간 지출 한도 (예: $10/month).
   * tpm_limit / rpm_limit: 분당 토큰/요청 수 제한.
 * Observability Tools (로깅/모니터링):
   * Langfuse 또는 Helicone: 누가 어떤 질문을 했고 토큰을 얼마나 썼는지 시각화합니다.
   * AWS CloudWatch: 시스템 로그 및 에러 모니터링.
4. 요약표: 요소별 역할
| 요소 | 역할 | 비고 |
|---|---|---|
| AD (SAML) | "너 우리 회사 직원 맞아?" (인증) | IdP 역할 |
| ALB | "이 사람 이메일은 이거야" (식별자 전달) | 인증 프록시 역할 |
| LiteLLM DB | "이 사람은 이번 달에 5달러 썼어" (데이터 저장) | Persistence Layer |
| LiteLLM Config | "5달러 넘으면 차단해" (정책 실행) | Policy Engine |
💡 다음 단계 제언
이 요소들 중 **"LiteLLM이 DB(Postgres)와 연결되어 사용자별 예산을 관리하는 구체적인 설정법"**이 궁금하신가요? 아니면 **"AWS ALB에서 SAML 정보를 헤더로 넘기는 방법"**이 더 궁금하신가요?
