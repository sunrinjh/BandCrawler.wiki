이 페이지는 _BandCrawler_ 의 사용법을 다룹니다. 읽는 동안 뜨는 파란 링크는 우클릭 해서 새로운 창으로 열기, 혹은 컨트롤 클릭으로 열어주세요.
또한 팝업 차단이 걸려있다면 잠깐 풀어주세요.
# 다운받기
[BandCrawler.BandBackup.exe](https://github.com/sunrinjh/BandCrawler/releases/download/v1.1/BandCrawler.BandBackup.exe) 
<- 이 링크를 눌러서 다운받아줍니다. 다운받은 exe 파일을 원하는 위치에 두신 후 다음 단계로 이동합니다.

# 사용하기
    Step 1 전화번호 설정
[전화번호 설정하기](https://band.us/my/profile)
<- 이 링크를 통해 밴드에서 전화번호를 설정해줘야 합니다. 이미 설정되어 있는경우 다음 스탭으로 이동합니다.

![](https://i.ibb.co/CHjPwNL/2020-01-28-12-41-42.png)

    Step 2 밴드 개발자 서비스 로그인
[Band 서비스 만들기](https://developers.band.us/develop/myapps/api/form)
< - 이 링크를 눌러 로그인 창이 뜰 경우 로그인하시고, 이미 밴드에 로그인 돼 있어 뜨지 않는 경우 다음 스탭으로 이동합니다.

    Step 3 밴드 개발자 서비스 만들기
서비스 이름(영문, 한글 모두) 아무렇게나 입력하시고 서비스 유형을 기타로 설정합니다. Redirect URI는 naver.com 으로 해둡시다. 그 후 모든 약관들을 동의해주고 확인을 눌러 서비스를 만들어줍니다.

![](https://i.ibb.co/MMK8qjv/2020-01-28-12-49-12.png)

    Step 4 밴드 개발자 서비스와 밴드 계정과 연동
Step 3를 진행했다면 뜨는 창에서 서비스 이름을 눌러줍니다. 서비스 이름을 누른 후 뜨는 창에서 밴드 계정 연동이라고 뜨는 초록색 버튼을 눌러 밴드 계정을 연동합니다. 팝업창을 밑으로 쭉 내려 **내가 가입한 모든 밴드에 접근을 허용합니다** 에 체크해주시고 동의를 누르면 연동됩니다. 그 후 Access Token을 복사해서 메모장같은 곳에 기록해둡니다.

![](https://i.ibb.co/0YgD1PF/2020-01-28-12-50-50.png)

    Step 5 밴드 키 값 알아내기
Step 4에서 복사해둔 토큰을 [BandListKeyGetter](https://sunrinjh.github.io/Band-List-Key-Getter/) <- 여기에 붙여넣고 확인을 누릅니다. 새로 뜨는 창에서 Ctrl + F 혹은 ⌘ + F 로 _band_key_ 를 검색해 그 뒤에있는 값을 복사해줍니다

![](https://i.ibb.co/F0dhKJy/2020-01-29-7-21-54.png)

원하는 밴드의 이름 찾으신 후 바로 그 뒤에 나오는 band_key의 값을 복사해주시면 됩니다. 이 값 역시 메모장같은 곳에 기록해두세요.

예시로

`{"name":"테스트","cover":"http://coresos.phinf.naver.net/test.jpg","member_count":1,"band_key":"AA-hZ4Q0rVhryol2lk9zOV4d"}`

가 나왔다면 테스트 뒤에 있는 AA-hZ4Q0rVhryol2lk9zOV4d 를 복사해주시면 됩니다. (따옴표는 복사하지마세요)

    Step 6 백업하기
아까 다운받아둔 프로그램을 실행하고 토큰, 밴드 키, 유저 네임에 본인의 정보를 적어주세요. 유저 네임은 그 밴드에서 사용하는 별명으로 적어주셔야 합니다.

대부분의 밴드 글이 백업이 완료
