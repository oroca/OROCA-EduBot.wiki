# 직접 제작하기
1. 직접 보드를 만들고 싶으면 [부품목록](https://github.com/oroca/OROCA-EduBot/blob/master/02_PCB_Files/OROCA%20EduBot_BOM_link.xlsx)을 참고하여 부품을 구입한다.

2. git허브의 [PCB](https://github.com/oroca/OROCA-EduBot/tree/master/02_PCB_Files)파일 중 거버파일을 샘플PCB 생산업체에 문의하여 제작한다.

> [주의1] 스텝모터는 50:1을 사용하고 있다.

> [주의2] OLED LCD의 vcc와 gnd핀의 순서가 각 제품마다 다르니 잘 확인 후 구입해야 한다.

# 구매하여 제작하기 
<img src="https://github.com/oroca/OROCA-EduBot/blob/master/00_EduBot_Images/01/IMG_20190407_144032.jpg" width="600">

1. 외형물을 제외한 PCB와 각 부품을  [비트버스](https://smartstore.naver.com/bitbus/products/4320082700)에서 판매하고 있다.

2. 외형물은 01_CAD_files 파일들을 참조하여 각 3D프린터에 맞게 구성하여 출력한다.

# 기구물 출력하기
  [EduBot CAD_Files](https://github.com/oroca/OROCA-EduBot/tree/master/01_CAD_Files)에서 stl파일을 각 3D프린터

# 조립 하기
 * 부품확인
  메인보드 1개, 확장보드 2개, 34mm휠 2개, 스텝모터(50:1) 2개, 스피커 1개, 볼트 및 나사( M2×6 4개, M2×10 7개) 
 <img src="https://github.com/oroca/OROCA-EduBot/blob/master/00_EduBot_Images/01/IMG_20190407_144233.jpg" width="600">.


 * 출력물 준비
  [EduBot CAD_Files](https://github.com/oroca/OROCA-EduBot/tree/master/01_CAD_Files)에서 Model2를 출력하여 아래 사진과 같이 미리 준비해 둔다.
<img src="https://github.com/oroca/OROCA-EduBot/blob/master/00_EduBot_Images/01/IMG_20190407_144552.jpg" width="600">.


 * 스텝모터 선정리
  스텝모터 선이 길다. 따라서 아래 사진과 같이 드라이버를 이용하여 모터전선을 정리한다.
<img src="https://github.com/oroca/OROCA-EduBot/blob/master/00_EduBot_Images/01/IMG_20190407_144651.jpg" width="300">
<img src="https://github.com/oroca/OROCA-EduBot/blob/master/00_EduBot_Images/01/IMG_20190407_144830.jpg" width="300">.

 * 모터조립하기
  M2×10mm 나사를 이용하여 양쪽 모터를 결합한다.
<img src="https://github.com/oroca/OROCA-EduBot/blob/master/00_EduBot_Images/01/IMG_20190407_144914.jpg" width="300">
<img src="https://github.com/oroca/OROCA-EduBot/blob/master/00_EduBot_Images/01/IMG_20190407_145114.jpg" width="300">.
