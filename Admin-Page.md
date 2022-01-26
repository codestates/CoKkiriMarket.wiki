관리자 페이지는 SR 기획시 계획된 부분은 아니었으나 프로젝트에 Socket.io를 포함해 채팅, 게시물 작성/수정, 인증 관련 기능을 구현하면서 데이터베이스에서 자료를 입출력하는 부분이 많아지고 이와 관련한 엣지 케이스, 코너 케이스와 같은 버그들이 다량 발생했습니다. 디버깅을 위해서는 서버의 로그를 참고하여 생성한 로직의 실제 작용을 추측해야 했는데 서버 로그에 모든 구성원이 접근할 수 없는 문제가 있어서 관리자 페이지의 필요성을 느꼈습니다.

관리자 페이지는 현재 다음과 같이 로그인 컴포넌트, 로그 컴포넌트가 존재하며
로그인은 코끼리 마켓 서비스와 같이 토큰 기반 인증이 사용되며 관리자 계정으로만 접속이 가능하고, 
추가로 IP Filter가 존재하여 화이트 리스트에 등록된 관리자의 IP로만 접근이 가능합니다.

로그는 Socket.io를 이용하여 실시간으로 제공됩니다.

![admin page1](https://github.com/codestates/CoKkiriMarket/blob/9335be01cf43de235e9c147df983545a7b2fb813/readme/adminpage1.png)
![admin page2](https://github.com/codestates/CoKkiriMarket/blob/9335be01cf43de235e9c147df983545a7b2fb813/readme/adminpage2.png)