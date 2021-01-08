# 2021-01-03

### C# OpenCV 설치하기 (OpenCVSharp4 최신버전 설치)

새 프로젝트 - 콘솔 앱(.NET Framework) - 만들기

![1](https://user-images.githubusercontent.com/62683035/104014771-f211f580-51f6-11eb-94bc-cc48f7d3832f.PNG)

<br/>

프로젝트 -  NuGet 패키지 관리 클릭

![2](https://user-images.githubusercontent.com/62683035/104014774-f211f580-51f6-11eb-913c-ccb056ead427.PNG)

<br/>

찾아보기 - 검색창에 "openCVSharp4" 검색 - OpenCvSharp4 선택 후 설치 클릭

![3](https://user-images.githubusercontent.com/62683035/104014777-f2aa8c00-51f6-11eb-8623-dd96de692c66.PNG)

<br/>

그냥 확인

![4](https://user-images.githubusercontent.com/62683035/104014778-f2aa8c00-51f6-11eb-9e6e-2d6ca9a7c4e1.PNG)

</br>

윈도우에 경우 OpenCvSharp4.runtime.win 도 선택 후 설치 클릭

![5](https://user-images.githubusercontent.com/62683035/104014765-f0483200-51f6-11eb-8f3f-62a948497de6.PNG)

그냥 확인

![6](https://user-images.githubusercontent.com/62683035/104014770-f1795f00-51f6-11eb-9671-ecbe021604f1.PNG)

</br>

설치 확인 코드
````
using OpenCvSharp;

...

class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine(Cv2.GetVersionString());
        }
    }
````
<br/>
결과

![1](https://user-images.githubusercontent.com/62683035/103484718-58cc9300-4e34-11eb-9747-0a13c68cf9da.PNG)

<br/>

### 이미지 출력

이미지 출력 코드
```
using OpenCvSharp;

...

 class Program
    {
        static void Main(string[] args)
        {
            Mat image = Cv2.ImRead("../../opencv.png");
            Cv2.ImShow("image", image);
            Cv2.WaitKey(0);
            Cv2.DestroyAllWindows();
        }
    }
```

<br/>

결과

![2](https://user-images.githubusercontent.com/62683035/103484815-f2944000-4e34-11eb-9efc-0af674d1a007.PNG)



# 2020-12-30

### C# OpenCV 설치하기(OpenCVsharp2 구버전 설치하기)

#### 1. visual studio 세팅

새 프로젝트 - Windows Forms 앱(.NET Framework) - 만들기

![1](https://user-images.githubusercontent.com/62683035/103393955-0015a580-4b69-11eb-88eb-be7b909719c3.PNG)

<br/>

#### 2. OpenCV 설치 (OpenCvSharp-AnyCPU)

상단에 프로젝트 - NuGet 패키지 관리 클릭합니다.

![2](https://user-images.githubusercontent.com/62683035/103394040-5edb1f00-4b69-11eb-95da-458dd49775b2.PNG)


찾아보기 - 검색창에 "openCVSharp" 검색 - OpenCvSharp-AnyCPU 선택 후 설치 클릭합니다.

![3](https://user-images.githubusercontent.com/62683035/103394088-c1341f80-4b69-11eb-9630-3505df61606b.PNG)


그냥 확인 클릭합니다.

![4](https://user-images.githubusercontent.com/62683035/103394268-b928af80-4b6a-11eb-907d-cffb8d9fad73.PNG)


설치됨을 클릭하여 확인합니다.

![6](https://user-images.githubusercontent.com/62683035/103394273-bfb72700-4b6a-11eb-9c7b-e228891de1aa.PNG)


시작 버튼 클릭하여 OpenCVSharp을 프로젝트에 등록합니다.

![7](https://user-images.githubusercontent.com/62683035/103394274-c0e85400-4b6a-11eb-8bfe-cae6e41cf1b1.PNG)


Form1.cs[디자인]을 클릭한 후에 상단 보기 - 도구상자를 클릭합니다.

도구상자에 PictureBoxIpl이 있는지 확인하고, 도구가 보인다면 정상 설치 완료했습니다.

![8](https://user-images.githubusercontent.com/62683035/103394338-3ce29c00-4b6b-11eb-81fa-1a1667f1faf1.PNG)

<br/>

#### 3. 이미지 출력하기

도구상자에서 PictureBoxIpol을 선택 후에 Form1에 생성합니다.

![9](https://user-images.githubusercontent.com/62683035/103394492-3a347680-4b6c-11eb-9681-a623db5fd9e8.PNG)


프로젝트 상단에 보기 - 속성 창을 클릭 후에 생성한 PictureBoxIpol을 클릭해서 속성을 설정합니다.

* size : 300, 300 
* SizeMode : StretchImage

![10](https://user-images.githubusercontent.com/62683035/103394605-e4140300-4b6c-11eb-84f6-9a16cdd78725.PNG)


pictureBoxIpol이 아닌 Form1윈도우창 아무 부분이나 더블 클릭하면 코드 창으로 넘어갑니다.

Form1_Load 메소드가 추가되어 있습니다.

![11](https://user-images.githubusercontent.com/62683035/103394732-9fd53280-4b6d-11eb-9b94-99603957c7d3.PNG)

namespace에 OpenCV를 사용할 수 있도록 선언합니다.
```
using OpenCvSharp;
```

Form1_Load 안에 코드를 추가해 줍니다.

```
private void Form1_Load(object sender, EventArgs e)
{
    using (IplImage ipl = new IplImage("../../opencv.png", LoadMode.AnyColor))
    { 
        pictureBoxIpl1.ImageIpl = ipl;
    } 
}
```

아무 이미지나 선택하여 파일 명을 "opencv.png" 로 놓고 프로젝트 파일에 넣습니다.

![12](https://user-images.githubusercontent.com/62683035/103394881-7ff23e80-4b6e-11eb-98d0-91b26ccaddf7.PNG)


시작 버튼을 눌러 실행하면 성공입니다.

![13](https://user-images.githubusercontent.com/62683035/103394940-e6775c80-4b6e-11eb-981f-ac2516264d1b.PNG)


[출처 - Daehee Yun](https://076923.github.io/posts/C-opencv-4/)











<br/>
<br/>
<br/>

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