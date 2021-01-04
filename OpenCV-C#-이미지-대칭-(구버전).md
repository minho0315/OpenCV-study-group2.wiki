# 2021-01-04
<br/>


### 1. 도구상자에서 PictureBoxIpl 4개를 Form 에 생성합니다.<br/>
(원본, 좌우대칭, 상하대칭, 상하좌우대칭)

<img src="https://user-images.githubusercontent.com/62785823/103551440-aeb14180-4eed-11eb-921a-33a1e548fdd9.png">


<br/><br/><br/><br/>

### 2. Form1_Load 를 만들고, 코드를 수정합니다

````
using OpenCvSharp;

...

 private void Form1_Load(object sender, EventArgs e)
        {
            IplImage ipl = new IplImage("../../ThankYou.jpg", LoadMode.AnyColor);
            pictureBoxIpl1.ImageIpl = ipl;

            OpenCV Convert = new OpenCV();
            pictureBoxIpl2.ImageIpl = Convert.Symmetry_LR(ipl); // 좌우대칭 코드
            pictureBoxIpl3.ImageIpl = Convert.Symmetry_UD(ipl); // 상하대칭 코드
            pictureBoxIpl4.ImageIpl = Convert.Symmetry_UDLR(ipl); // 상하좌우대칭 코드
        }
````

<br/><br/><br/>
### 3. OpenCV 객체 Convert의 Symmetry_ 코드를 정의합니다.

````

...

        class OpenCV
        {
            IplImage symm;

            public IplImage Symmetry_LR(IplImage src) // 좌우대칭
            {
                symm = new IplImage(src.Size, BitDepth.U8, 3);
                Cv.Flip(src, symm, FlipMode.Y);
                return symm;
            }
            public IplImage Symmetry_UD(IplImage src) // 상하대칭
            {
                symm = new IplImage(src.Size, BitDepth.U8, 3);
                Cv.Flip(src, symm, FlipMode.X);
                return symm;
            }
            public IplImage Symmetry_UDLR(IplImage src) // 상하좌우 대칭
            {
                symm = new IplImage(src.Size, BitDepth.U8, 3);
                Cv.Flip(src, symm, FlipMode.XY);
                return symm;
            }
````
<br/><br/><br/>
*설명<br/>
````
 symm = new IplImage(src.Size, BitDepth.U8, 3); // 이 코드는 symm에 메모리 확보를 위해 선언하는 코드이고,
                                                // IplImage(크기, 정밀도, 채널)을 입력받습니다.
````
<br/>


````
Cv.Flip() 코드가 입력받는 값은 Cv.Flip(원본, 결과, 대칭방향) 입니다.
````


<br/><br/><br/>
### 4. 추가적으로, 영상처리에서는 메모리관리가 매우 중요하므로, 클래스에 IDisposable 인터페이스를 추가합니다.
* IDisposable란 관리되지 않은 메모리 해제를 위해 사용됩니다. (Dispose()를 구현해야함!)
* Dispose()에서 이미지의 메모리 할당을 해제합니다.


````
 class OpenCV : IDisposable
        {
            ...
        }

        ...

         public void Dispose()
            {
                if (symm != null) Cv.ReleaseImage(symm);
            }
````

![3](https://user-images.githubusercontent.com/62785823/103551565-d86a6880-4eed-11eb-8367-40794f826218.png)
<br/><br/><br/><br/><br/>
## *결과화면*
![5](https://user-images.githubusercontent.com/62785823/103553628-10bf7600-4ef1-11eb-909b-d95722926b52.PNG)


<br/><br/><br/><br/>
### 구버전이 더 이상 유지 관리되지 않으므로 이후에는 최신버전을 사용하겠습니다.
![123](https://user-images.githubusercontent.com/62785823/103554126-c5f22e00-4ef1-11eb-9ba2-0448ef164caf.PNG)
