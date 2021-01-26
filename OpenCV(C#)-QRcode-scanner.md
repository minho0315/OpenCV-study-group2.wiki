### ZXing.Net 을 이용한 QRcode scanner

프로젝트 -> Nuget 패키지 관리 -> ZXing.Net 설치

![1](https://user-images.githubusercontent.com/62683035/105834479-dc316c80-600d-11eb-8c33-9de9e48429c3.PNG)

<br/>

실행코드

```
using System;
using System.Collections.Generic;
using System.Drawing;
using System.Linq;
using System.Numerics;
using System.Text;
using System.Threading.Tasks;
using OpenCvSharp;
using OpenCvSharp.Blob;
using ZXing;

namespace QRcodeApp
{
    class Program
    {
        static void Main(string[] args)
        {
            Mat src = Cv2.ImRead("../../qrcode2.png");

            // create a barcode reader instance
            var barcodeReader = new BarcodeReader();

            // create an in memory bitmap
            var barcodeBitmap = (Bitmap)Bitmap.FromFile("../../qrcode2.png");

            // decode the barcode from the in memory bitmap
            var barcodeResult = barcodeReader.Decode(barcodeBitmap);

            // output results to consoles
            Console.WriteLine($"Decoded barcode text: {barcodeResult?.Text}");
            Console.WriteLine($"Barcode format: {barcodeResult?.BarcodeFormat}");


            Cv2.ImShow("src", src);

            Cv2.WaitKey(0);
            Cv2.DestroyAllWindows();

        }
    }
}
```

<br/>

**결과**

![2](https://user-images.githubusercontent.com/62683035/105834685-21ee3500-600e-11eb-94ee-ffaef450b1c9.PNG)

### 부족한점

.png 파일만 가능하고 이미지는 해석못한다.

## 출처

https://jeremylindsayni.wordpress.com/2016/04/02/how-to-read-and-create-barcode-images-using-c-and-zxing-net/

<br/><br/>

## WindowForm

실행코드

```
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.IO;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;
using ZXing;
using ZXing.Common;


namespace QRcodeApp2
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }

        public string decoded;
        
        private void button1_Click(object sender, EventArgs e)
        {
            pictureBox1.Image = Bitmap.FromFile("../../qrcode.png");
            pictureBox1.SizeMode = PictureBoxSizeMode.Zoom;

            BarcodeReader reader = new BarcodeReader(); 
            Result result = reader.Decode((Bitmap)pictureBox1.Image);
            if (result != null)
            {
                decoded = "Decode : " + result.ToString() + "\r\n Type : " + result.BarcodeFormat.ToString();
                if (decoded != "")
                {
                    textBox1.Text = decoded;
                }
            }
            else 
                MessageBox.Show("바코드나 QR코드를 비추세요!");
        }
    }
}
```

<br/>

**결과**

![3](https://user-images.githubusercontent.com/62683035/105835210-de47fb00-600e-11eb-8114-150eda28e262.PNG)

### 부족한점

.png 파일만 가능하고 이미지는 해석못한다.

## 출처

https://jjungwooo.tistory.com/98