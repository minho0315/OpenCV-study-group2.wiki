### [OMR 검출을 위한 이해](https://github.com/minho0315/OpenCV-study-group2/wiki/OMR-%EA%B2%80%EC%B6%9C%EC%9D%84-%EC%9C%84%ED%95%9C-%EC%9D%B4%ED%95%B4)

# 2021-02-03

### imread(파일명); 상황에 맞게 파일명 다르게 사용하기
```
...
        int i = 1; // 몇번째 학생인지를 나타내는 변수

void OMR()
{
        ...
        string filename = "omr_test_";
        filename.append(to_string(i));
        filename.append(".png");

        image = imread(filename, IMREAD_COLOR);
        // image = imread("omr_test_(?).png");
        ...

        i++;
}


int main()
{
    int n; // 학생의 수 (OMR 카드 수)
    cout << "학생의 수를 입력해주세요 : ";
    cin >> n;

    for (int i = 0; i < n; i++) {
        OMR();
    }
    ...
}

```



# 2021-02-01

### 프로젝트 제목 

OpenCV를 활용한 OMR카드 인식

### 프로젝트 내용 및 배경

QR코드 인식 프로그램을 응용한 프로젝트로, 현재 객관식 답안 채점을 위해 사용하고 있는 OMR 채점 시스템을<br/>
opencv로 코딩, 프로그램화 하고 채점 기능 등 여러가지 추가기능을 구현하는것을 목표로 잡았다.

### 목표
OMR을 정확하게 인식 (이미지를 보고 인식)<br/>
채점 기능<br/>
평균, 각 문제에 대한 정답률, 석차, 학점 등등 추가기능 제공

### 사용언어
C++

### 참조

https://www.pyimagesearch.com/2016/10/03/bubble-sheet-multiple-choice-scanner-and-test-grader-using-omr-python-and-opencv/
