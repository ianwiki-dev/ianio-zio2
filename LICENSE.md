TSL v1 (TSL Public License Version 1.0)
Canonical URL: https://tsl-v1.ianwiki.kr | SPDX: LicenseRef-TSL-1.0
English Official Text
TSL v1 (TSL Public License Version 1.0)
Canonical URL: https://tsl-v1.ianwiki.kr

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, subject to the following conditions:

1. Permissions
- You may use, copy, execute, and deploy the Software for any personal,
  non-commercial, or commercial purpose (including websites, wikis, and applications).
- You may inspect, modify, and create derivative works of any part of the
  Software, including core modules.
- You may distribute or share the Software and its derivative works, either
  free of charge or for a fee, provided that this full license text is retained.

2. Mandatory Copyright Notice and Source Code Link
- [Copyright Notice Retention] You MUST NOT remove, omit, obscure, or alter the
  copyright notices of the Software (including the original author's name,
  nickname, and attribution links) in code comments, distributions, or user
  interfaces.
- [Source Code Link in User Interface] Any service, website, or application that
  uses, deploys, or exposes the Software or any derivative work to users MUST
  display, in a persistent and readily visible location of its user interface
  (such as the footer), (i) the copyright notice referred to above and (ii) a
  hyperlink to the publicly accessible repository containing the complete
  corresponding source code, including all modifications, as required by
  Section 4. Such notice and link MUST NOT be removed, hidden, disabled,
  obscured, or rendered illegible or inaccessible by any means (including
  styling, scripting, or conditional display).
