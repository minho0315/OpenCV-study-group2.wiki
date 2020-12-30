# 2020-12-29
### C++ OpenCV 설치하기

OpenCV를 C++로 사용하고 싶다면 우선 VisualStudio가 설치되어 있어야 합니다.

[VisualStudio 설치 방법](https://diyver.tistory.com/49)

 <br/> <br/>
#### 1. OpenCV 다운로드

[OpenCV 다운사이트](https://opencv.org/releases/)

OpenCV 3.4.12 버전을 다운 받았습니다.

![1](https://user-images.githubusercontent.com/62683035/103363485-8a74ef80-4afe-11eb-8d2e-c378868bb669.PNG)

 <br/> <br/>
#### 2. OpenCV 설치

![2](https://user-images.githubusercontent.com/62683035/103363975-da07eb00-4aff-11eb-8243-01462f9a256a.PNG)

OpenCV를 설치합니다.

![3](https://user-images.githubusercontent.com/62683035/103364039-0885c600-4b00-11eb-8f09-418441485dc9.PNG)

경로는 기본 경로로 설정했습니다.

 <br/> <br/>
#### 3. Visual Studio 세팅

새 프로젝트 만들기 - Windows 데스크톱 마법사 (프로젝트 이름은 OpenCV3412 로 설정했습니다.)

![4](https://user-images.githubusercontent.com/62683035/103364381-fc4e3880-4b00-11eb-9109-14bddb15f877.PNG)


프로젝트 생성 후에 새로운 소스코드(main.cpp) 생성합니다. (단축키 Ctrl + Shift + A)

![5](https://user-images.githubusercontent.com/62683035/103364583-872f3300-4b01-11eb-8f06-3584cf593ea6.PNG)


프로젝트 - OpenCV3412속성 클릭합니다.

![6](https://user-images.githubusercontent.com/62683035/103364823-0de41000-4b02-11eb-9aef-24179aa3bff6.PNG)


속성 페이지의 구성은 "모든 구성" 플랫폼은 "x64"로 설정합니다.

![7](https://user-images.githubusercontent.com/62683035/103365323-2ef93080-4b03-11eb-8bb0-f2bcf8f67450.PNG)  


C/C++ 탭 - 일반에서 추가 포함 디렉터리에 OpenCV의 include파일 경로를 넣습니다.

ex) C:\Users\Administrator\Documents\opencv\build\include

![8](https://user-images.githubusercontent.com/62683035/103365324-302a5d80-4b03-11eb-9ef0-fc39c99506af.PNG)


링커 탭 - 일반에서 추가 포함 디렉터리에 OpneCV의 lib파일 경로를 넣습니다. 

ex) C:\Users\Administrator\Documents\opencv\build\x64\vc15\lib

![9](https://user-images.githubusercontent.com/62683035/103365326-315b8a80-4b03-11eb-936f-afc3cedc2f08.PNG)


링커 탭 - 입력에서 추가 종속성 끝에 opencv_world3412d.lib; 를 넣습니다. ( OpenCV 버전에 따라 달라질 수 있습니다.)

![10](https://user-images.githubusercontent.com/62683035/103365330-33254e00-4b03-11eb-9859-797820902eea.PNG)


마지막으로 Debug와 x64를 설정합니다.

![11](https://user-images.githubusercontent.com/62683035/103365921-9c599100-4b04-11eb-9df6-925723912e5c.PNG)

 <br/> <br/>
#### 4. OpenCV dll 파일 복사 및 붙여넣기


C:\Users\Administrator\Documents\opencv\build\x64\vc15\bin 경로로 들어갑니다.

그 중에 opencv_world3412.dll, opencv_world3412d.dll 파일들만 복사합니다.

![12](https://user-images.githubusercontent.com/62683035/103366234-65d04600-4b05-11eb-95af-f24287e41623.PNG)


프로젝트 우클릭 -> 파일탐색기에서 폴더 열기를 클릭합니다.

![14](https://user-images.githubusercontent.com/62683035/103366252-741e6200-4b05-11eb-90fb-c9c67741fcec.PNG)


복사한 파일들을 붙여넣기합니다.

![13](https://user-images.githubusercontent.com/62683035/103366238-679a0980-4b05-11eb-9b20-5f6194d89370.PNG)

 <br/> <br/>
#### 5. 이미지 테스트


아무 이미지나 파일 이름을 Lenna.png로 설정해서 프로젝트 폴더 안에 저장합니다.

![15](https://user-images.githubusercontent.com/62683035/103366622-77661d80-4b06-11eb-859f-71666289587e.PNG)

main.cpp에 코드를 입력합니다.

```
#include <opencv2/imgcodecs.hpp>
#include <opencv2/videoio.hpp>
#include <opencv2/highgui.hpp>

#include <iostream>
#include <stdio.h>

using namespace cv;
using namespace std;


int main(int ac, char** av) {

	Mat img = imread("Lenna.png"); //자신이 저장시킨 이미지 이름이 입력되어야 함, 확장자까지

	imshow("img", img);
	waitKey(0);

	return 0;
}
```

실행하면 이미지가 뜨는 것을 확인할 수 있습니다.

![16](https://user-images.githubusercontent.com/62683035/103366881-03784500-4b07-11eb-920b-1cc2e2c55c38.PNG)

[출처 - 3D모델링 프린팅 후가공 전문 DIYver](https://diyver.tistory.com/50)