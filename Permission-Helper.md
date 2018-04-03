Permission Issue
Android 6.0(23) – Mashmellow 
해당 버전부터 사용자의 동의가 필요한 권한들은 앱 설치가 아닌 앱 실행중 즉, 런타임에 확인하고 요청해야 한다.  

Pemission Control은 아래와 같은 과정으로 이루어진다. 

1.	권한체크
2.	권한 허가 요청 
3.	요청결과에 따른 처리 

주요 함수로는 다음과 같은 메서드들이 있다. 
checkSelfPermission	
내부적으로 작동한다. 해당 권한을 가지고 있는지 물어보며 True, False값을 리턴한다. 

shouldShowRequestPermissionRationale
해당 권한이 왜 필요한지 설명해줘야하는 경우인지 알려준다. 
특징으로 처음 한번은 무조건 false 가 실행되며, 한번이상 권한을 거부한 다음에야 true가 리턴된다. 

requestPermissions
권한을 요청하는 다이얼로그를 생성하여 권한을 요청 받을 수 있도록 한다.  




문제 : 구글의 코드 셈플에서는 이 세가지를 모두 사용하여 권한을 요청하도록 하고, 레퍼런스에서도 권장하지만 shouldShowRequestPermissionRationale가 맨 처음 무조건 false값을 리턴하기 때문에 여러가지 문제가 발생한다. 사용자에게 이유를 설명하는 다이얼로그를 만들어 봐야 처음부터 알려주기도 쉽지않다는 등의 문제가 발생한다. 따라서 이 기능을 사용하지 않거나 다른 방식으로 우회하는 것이 더 좋을 것이라고 판단했다. 

이 아래로는 Helper의 작동방식에 대해 설명한다