- [License Notice] The fact that the Software is licensed under "TSL v1" and
  this full license text (including the canonical URL https://tsl-v1.ianwiki.kr) MUST
  NOT be removed or altered.

3. Mandatory License Retention & Incompatibility (Copyleft)
- [Copyleft] Any distribution, sharing, or public deployment of the Software or
  derivative works thereof MUST be licensed under the exact same "TSL v1"
  license and include this full license text. Relicensing or proprietary lock-in
  is strictly prohibited.
- [Compatibility and Third-Party Components]
  (a) Other Versions of TSL. The Software and any derivative work thereof MUST NOT
  be combined, merged, linked so as to form a single combined work, or otherwise
  made compatible with code governed by any other version of TSL.
  (b) Third-Party Libraries Permitted. Notwithstanding paragraph (a), You MAY use,
  bundle, import, link to, or otherwise combine the Software with libraries,
  frameworks, packages, or other components that are governed by licenses other
  than TSL ("Third-Party Components"), provided that such use is lawful and
  consistent with the terms of the licenses governing those Third-Party Components.
  (c) Separate Licensing. Third-Party Components remain governed solely by their
  own respective licenses. Nothing in this License grants You any right in any
  Third-Party Component, nor does it modify, supersede, or relicense any
  Third-Party Component. You are solely responsible for complying with all terms
  of such licenses, including any attribution, notice, and distribution
  requirements.
  (d) Scope of License Retention. The obligations of this Section 3 apply to the
  Software, its derivative works, Connected Code, and Operational Materials only, and do not require Third-Party
  Components to be relicensed under TSL v1. You MUST NOT represent that any
  Third-Party Component is licensed under TSL v1.
  (e) No Circumvention. The use of Third-Party Components does not entitle You to
  remove, alter, or circumvent the license retention obligations applicable to
  the Software, nor to relicense the Software or any portion of it under any
  third-party license.
  (f) Conflicting Licenses. If the license governing a Third-Party Component would
  require the Software or any derivative work thereof to be relicensed, disclosed,
  or distributed under terms other than this License, You MUST NOT combine the
  Software with that Third-Party Component.
  (g) No Liability for Third-Party Components. The authors and copyright holders
  make no representation or warranty regarding the compatibility, legality, or
  fitness of any Third-Party Component, and shall have no liability arising from
  Your use or combination of any Third-Party Component with the Software.

- [Network and Server-Side Code] The obligations of this Section 3 extend to
  all server-side and backend code that interacts with the Software or any
  derivative work through network communication, API calls, remote procedure
  calls, webhooks, message queues, or a microservice architecture, and that
  is operated together with the Software to provide the service ("Connected
  Code"). Connected Code MUST be licensed under the exact same "TSL v1"
  license, and MUST be made available in accordance with Section 4, regardless
  of whether the Software or Connected Code is distributed to users or is
  merely run on a server and accessed remotely. Connected Code does not include
  Third-Party Components, which remain governed by paragraphs (b) through (d)
  of the preceding bullet.

- [Complete Operational Materials] The obligations of this Section 3 also cover
  all materials necessary to build, configure, deploy, and run the Software and
  Connected Code in a functioning state ("Operational Materials"), including
  without limitation: database schemas, table definitions (DDL), and migration
  scripts; Dockerfiles and container or orchestration configurations;
  infrastructure-as-code definitions; build scripts; environment and
  configuration templates; and CI/CD pipeline scripts. Operational Materials
  MUST be licensed under the exact same "TSL v1" license and made available
  under Section 4. You MUST NOT withhold, omit, or obfuscate any Operational
  Materials, nor arrange the release or deployment of the Software in any
  manner (whether technical, contractual, or otherwise) that prevents or
  impedes others from building, running, or modifying the Software. Credentials,
  secrets, API keys, private keys, and personal or user data are excluded (except Execution Authorization
  Materials as provided in the Anti-Lock-In bullet below), and
  MUST be replaced in the published materials by placeholder templates.

- [Audit and Verification] Where there are reasonable grounds to suspect a
  violation of this License, You MUST, within fourteen (14) days of a written
  request from the original author or copyright holder, demonstrate that the
  source code published under Section 4 is identical in all respects to the code
  actually running on Your production servers. Such demonstration MUST consist of
  verifiable evidence reasonably sufficient for that purpose (for example,
  commit hashes, reproducible build results, checksums or signed build artifacts
  of the deployed version, and deployment records) and, where reasonably
  requested, access for inspection. You are not required to disclose credentials,
  secrets, or personal data. Failure to respond within that period, or to provide
  sufficient evidence, creates a rebuttable presumption that You have violated
  this License.

- [Anti-Lock-In: No Hardware or DRM Locks] You MUST NOT prevent, restrict, or
  impede any person who lawfully receives the Software or a derivative work from
  installing and executing modified versions of it on the devices or servers on
  which it is deployed or distributed to that person, or which that person
  controls, by means of encryption keys, digital signature verification, secure
  boot or attestation, license-key or activation checks, digital rights
  management (DRM), hardware or firmware restrictions, or any other technical,
  contractual, or other measure. You MUST NOT disable, degrade, or revoke any
  functionality merely because the Software has been modified. Where any such
  measure is used, You MUST provide, free of charge and without undue delay, all
  encryption keys, signing keys, certificates, tokens, passphrases, and other
  information necessary to install and execute modified versions in the same
  manner as the original ("Execution Authorization Materials"), together with
  instructions for their use. The exclusion of credentials and secrets in the
  Operational Materials bullet above does not apply to Execution Authorization
  Materials; however, this bullet does not require disclosure of credentials that
  grant access to personal or user data or to third-party systems. Nothing in
  this bullet requires You to run unreviewed third-party code on Your own
  production servers that serve other users, provided that You do not prevent
  recipients from running modified versions on instances they control.

4. Source Code Availability
- [Public Repository] Upon any distribution, deployment, or public provision of
  a service that uses the Software or any derivative work, You MUST
  simultaneously make the complete corresponding source code (the Software, all
  modifications, all derivative works, all Connected Code, and all Operational Materials; the
  "Complete Source Code") available in a publicly accessible repository (such as Git).
- [No Barriers to Access] The Complete Source Code MUST be downloadable in its
  entirety, immediately, free of charge, and without registration, login,
  application, approval, payment, or any other condition or restriction on
  access.
- [Currency and Continuity] The repository MUST reflect the version actually
  deployed or distributed, MUST be updated at the time of each deployment or
  distribution, and MUST remain available for as long as the service or
  distribution continues. The link required by Section 2 MUST point to this
  repository.

5. Automatic Termination
- [Termination upon Violation] If You violate any term of this License, including
  by withholding or failing to publish the Complete Source Code, or removing,
  hiding, or disabling the copyright notice or the source code link required by
  Section 2, ALL rights granted to You under this License terminate
  automatically, immediately, and permanently, without notice or any opportunity
  to cure.
- [No Reinstatement] Termination is not reversed by any subsequent cure,
  including a later publication of the source code. Rights are reinstated only by
  the express written agreement of the original author or copyright holder.
- [Effect of Termination] Upon termination, You MUST immediately cease all use,
  copying, deployment, and distribution of the Software and its derivative
  works. Any further use is unauthorized and constitutes copyright infringement.
  Termination does not limit any other right or remedy available to the original
  author or copyright holder under applicable law. Licenses of third parties who
  lawfully received copies from You, and who themselves comply with this License,
  are not terminated by reason of Your violation.

6. Patent Provisions
- [Patent Grant] Subject to the terms of this License, the original author
  hereby grants to each person who lawfully uses the Software in compliance with
  this License a perpetual, worldwide, non-exclusive, royalty-free, irrevocable
  (except as provided in this Section 6 and Section 5) patent license, under
  all patent claims now or hereafter owned or controlled by the original author
  that are necessarily infringed by the Software as made available by the
  original author, to make, have made, use, sell, offer to sell, import, run,
  and otherwise deal in the Software and its derivative works under this License.
- [Patent Retaliation] If You, or any entity that controls, is controlled by, or
  is under common control with You, institute or join any patent litigation
  (including a lawsuit, cross-claim, counterclaim, arbitration, or administrative
  or trade-commission proceeding) alleging that the Software, any derivative
  work, or any service operated with them infringes a patent, then ALL rights
  granted to You under this License, including the patent license in this
  Section 6, terminate automatically, immediately, and permanently, effective
  retroactively as of the date on which such litigation was instituted. This
  termination is not reversed by the withdrawal, dismissal, settlement, or
  outcome of such litigation, and rights are reinstated only by the express
  written agreement of the original author or copyright holder.
- [Patent Ambush and Open Patents] If You modify the Software, create a
  derivative work, or contribute to the Software (including Connected Code and
  Operational Materials), then, with respect to every patent claim (whether
  granted, pending, or filed or acquired after such modification) that is owned
  or controlled by You or Your affiliates and is necessarily infringed by the
  Software, Your modifications, or Your derivative works, You hereby grant to
  every licensee whose rights under this License have not terminated a
  perpetual, worldwide, non-exclusive, royalty-free, irrevocable patent license
  to make, have made, use, sell, offer to sell, import, run, and otherwise deal
  in the Software and its derivative works under this License. You MUST NOT
  demand, charge, or collect any royalty, fee, or other consideration for such
  use from any such licensee, nor assert any such patent claim against them.
- [No Circumvention by Transfer] You MUST NOT avoid the obligations of this
  Section 6 by assigning, exclusively licensing, or otherwise transferring any
  such patent claim to any third party, including an affiliate or intermediary.
  Any transfer MUST be made expressly subject to the patent licenses granted in
  this Section 6, and the transferee is bound by them. A transfer made
  without such condition does not release You from these obligations.
- [Scope; No Implied Licenses] The patent licenses in this Section 6 extend only
  to the Software and its derivative works and do not extend to any Third-Party
  Component or to any combination with a Third-Party Component. Except as
  expressly stated in this Section 6, no patent license or other right is
  granted by implication, estoppel, or otherwise.

7. Disclaimer of Warranty
THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
한국어 공식 전문 (Korean Reference Text)
TSL v1 (TSL Public License Version 1.0)
공식 주소: https://tsl-v1.ianwiki.kr

본 소스코드 및 관련 파일(이하 "소프트웨어")을 취득하는 모든 사람에게
아래의 조건을 준수하는 것을 전제로 소프트웨어를 사용할 수 있는 권한을 무상으로 부여합니다.

1. 허용 범위 (Permissions)
- 개인적, 비상업적 또는 상업적(영리) 목적의 모든 프로젝트(웹사이트, 위키, 애플리케이션 등)
  구축, 실행, 복제 및 사용
- 핵심 코어를 포함한 모든 소스 코드의 자유로운 열람, 수정 및 2차 저작물 작성
- 본 라이선스 전문을 그대로 유지하는 조건 하의 무상 또는 유상 재배포 및 공유

2. 저작권 표시 및 소스코드 링크 의무 (Mandatory Copyright Notice and Source Code Link)
- [저작권 표시 유지] 사용자는 코드 주석, 배포물 또는 서비스 화면에서 원저작자의 이름,
  닉네임, 출처 링크를 포함한 본 소프트웨어의 저작권 표시(Copyright Notice)를 삭제,
  누락, 은폐 또는 변경할 수 없습니다.
- [UI 내 소스코드 링크] 본 소프트웨어 또는 그 파생 저작물을 사용, 배포하거나 이용자에게
  제공하는 모든 서비스, 웹사이트 및 애플리케이션은 서비스 화면의 상시 눈에 띄는 위치
  (푸터 등)에 (i) 위의 저작권 표시와 (ii) 제4조에 따라 수정 사항을 포함한 전체 소스코드를
  공개한 저장소로의 링크를 표시해야 합니다. 이 표시와 링크는 스타일링, 스크립트, 조건부
  표시 등 어떠한 방법으로도 삭제, 숨김, 비활성화, 은폐하거나 식별 또는 접근이 불가능하게
  만들 수 없습니다.
- [라이선스 표시] 본 소프트웨어가 'TSL v1' 라이선스 하에 있다는 사실과 본 라이선스
  전문(공식 주소 https://tsl-v1.ianwiki.kr 및 LICENSE 명시)은 삭제하거나 변경할 수 없습니다.

3. 필수 유지 및 금지 사항 (Copyleft & Incompatibility)
- [라이선스 유지 의무] 본 소프트웨어 또는 이를 활용한 파생 저작물을 재배포, 공유 또는
  서비스할 경우, 반드시 동일한 'TSL v1' 라이선스를 적용하고 본 전문을 포함해야 합니다.
  (다른 라이선스로의 변경 및 독점화 금지)
- [호환 범위 및 제3자 구성요소]
  (a) TSL 타 버전. 본 소프트웨어 및 이를 활용한 파생 저작물은 TSL의 다른 어떠한
  버전이 적용된 코드와도 결합, 병합하거나, 하나의 결합 저작물을 이루도록 연결하거나,
  그 밖의 방법으로 호환되게 할 수 없습니다.
  (b) 타 라이선스 라이브러리 허용. 위 (a)항에도 불구하고, 사용자는 TSL이 아닌 다른
  라이선스가 적용된 라이브러리, 프레임워크, 패키지 및 기타 구성요소(이하 "제3자
  구성요소")를 본 소프트웨어와 함께 사용, 포함, 임포트, 연결 또는 결합할 수 있습니다.
  다만, 그 사용은 적법해야 하며 해당 제3자 구성요소에 적용되는 라이선스의 조건에
  부합해야 합니다.
  (c) 별도 라이선스 적용. 제3자 구성요소에는 각자의 라이선스만이 적용됩니다. 본
  라이선스는 제3자 구성요소에 대한 어떠한 권리도 부여하지 않으며, 이를 변경, 대체
  또는 재라이선스하지 않습니다. 저작권 표시, 고지 및 배포 요건을 포함하여 해당
  라이선스의 모든 조건을 준수할 책임은 전적으로 사용자에게 있습니다.
  (d) 라이선스 유지 의무의 범위. 본 제3조의 의무는 본 소프트웨어, 그 파생
  저작물, 연계 코드 및 운영 자료에만 적용되며, 제3자 구성요소를 'TSL v1'로 재라이선스할 것을 요구하지
  않습니다. 사용자는 제3자 구성요소가 'TSL v1' 라이선스 하에 있는 것처럼 표시해서는
  안 됩니다.
  (e) 우회 금지. 제3자 구성요소를 사용하더라도, 본 소프트웨어에 적용되는 라이선스
  유지 의무를 삭제, 변경 또는 우회하거나, 본 소프트웨어의 전부 또는 일부를 타
  라이선스로 재라이선스할 권리가 생기지 않습니다.
  (f) 충돌하는 라이선스. 제3자 구성요소의 라이선스가 본 소프트웨어 또는 그 파생
  저작물을 본 라이선스 외의 조건으로 재라이선스, 공개 또는 배포할 것을 요구하는
  경우, 사용자는 본 소프트웨어를 해당 제3자 구성요소와 결합해서는 안 됩니다.
  (g) 제3자 구성요소에 대한 면책. 저작자 및 저작권자는 제3자 구성요소의 호환성,
  적법성 또는 적합성에 대하여 어떠한 진술이나 보증도 하지 않으며, 사용자가 제3자
  구성요소를 본 소프트웨어와 함께 사용하거나 결합함으로써 발생하는 어떠한 책임도
  지지 않습니다.

- [네트워크 및 서버 측 코드] 본 제3조의 의무는 본 소프트웨어 또는 그 파생 저작물과
  네트워크 통신, API 호출, 원격 프로시저 호출, 웹훅, 메시지 큐 또는 마이크로서비스
  구조를 통해 연동되고 서비스 제공을 위해 본 소프트웨어와 함께 운영되는 모든 서버 측 및
  백엔드 코드(이하 "연계 코드")에도 확장 적용됩니다. 연계 코드는 반드시 동일한
  'TSL v1' 라이선스를 적용해야 하며, 본 소프트웨어나 연계 코드가 이용자에게 배포되는지,
  아니면 서버에서 구동되며 원격으로만 접속되는지와 관계없이 제4조에 따라 공개해야
  합니다. 제3자 구성요소는 연계 코드에 포함되지 않으며, 앞선 항목의 (b)항부터 (d)항이
  적용됩니다.

- [운영 자료 전면 공개] 본 제3조의 의무는 본 소프트웨어 및 연계 코드를 정상적으로
  빌드, 설정, 배포 및 실행하는 데 필요한 모든 자료(이하 "운영 자료")에도 적용됩니다.
  운영 자료에는 데이터베이스 스키마, 테이블 정의(DDL) 및 마이그레이션 스크립트,
  Dockerfile 및 컨테이너·오케스트레이션 설정, 인프라 코드(IaC), 빌드 스크립트, 환경 및
  설정 템플릿, CI/CD 스크립트가 포함되며 이에 한정되지 않습니다. 운영 자료는 반드시
  동일한 'TSL v1' 라이선스를 적용하고 제4조에 따라 공개해야 합니다. 사용자는 운영
  자료의 일부를 숨기거나 누락하거나 난독화할 수 없으며, 기술적·계약적 또는 그 밖의
  방법으로 타인이 본 소프트웨어를 빌드, 실행 또는 수정하는 것을 막거나 방해하도록
  배포나 서비스를 구성해서도 안 됩니다. 다만 인증정보, 비밀 키, API 키, 개인정보 및
  이용자 데이터는(아래 [하드웨어·DRM 잠금 금지] 항목의 실행 인증 자료는
  제외하고) 공개 대상에서 제외하며, 공개 자료에서는 자리표시자(placeholder)
  템플릿으로 대체해야 합니다.

- [감사 및 소명 의무] 본 라이선스를 위반했다고 의심할 합리적인 정황이 있는 경우,
  사용자는 원저작자 또는 저작권자의 서면 요청을 받은 날부터 14일 이내에, 제4조에 따라
  공개한 소스코드가 실제 운영 서버에서 구동되는 코드와 모든 면에서 동일함을 증명해야
  합니다. 증명은 이를 위해 합리적으로 충분한 검증 가능한 자료(예: 커밋 해시, 재현
  가능한 빌드 결과, 배포 버전의 체크섬 또는 서명된 빌드 산출물, 배포 기록)로 해야 하며,
  합리적으로 요청되는 경우 열람을 위한 접근을 허용해야 합니다. 인증정보, 비밀 키 및
  개인정보의 공개는 요구되지 않습니다. 위 기간 내에 응답하지 않거나 충분한 증거를
  제공하지 못한 경우, 본 라이선스를 위반한 것으로 추정됩니다(반증 가능).

- [하드웨어·DRM 잠금 금지] 사용자는 본 소프트웨어 또는 파생 저작물을 적법하게 취득한
  사람이, 자신에게 배포·제공되었거나 자신이 통제하는 기기나 서버에서 수정된 버전을 설치하고
  실행하는 것을, 암호화 키, 전자서명 검증, 보안 부팅 또는 인증(attestation), 라이선스 키
  또는 활성화 확인, 디지털 저작권 관리(DRM), 하드웨어 또는 펌웨어 제한, 그 밖의 기술적·
  계약적 또는 다른 어떠한 수단으로도 막거나 제한하거나 방해할 수 없습니다. 또한 본
  소프트웨어가 수정되었다는 이유만으로 어떠한 기능도 비활성화, 저하 또는 철회해서는 안
  됩니다. 위와 같은 수단을 사용하는 경우, 사용자는 수정된 버전을 원본과 동일한 방식으로
  설치하고 실행하는 데 필요한 모든 암호화 키, 서명 키, 인증서, 토큰, 암호문 및 기타
  정보(이하 "실행 인증 자료")를 그 사용 방법과 함께 무상으로 지체 없이 제공해야 합니다.
  앞선 운영 자료 항목의 인증정보 및 비밀 정보 제외 규정은 실행 인증 자료에는 적용되지
  않습니다. 다만 본 항목은 개인정보나 이용자 데이터 또는 제3자 시스템에 대한 접근 권한을
  부여하는 인증정보의 공개를 요구하지 않습니다. 또한 본 항목은 사용자에게 다른 이용자를
  대상으로 서비스하는 자신의 운영 서버에서 검증되지 않은 제3자 코드를 실행하도록
  요구하지 않으며, 다만 수령자가 자신이 통제하는 인스턴스에서 수정된 버전을 실행하는
  것을 막아서는 안 됩니다.

4. 소스코드 제공 의무 (Source Code Availability)
- [공개 저장소] 본 소프트웨어 또는 그 파생 저작물을 이용한 서비스를 배포, 구동 또는
  공개적으로 제공하는 경우, 사용자는 그와 동시에 전체 소스코드(본 소프트웨어, 모든 수정
  사항, 모든 파생 저작물, 모든 연계 코드 및 모든 운영 자료를 포함하며, 이하 "전체 소스코드")를 누구나
  접근할 수 있는 공개 저장소(Git 등)에서 제공해야 합니다.
- [접근 장벽 금지] 전체 소스코드는 무상으로, 별도의 가입, 로그인, 신청, 승인, 결제 기타
  접근에 대한 어떠한 조건이나 제한 없이 즉시 전체를 내려받을 수 있어야 합니다.
- [최신성 및 지속성] 저장소는 실제 배포 또는 제공 중인 버전을 반영해야 하고, 배포 또는
  제공 시점마다 갱신되어야 하며, 서비스 또는 배포가 지속되는 동안 계속 유지되어야
  합니다. 제2조에서 요구하는 링크는 이 저장소를 가리켜야 합니다.

5. 라이선스의 자동 소멸 (Automatic Termination)
- [위반 시 소멸] 사용자가 전체 소스코드를 숨기거나 공개하지 않는 경우, 또는 제2조가
  요구하는 저작권 표시나 소스코드 링크를 삭제, 은폐 또는 비활성화하는 경우를 포함하여
  본 라이선스의 어떠한 조건이라도 위반하면, 본 라이선스에 따라 사용자에게 부여된 모든
  권리는 별도의 통보나 시정 기회 없이 즉시, 자동으로, 영구히 소멸합니다.
- [복구 불가] 소멸된 권리는 사후에 소스코드를 공개하는 등 위반을 시정하더라도
  회복되지 않습니다. 권리는 원저작자 또는 저작권자의 명시적인 서면 합의가 있는
  경우에만 회복됩니다.
- [소멸의 효과] 소멸 시 사용자는 본 소프트웨어 및 그 파생 저작물의 모든 사용, 복제,
  배포 및 서비스를 즉시 중단해야 합니다. 이후의 사용은 무단 사용이며 저작권 침해에
  해당합니다. 소멸은 원저작자 또는 저작권자가 관련 법령에 따라 가지는 그 밖의 권리나
  구제수단을 제한하지 않습니다. 사용자로부터 적법하게 사본을 받았고 본인이 본
  라이선스를 준수하는 제3자의 라이선스는 사용자의 위반을 이유로 소멸하지 않습니다.

6. 특허 조항 (Patent Provisions)
- [특허 사용 허여] 본 라이선스의 조건에 따라, 원저작자는 본 소프트웨어를 본 라이선스를
  준수하여 정당하게 사용하는 모든 사람에게, 원저작자가 제공한 본 소프트웨어가 필연적으로
  침해하게 되는, 원저작자가 현재 또는 장래에 소유하거나 통제하는 모든 특허권에 대하여,
  본 라이선스에 따라 본 소프트웨어 및 그 파생 저작물을 제작, 위탁제작, 사용, 판매,
  판매의 청약, 수입, 실행 기타 취급할 수 있는 영구적이고 전 세계적이며 비독점적이고
  무상이며 철회 불가능한(본 제6조 및 제5조에서 정한 경우는 제외) 특허 라이선스를
  부여합니다.
- [특허 보복] 사용자 또는 사용자를 지배하거나, 사용자의 지배를 받거나, 사용자와 공동의
  지배 하에 있는 어떠한 주체가 본 소프트웨어, 파생 저작물 또는 이를 이용해 운영되는
  서비스가 특허를 침해한다고 주장하는 특허 소송(소송, 교차청구, 반소, 중재, 행정절차
  또는 무역위원회 절차를 포함)을 제기하거나 이에 참가하는 경우, 본 제6조의 특허
  라이선스를 포함하여 본 라이선스에 따라 사용자에게 부여된 모든 권리는 해당 소송이
  제기된 시점으로 소급하여 별도의 통보 없이 즉시, 자동으로, 영구히 소멸합니다. 이
  소멸은 소송의 취하, 각하, 화해 또는 결과와 관계없이 회복되지 않으며, 권리는 원저작자
  또는 저작권자의 명시적인 서면 합의가 있는 경우에만 회복됩니다.
- [특허 매복 금지 및 특허 개방] 사용자가 본 소프트웨어를 수정하거나, 파생 저작물을
  작성하거나, 본 소프트웨어에 기여(연계 코드 및 운영 자료 포함)하는 경우, 본
  소프트웨어, 사용자의 수정 사항 또는 사용자의 파생 저작물이 필연적으로 침해하게 되는
  것으로서 사용자 또는 그 계열사가 소유하거나 통제하는 모든 특허권(등록 여부, 출원 중
  여부 및 수정 이후에 출원하거나 취득한 것인지 여부를 불문)에 대하여, 사용자는 본
  라이선스에 따른 권리가 소멸하지 않은 모든 사용자에게 본 라이선스에 따라 본 소프트웨어
  및 그 파생 저작물을 제작, 위탁제작, 사용, 판매, 판매의 청약, 수입, 실행 기타 취급할 수
  있는 영구적이고 전 세계적이며 비독점적이고 무상이며 철회 불가능한 특허 라이선스를
  부여합니다. 사용자는 이러한 사용에 대하여 어떠한 로열티, 수수료 또는 대가도 요구,
  청구 또는 수령할 수 없으며, 해당 특허권을 그 사용자에게 행사할 수 없습니다.
- [양도를 통한 회피 금지] 사용자는 위 특허권을 계열사나 중간 매개자를 포함한 제3자에게
  양도하거나, 독점적으로 실시허락하거나, 그 밖의 방법으로 이전함으로써 본 제6조의
  의무를 회피할 수 없습니다. 모든 이전은 본 제6조가 부여한 특허 라이선스의 부담을
  명시적으로 승계하는 조건으로 이루어져야 하며, 양수인은 이에 구속됩니다. 그러한 조건
  없이 이루어진 이전은 사용자의 의무를 면제하지 않습니다.
- [범위 및 묵시적 허여 부인] 본 제6조의 특허 라이선스는 본 소프트웨어 및 그 파생
  저작물에만 미치며, 제3자 구성요소 또는 제3자 구성요소와의 결합에는 미치지 않습니다.
  본 제6조에 명시적으로 정한 경우를 제외하고, 묵시적 허여, 금반언 또는 그 밖의 방법으로
  어떠한 특허 라이선스나 권리도 부여되지 않습니다.

7. 보증의 부인 및 면책 조항 (Disclaimer of Warranty)
본 소프트웨어는 "있는 그대로(AS-IS)" 제공되며, 상품성, 특정 목적에의 적합성 및
비침해성에 대한 보증을 포함한 어떠한 명시적 또는 묵시적 보증도 하지 않습니다.
어떠한 경우에도 저작자 또는 저작권자는 소프트웨어의 사용이나 기타 취급으로 인해
발생하는 계약상, 불법행위 또는 기타 책임에 따른 손해나 클레임에 대해 책임을 지지 않습니다.
