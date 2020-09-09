# 개발 환경 구축 방법 🌍

## 개발 환경 🏕
- OS
  - Windows 10
- Java version 
  - 1.8.0_231
- Tool
  - Eclipse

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