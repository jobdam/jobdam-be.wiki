## 배경지식
### SMTP (Simple Mail Transfer Protocol)

https://en.wikipedia.org/wiki/Simple_Mail_Transfer_Protocol

SMTP는 이메일을 전송하기 위한 표준 인터넷 프로토콜로, 메일 서버 간 또는 클라이언트에서 서버로 이메일을 **전송**하는 데 사용 (메시지 검색에는 IMAP이 표준)

SMTP는 일반적으로 포트 **25**(서버 간 통신), **465**(SL을 통한 암호화), **587**(인증된 클라이언트의 전송)을 사용

### **STARTTLS**

STARTTLS는 프로토콜이 아닌 이메일 프로토콜 명령 → 이메일 클라이언트가 기존의 안전하지 않은 연결을 SSL 또는 TLS를 사용하는 **암호화된 연결로 업그레이드하려고 한다는 것을 이메일 서버에 알리는 데 사용**

클라이언트가 SMTP 서버에 평문으로 연결한 후, STARTTLS 명령을 통해 TLS 암호화로 전환, 이후의 통신은 암호화되어 전송

---

### MailSender

간단한 텍스트 이메일만 전송 가능

첨부 파일, HTML, MIME 메시지 등을 지원하지 않음

### JavaMailSender

MailSender를 확장한 인터페이스

텍스트 이메일 + 첨부 파일, HTML 이메일, 인라인 이미지, MIME 메시지 등 지원
보통 실무에서는 `JavaMailSender`만 사용한다고 함

`MimeMessage` 

- **MIME 형식의 이메일을 생성하고 다루는 클래스**
- MIME (Multipurpose Internet Mail Extensions)은 텍스트 외에도 **HTML, 첨부파일, 이미지** 등을 메일에 포함할 수 있도록 해주는 표준

`MimeMessageHelper` 

- Spring에서 **`MimeMessage`를 더 쉽게 사용하기 위해 만든 헬퍼 클래스**
- `MimeMessage`와 달리, 직관적인 메서드로 다양한 형식의 이메일을 손쉽게 설정할 수 있음

---
## 사용 방법

### 의존성 추가

```groovy
implementation'org.springframework.boot:spring-boot-starter-mail'
```

### application.properties

```groovy
spring.mail.host=smtp.gmail.com
spring.mail.port=587
spring.mail.username=${EMAIL_ID}
spring.mail.password=${EMAIL_PASSWORD}
spring.mail.properties.mail.smtp.auth=true
spring.mail.properties.mail.smtp.starttls.enable=true
```

- `spring.mail.host=smtp.gmail.com` Gmail의 SMTP 서버 호스트
- `spring.mail.port=587` STARTTLS를 사용하는 포트로, Gmail은 보안 이메일 전송을 위해 해당 포트를 사용
- `username=${EMAIL_ID} password=${EMAIL_PASSWORD}` 실제 Gmail 계정과 앱 비밀번호
- `spring.mail.properties.mail.smtp.auth=true` SMTP 서버에서 로그인 인증이 필요 (`true`이면 username/password 필요)
- `spring.mail.properties.mail.smtp.starttls.enable=true` STARTTLS를 활성화하여 메일 전송시 암호화를 사용

<br/>

### 사용 예시

```java
MimeMessage message = javaMailSender.createMimeMessage();
MimeMessageHelper messageHelper = new MimeMessageHelper(message, true, "UTF-8");

messageHelper.setTo(email);     // 대상의 이메일 주소
messageHelper.setSubject(SUBJECT);      // 제목
messageHelper.setText("<b>HTML 형식의 메일 내용</b>", true);   // 내용
messageHelper.setFrom(fromAddress, fromName);   // 별명 추가 필수X

javaMailSender.send(message);
```