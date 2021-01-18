실행 코드

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using OpenCvSharp;
using OpenCvSharp.Blob;

namespace KeyboardLabeling
{
    class Program
    {
        static void Main(string[] args)
        {
            Mat src = new Mat("../../keyboard.png");
            Mat bin = new Mat();
            Mat binary = new Mat();

            src = src.SubMat(new Rect(300, 300, 1000, 1000)); // 이미지 자르기

            Cv2.CvtColor(src, bin, ColorConversionCodes.BGR2GRAY); // gray
            Cv2.Threshold(bin, binary, 125, 255, ThresholdTypes.BinaryInv); //이진화

            Mat result = new Mat(src.Size(), MatType.CV_8UC3);
            CvBlobs blobs = new CvBlobs();
            blobs.Label(binary);
            blobs.RenderBlobs(src, result);

            foreach (var item in blobs)
            {
                CvBlob b = item.Value;
                Cv2.Circle(result, b.Contour.StartingPoint, 4, Scalar.Red, 2, LineTypes.AntiAlias);
                Cv2.PutText(result, b.Label.ToString(), new Point(b.Centroid.X, b.Centroid.Y),
                    HersheyFonts.HersheyComplex, 1, Scalar.Yellow, 2, LineTypes.AntiAlias);
            }

            Cv2.ImShow("src", src);
            Cv2.ImShow("binary", binary);
            Cv2.ImShow("result", result);
            Cv2.WaitKey(0);

        }
    }
}

```

<br/>

**결과화면**

이미지 전처리

![2](https://user-images.githubusercontent.com/62683035/104884227-5ed08100-59a9-11eb-975b-8137827e6c2e.PNG)

labeling

![3](https://user-images.githubusercontent.com/62683035/104884224-5e37ea80-59a9-11eb-8219-3b8cbaa76eaf.PNG)


<br/>

### 부족한 점

키보드의 사각형만 인식할 수 있게 이미지 전처리를 해야 하는데 부족했던 것 같다.


