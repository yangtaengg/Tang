# Tang! 개인정보 처리방침

시행일: 2026-12-23 · [English](#tang-privacy-policy)

Tang!은 Android 휴대폰의 문자와 전화 알림을 사용자가 직접 페어링한 Mac에 표시하는 앱입니다. 개발자는 사용자의 데이터를 수집하지 않으며, 데이터를 받는 서버도 운영하지 않습니다.

## 1. 앱이 처리하는 정보

| 정보 | 사용 목적 |
|---|---|
| 메시지 앱 알림: 보낸 사람 이름, 전화번호, 문자 내용(인증번호 포함), 시각 | 페어링한 Mac에 문자 표시 |
| 전화 앱 알림: 발신자 이름, 전화번호, 시각, 벨이 울리거나 통화 중인지 여부 | 페어링한 Mac에 수신 전화 표시, 전화 받기와 끊기, 문자로 답하기 |
| Mac에서 입력하거나 고른 답장과 받는 사람 번호 | 휴대폰에서 답장 전송 |
| 휴대폰 모델명, 앱 버전 | Mac에 연결된 기기 표시 |
| 페어링 정보: Mac의 로컬 주소, 이름, 암호화 키 | Mac 연결 및 암호화 |

앱은 앱 내 안내에 동의하고 Mac과 페어링한 뒤에만 알림 내용을 처리합니다. 동의 후에는 앱을 닫거나 사용하지 않을 때도 백그라운드에서 동작합니다. 메시지 앱과 전화 앱 외의 알림 내용은 전송하지 않습니다.

## 2. 전송과 공유

- 데이터는 같은 로컬 네트워크에 있는 페어링한 Mac으로만 전송됩니다.
- 문자, 전화, 답장 내용은 페어링할 때 공유한 키를 사용해 AES-256-GCM으로 암호화합니다.
- 개발자나 제3자에게 전송, 판매, 공유하지 않습니다. 광고 및 분석 SDK를 사용하지 않습니다.
- 답장은 사용자의 통신사 또는 메시지 앱을 통해 받는 사람에게 전송됩니다.

## 3. 보관과 삭제

- 휴대폰: 문자와 전화 알림을 파일로 저장하지 않습니다. Mac에 연결되지 않은 동안에는 최근 알림 일부를 메모리에 임시로 보관했다가 연결되면 전송합니다. 페어링 정보는 기기에 암호화해 저장합니다.
- Mac: 받은 문자는 앱이 실행되는 동안 표시되며 앱에서 삭제할 수 있습니다. 암호화 키는 키체인에 저장합니다. macOS 알림 센터에 표시된 알림은 macOS 설정에 따라 보관됩니다.
- 휴대폰에서 **연결 해제**를 누르거나 앱을 삭제하면 휴대폰의 페어링 정보가 삭제됩니다.

## 4. 권한

| 권한 | 용도 | 필수 여부 |
|---|---|---|
| 알림 접근 | 문자와 전화 알림 읽기, 알림을 통한 답장, 전화 받기와 끊기 | 필수 |
| 카메라 | 페어링 QR 스캔. 사진을 저장하지 않음 | 페어링할 때 필요 |
| SMS 전송 | Mac에서 작성한 답장 전송 | 선택 |
| 배터리 최적화 제외 | 휴대폰을 쓰지 않을 때도 Mac과의 연결 유지 | 선택 |
| 네트워크, 포그라운드 서비스 | Mac과의 연결 유지 | 자동 허용 |

권한은 언제든지 Android 설정에서 철회할 수 있습니다.

## 5. 아동

Tang!은 만 14세 미만 아동을 대상으로 하지 않습니다.

## 6. 변경 및 문의

방침이 바뀌면 이 페이지에 게시합니다. 처리하는 정보나 목적이 달라지면 앱에서 다시 동의를 받습니다.

개인정보 문의: [GitHub Issues](https://github.com/yangtaengg/Tang/issues) (공개 게시판이므로 문자 내용이나 전화번호를 적지 마세요.)

---

# Tang! Privacy Policy

Effective: December 23, 2026

Tang! shows your Android phone's message and call notifications on a Mac that you pair yourself. The developer does not collect your data and does not run a server that receives it.

## 1. Data the app handles

| Data | Purpose |
|---|---|
| Messaging app notifications: sender name, phone number, message text (including verification codes), time | Show messages on your paired Mac |
| Phone app notifications: caller name, phone number, time, whether the phone is ringing or in a call | Show incoming calls on your paired Mac, answer or end them, and text the caller back |
| Replies you type or pick on the Mac and the recipient's number | Send the reply from your phone |
| Phone model and app version | Show the connected device on the Mac |
| Pairing details: the Mac's local address, name and encryption key | Connect to the Mac and encrypt data |

The app handles notification content only after you agree to the in-app disclosure and pair a Mac. After that it also works in the background, even when the app is closed or not in use. Content from apps other than your messaging and phone apps is not sent.

## 2. Transfer and sharing

- Data is sent only to your paired Mac on the same local network.
- Messages, calls and replies are encrypted with AES-256-GCM using a key shared during pairing.
- It is not sent to, sold to or shared with the developer or third parties. There are no advertising or analytics SDKs.
- Replies reach the recipient through your carrier or messaging app.

## 3. Storage and deletion

- Phone: message and call notifications are not saved to files. While the Mac is unreachable, some recent notifications are held in memory and sent once it reconnects. Pairing details are stored encrypted on the device.
- Mac: received messages are shown while the app is running and can be deleted in the app. The encryption key is stored in the Keychain. Notifications shown in macOS Notification Center are kept according to your macOS settings.
- Tapping **Disconnect** on the phone or uninstalling the app deletes the pairing details from the phone.

## 4. Permissions

| Permission | Use | Required |
|---|---|---|
| Notification access | Read message and call notifications, reply, answer and end calls through them | Yes |
| Camera | Scan the pairing QR. No photos are saved | For pairing |
| Send SMS | Send replies written on the Mac | Optional |
| Battery optimization exemption | Keep the connection to the Mac while the phone is idle | Optional |
| Network, foreground service | Keep the connection to the Mac | Granted automatically |

You can withdraw permissions at any time in Android settings.

## 5. Children

Tang! is not directed at children under 14.

## 6. Changes and contact

Changes are posted on this page. If the data handled or its purpose changes, the app asks for your consent again.

Privacy questions: [GitHub Issues](https://github.com/yangtaengg/Tang/issues) (this is a public page, so do not include message text or phone numbers).
