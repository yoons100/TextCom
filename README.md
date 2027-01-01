<div align="right">
  <strong>한국어</strong> &nbsp;|&nbsp; <a href="README.en.md">English</a>
</div>

![Platform](https://img.shields.io/badge/platform-macOS%20%7C%20Windows-6d9fba) [![Mac 0.6.16 · Windows 0.6.15](https://img.shields.io/badge/Release-Mac%200.6.16%20%7C%20Windows%200.6.15-fc1ba6)](https://github.com/yoons100/TextCom/releases/latest) [![License](https://img.shields.io/github/license/yoons100/TextCom)](https://github.com/yoons100/TextCom/blob/main/LICENSE)

# TextCom

인터컴의 대화를 텍스트로 변환하는 Windows, macOS용 앱

![TextCom에서 오디오 입력을 선택하고 인식을 시작하면 공연 인터컴 대화가 자막으로 표시되는 모습](assets/textcom-demo.gif)

<a href="https://github.com/yoons100/TextCom/releases/latest/download/TextCom-Setup.exe" title="Windows 0.6.15"><img src="assets/download-windows.png" width="170" alt="Windows x64용 TextCom 0.6.15 설치 파일 다운로드 (EXE)"></a> &nbsp; <a href="https://github.com/yoons100/TextCom/releases/latest/download/TextCom-Setup-macOS.dmg" title="Mac 0.6.16"><img src="assets/download-macos.png" width="170" alt="macOS 14 이상 Apple Silicon용 TextCom 0.6.16 설치 파일 다운로드 (DMG)"></a>

---

`아까 연출이 뭐라고 얘기했지?`  
`음향감독님, 피디가 인터컴으로 얘기하고 있어요~`  
`다음 리허설을 1시에 한다고 했어? 2시에 한다고 했어??`

이런 상황에 쓰는 앱입니다.  
들리는 소리를 분석 후 변환하는 작업이라 완전 실시간 라이브는 아니고 2-3초의 딜레이가 생깁니다.  
일단 문장으로 변환되고 문맥에 맞게 5-6초 후 수정되기도 합니다.  
완벽한 텍스트 변환은 되지 않습니다. 아직까지 언어모델의 한계입니다... 

이 앱으로 공연 중 인터컴을 대체할 순 없습니다.  
참고 용도, 지나간 말을 다시보는 용도로 사용해주세요.  

---
앱 자체 용량은 얼마 안되지만,  
인터넷 연결없이 사용하는 언어모델이 필요해서 총 설치용량은 3GB~5GB 정도 됩니다.  

---
**입력 설정 팁**

인터컴을 첫 번째 입력으로, 공연장 PA 출력을 참조 입력으로 선택하세요. 가수나 발표자의 목소리가 인터컴 자막에 섞이는 일을 줄일 수 있습니다.

- 인터페이스 한 대를 쓸 때는 인터컴을 CH 1, 참조를 CH 2에 연결하세요.
- 인터페이스 두 대를 쓸 때는 장치마다 CH 1을 선택할 수 있습니다. 두 입력의 시간차는 자동으로 보정됩니다.
