# Camera Preview Session

## PreviewSession이란? 
우리가 일반적으로 카메라를 작동했을 때 보이는 화면이다. 카메라 Sensor/Device 를 통해 들어오는 정보를 그대로 보여주는 것이다. 

## PreviewSession의 생성 
PreviewSession의 생성 시점은 CameaDevice가 열릴 때이다.
정확히 예기하면 앱이 실행되고 TextureView의 작동을 확인하면 CameraManager를 통해 해당기기의 정보를 받아오고 셋팅한 뒤 원하는 Device가 열린 뒤 CameraDevice의 StateCallback을 통해 프리뷰 세션을 생성한다. 
즉, TextureView와 Device가 모두 작동한 뒤 프리뷰 세션을 생성한다. 
  
Preview는 PreviewRequestBuilder를 통해 생성되며 Builder가 출력될 surface를 지정한다.
이렇게 지정된 다음 Preview생성을 위한 CaptureSession을 생성하여 카메라의 정보를 요청한다. 
Preview 출력용 세션은 stillImageCapture용 Session과는 다르게 Preview의 정보만을 처리한다. 
여기서는 카메라가 비추고 있는 정보를 연속적으로 보여주어야 하기에 CONTINUOUS_PICTURE설정을 한뒤 setRepeatingRequest를 통해 별다른 요청이 없을 시 지속적으로 Device의 정보를 갱신하고, 갱신된 정보를 Surface에 출력하도록 설정한다.

ImageCapture를 사용하지 않는 경우는 해당 기능의 구현만으로 Preview의 구현이 가능하다.
