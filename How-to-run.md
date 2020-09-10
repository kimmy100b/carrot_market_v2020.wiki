# 개발 환경 구축 방법 🌍

## 개발 환경 🏕
- OS
  - Windows 10
- WAS
  - Apache Tomcat 8.5
- Java version 
  - 1.8.0_n
- Tool
  - Eclipse

<br/>

## How to run :runner:

1. 이클립스에서 `File` - `Import` - `Maven` - `Existing Maven Projects` 클릭
2. `Browse...`에서 `clone`한 프로젝트를 찾아 클릭 후 `Finish`
3. 에러가 뜨면 프로젝트 폴더를 우클릭 - `Properties`
4. `Java Build Path` - `Libraries` - 에러가 뜬 항목 클릭(높은 확률로 JRE일 것이다) - `Edit`
5. `Alternate JRE` 드롭다운을 클릭 후 `jre` 선택 - `Finish`
6. `Properties` 끄지말고 `Project Facets` 클릭 - `Java` 버전 확인(11로 되어 있다면 1.8로 변경)
7. `Java` 클릭 후 우측의 `Runtimes` 탭 클릭 - 톰캣이 떠 있다면 클릭하고 `Apply`
8. 하단의 Servers탭에 Tomcat이 없다면 톰캣 설정해주기
9. Run!

* *초기 루트 url은 <http://localhost:8080/carrot_market_v2020/> 이다.*
* 루트 경로를 변경하는 법
  * 하단 `Servers` 탭의 톰캣을 더블클릭
  * 하단 `Servers` 탭 바로 위쪽에 보이는 `Modules` 탭 클릭
  * 프로젝트 명의 Path를 클릭후 `Edit...` 클릭
  * Path 창에 원하는 루트 경로를 입력하기 (예. `/`, `/carrot`)
  * Ok 후 반드시 저장하기!
  * Run! 하기 전에 반드시 서버를 껐다가 Run 시키기! 

<br/>

## 발생할 수 있는 Error 해결법 🤬

> The Tomcat server configuration at \Servers\Tomcat v8.5 Server at localhost-config is missing. Check the server for errors.

1. 하단 `Servers` 탭에 존재하는 톰캣 서버 우클릭 후 Delete
2. 삭제 후 `No Servers are available. Click this link to create a new server...` 링크 클릭
3. 톰캣 8.5 클릭 후 Next
4. 프로젝트를 우측 `Configured`로 add 시키고 Finish
5. Run! 

