# AutoFitTextureview

Google의 Android Sample Code에서 사용하는 특수목적 TextureView이다. 

TextureView를 상속받아 구성되었으며 TextureView처럼 사용된다.

Device의 상태변화에따른 종횡비(aspect ratio)를 조정해주는 기능을 가진다.

## 사용하는이유

preview session만 사용하여 카메라를 통해 들어오는 정보를 출력하는 경우 혹은 카메라의 상태가 고정되어 있는 경우는 종횡비의 변화를 따로 생각 할 필요가 없지만, 
어플리케이션에서 Orientaion변화가 있고 CaptureSession을 사용하여 StillImage를 저장하는 경우 (즉. 사진을 찍고 저장하는 상황), 혹은 AR(증강현실)을 개발하는 경우는 종횡비의 변화에 따라 정보의 불일치가 일어날 수 있다. 

### Case 1. ImageCapture
스마트폰, 테블릿, 등 사진을 찍는 Device의 화면은 보통 가로와 세로의 크기가 다른다. 
따라서 가로로 찍었을 때와 세로로 찍었을 때의 사진의 종횡비가 다르다.
따라서 현제 Device 상태에 따라 다른 방식으로 사진을 저장하게 되는대 만일 디바이스의 상태와 저장시정의 상태가 달라질 경우 사진의 비율이 이상하게 저장되는 현상이 발생한다. 

### Case 2. AR(Augmented Reality)
   증강현실의 구현은 가상세계의 Object를 Device화면에 출력하는 것이 핵심이다. 
이러한 기술의 구현을 위해서는 가상세계의좌표와 Device화면사이를 계산하여 대응하는 Device화면에 Object를 출력해야 한다. 
이때 화면의 종횡비가 불일치하는 경우 가상세계의 Object가 올바른 위치에 투영되지 못하게 된다. 
