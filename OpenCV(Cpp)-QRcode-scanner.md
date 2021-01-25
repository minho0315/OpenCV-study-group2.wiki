### QRCodeDetector를 이용한 QRcode scanner

실행코드

```
#include "opencv2/opencv.hpp"
#include <iostream>

using namespace cv;
using namespace std;

int main(void)
{
	QRCodeDetector detector;

	Mat frame, gray;
	frame = imread("qr1.jpg");

	if (frame.empty()) {
		cerr << "Frame load failed!" << endl;
		return -1;
	}

	cvtColor(frame, gray, COLOR_BGR2GRAY);

	vector<Point> points;

	if (detector.detect(gray, points)) {
		polylines(frame, points, true, Scalar(0, 255, 255), 2);

		String info = detector.decode(gray, points);
		if (!info.empty()) {
			polylines(frame, points, true, Scalar(0, 0, 255), 2);
			cout << "Decoded Data : " << info << endl;
		}
	}

	imshow("frame", frame);
	waitKey(0);

	return 0;
}
```

<br/>

**결과화면**

![1](https://user-images.githubusercontent.com/62683035/105727658-a8ebd080-5f6e-11eb-9164-e9998b13cfbc.PNG)

![4](https://user-images.githubusercontent.com/62683035/105727672-aab59400-5f6e-11eb-9884-0d56d615a6b3.PNG)

![5](https://user-images.githubusercontent.com/62683035/105727673-aab59400-5f6e-11eb-8af2-21facb14b5cf.PNG)

![6](https://user-images.githubusercontent.com/62683035/105727680-ab4e2a80-5f6e-11eb-800b-6c669634b2a6.PNG)

![7](https://user-images.githubusercontent.com/62683035/105727684-ac7f5780-5f6e-11eb-8d37-b9f78052850b.PNG)

<br/>

오류

![2](https://user-images.githubusercontent.com/62683035/105727665-a9846700-5f6e-11eb-8e2d-651c87e22386.PNG)

![3](https://user-images.githubusercontent.com/62683035/105727667-aa1cfd80-5f6e-11eb-868b-2fe63c031117.PNG)

## 출처

https://kkokkal.tistory.com/1332

