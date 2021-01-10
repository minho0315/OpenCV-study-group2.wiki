

# 2020-12-31



#### 1. OpenCvSharp4를 다운받습니다.
<img src="https://user-images.githubusercontent.com/62785823/103407545-62d76300-4ba2-11eb-83ec-3d67f459cfb8.PNG" width="80%" height="80%">




<br/><br/>

#### 2. Form에서 콘솔을 실행시키기 위해 속성 - 출력형식을 콘솔 애플리케이션으로 바꿉니다.
<img src="https://user-images.githubusercontent.com/62785823/103408224-e98d3f80-4ba4-11eb-8ef5-65345bb443f2.png" width="80%" height="80%">

<br/><br/>


<img src="https://user-images.githubusercontent.com/62785823/103408539-49d0b100-4ba6-11eb-8796-40d9eb64419e.png" width="70%" height="70%">


<br/><br/>

#### 3. Console.WriteLine(Cv2.GetVersionString()); 을 입력 후 실행해봅니다. (에러 발생)

<img src="https://user-images.githubusercontent.com/62785823/103408412-b9926c00-4ba5-11eb-8d82-eab6faa9e3a2.png" width="70%" height="70%">


<img src="https://user-images.githubusercontent.com/62785823/103408725-19d5dd80-4ba7-11eb-934c-bc51de79a955.png" width="70%" height="70%">

<br/>


디버깅 해보면 OpenCvSharpExtern.dll 파일을 찾을 수 없다고 나옵니다.

<br/><br/>


#### 4. https://github.com/shimat/opencvsharp/releases 에서 OpenCvSharp 알집을 다운받습니다.
<img src="https://user-images.githubusercontent.com/62785823/103408834-91a40800-4ba7-11eb-9530-adaa15d44a38.PNG" width="70%" height="70%">

#### 5. 알집에서 Ctrl+F 를 입력하여 extern.dll 파일을 찾은 뒤 버전에 맞는 파일을 다운받습니다.

<img src="https://user-images.githubusercontent.com/62785823/103408836-92d53500-4ba7-11eb-9f11-d55b2357781e.PNG" width="70%" height="70%">

#### 6. 다운받은 파일을 프로젝트 폴더로 이동시킵니다.
<img src="https://user-images.githubusercontent.com/62785823/103408840-94066200-4ba7-11eb-9b48-5e2e0c400e1f.png" width="70%" height="70%">

#### 7. 추가-기존항목에서 다운받은 dll 파일을 추가합니다.
<img src="https://user-images.githubusercontent.com/62785823/103408844-949ef880-4ba7-11eb-9b3c-fe66cf2aed03.png" width="70%" height="70%">

<img src="https://user-images.githubusercontent.com/62785823/103408845-95d02580-4ba7-11eb-8731-672609d6e7ff.PNG" width="70%" height="70%">



#### 8. dll 파일을 클릭 후 출력 디렉터리에 복사를 항상 복사로 변경합니다.
<img src="https://user-images.githubusercontent.com/62785823/103408848-9668bc00-4ba7-11eb-890d-958abec52ffb.png" width="70%" height="70%">



#### 9. Any CPU에서 구성관리자 - 새로만들기 - 다운받은 버전으로 바꿉니다.
<img src="https://user-images.githubusercontent.com/62785823/103408851-97015280-4ba7-11eb-8e42-9b0411ce9cad.png" width="70%" height="70%">


<img src="https://user-images.githubusercontent.com/62785823/103408853-98327f80-4ba7-11eb-93cb-4e1f167e8885.png" width="70%" height="70%">


<img src="https://user-images.githubusercontent.com/62785823/103408855-98cb1600-4ba7-11eb-926f-1e130c5a9e8e.png" width="70%" height="70%">


#### 10. 실행하면 버전이 출력됩니다. (오류해결)

<img src="https://user-images.githubusercontent.com/62785823/103408856-99fc4300-4ba7-11eb-95d0-7dc582e5a0f3.png" width="70%" height="70%">



<br/><br/><br/><br/><br/>
출처 : https://yyman.tistory.com/1350