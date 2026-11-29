---
title: "아이패드용 ios 앱 제작"
date: 2026-11-29 09:11:12 +0900
tags: []
---

아이패드용 데스크톱 펫을 만들었다.

ios빌드에 맥이 필요한데 (Xcode라는 개발도구를 써야만 해서...) 나는 맥이 없었고

대신 깃허브 액션으로 빌드해서 ipa파일을 뽑아냈다.

클라우드 macOS 서버(macos-15)에서 소스 코드를 내려받아 Xcode 프로젝트를 자동 생성한 뒤,

Apple 인증서(서명) 없이 앱을 컴파일하고 .ipa 압축 파일로 묶어 GitHub에 올려주는 방식이다.

<img src="/devlog_img/261129/image-1.png" width="300px">

빌드에도 성공하고, 아래쪽에 다운로드할수 있는 ipa파일이 생김!

GitHub가 제공하는 macOS 15 가상 머신을 빌려 작업이다.

어떻게 이게 되지? 싶을 수 있는데, 깃허브가 클라우드 서비스를 제공해서 이게 가능하다.

다만 GitHub 호스팅 macOS 러너는 Linux보다 단가가 훨씬 높아서 private 저장소로 실행하면 과금이 발생하지만 public 저장소는 예외다!

<img src="/devlog_img/261129/image-2.png" width="300px">

아직은 서명없는 앱이라 윈도우 데스크톱에서 sideloadly 를 통해 usb에 연결해서 서명함.

<img src="/devlog_img/261129/image-3.png" width="300px">

요즘 즐겨보는 재혼황후 ㅎㅎ 내가 다른일을 하고 있을때, 앵무새펫이 내가 메모한 내용을 말해준다.

테스트로 하인리 대사 넣어봄ㅋㅋ