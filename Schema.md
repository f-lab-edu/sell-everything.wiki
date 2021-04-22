#### ERD는 👉 [여기](https://github.com/f-lab-edu/sell-everything/wiki/ERD)에서 확인하실 수 있습니다.
#### DB에 저장될 table의 스키마를 나타냅니다.


---
<br/>
<br/>

> ### tb_member
> #### 사용자 스키마  
> Sell Everything 사용자의 데이터를 정의합니다.

<br/>

&nbsp;&nbsp;&nbsp;&nbsp;<img src = "https://postfiles.pstatic.net/MjAyMTA0MjJfMjg1/MDAxNjE5MDc4NDQyMDY0.fhNYXdwmkmjarz7i9kQQibcaVaVAFLgg0O-yPfh2G9cg.wtaDNitnDfdoupEPu7UIRivLic93hPYcanNb3GEU9Akg.PNG.souljit1/tb_member.PNG?type=w966" width="300px">

<br/>

**1. memberNo(INT)**

    사용자를 구별하는 pk입니다.

<br/>

**2. memberId(String)**

    사용자 로그인에 사용되는 ID입니다.
    ID 중복을 피하기 위해 UNIQUE 설정 되어있습니다.

<br/>

**3. memberPassword(String)**

    사용자 로그인에 사용되는 패스워드입니다.
    SHA-256 단방향 암호화를 통해 DB에 저장됩니다.

<br/>

**4. memberName(String)**

    사용자 가입시 입력하는 사용자 이름입니다.

<br/>

**5. memberNickname(String)**

    사용자 가입시 입력하는 사용자 닉네임입니다.

<br/>

**6. memberPhone(String)**

    사용자 가입시 입력하는 휴대폰 번호입니다.

<br/>

**7. membershipAgreementYn(Boolean)**

    회원약관 / 개인정보 활용 동의 여부입니다.
    서비스 이용시 필수 동의 항목이므로 false 값을 가질 수 없습니다.

<br/>

**8. optionalInfoAgreementYn(Boolean)**

    개인정보(선택정보) 수집 및 이용 동의 여부입니다.
    선택 사항이므로 true/false 값을 가질 수 있습니다.

<br/>

**9. createdAt(DATETIME)**

    사용자 생성 일시를 나타냅니다.
    데이터 생성시 CURRENT_TIMESTAMP로 초기화됩니다.

<br/>

**9. updatedAt(DATETIME)**

    사용자 정보 수정 일시를 나타냅니다.
    데이터 수정시 CURRENT_TIMESTAMP로 수정됩니다.

<br/>