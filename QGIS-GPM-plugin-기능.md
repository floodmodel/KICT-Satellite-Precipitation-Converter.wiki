# 1. Data Download
 지정한 날짜의 대량의 데이터 파일을 다운로드할 수 있는 BAT FILE을 바탕화면에 생성한다.
![](https://github.com/floodmodel/repository/blob/master/GPM_plugins/png/data_download_1.PNG)

1. Start 에서 QDateEdit를 시작하는 날짜를 지정.
2. End 에서 QDateEdit를 끝나는 날짜를 지정.
3. Data Download path 폴더 경로를 Button[...] 으로 지정할 수 있다.
4. Button [OK]를 클릭하면 바탕화면에 GPM_data_download.bat 파일이 생성된다.
5. 배치파일을 실행하면, 지정한 날짜에 해당하는 데이터를 다운받을 수 있음.
6. 생성된 배치파일은 더블클릭을 하면 자동으로 실행되고 데이터가 다운로드 됩니다.
   다운로드 된 데이터는 사용자가 지정한 폴더에 배치파일이 생성된 날짜시간 폴더 내에 저장됩니다.


# 2. HDF5 to Convert
 HDF5 포맷의 레이어를 TIFF 포맷으로 변환한다.
![](https://github.com/floodmodel/repository/blob/master/GPM_plugins/png/hdf5_convert_1.PNG)
1. HDF_Convert 메뉴를 선택했을 때 Button [Select HDF5 files]를 클릭하여 HDF5 파일들을 선택하면 Layer List 목록에 선택한 파일들이 열거 됩니다.
2. HDF5 내부 Path와  HDF5 내부 Name은 기본 값이 Grid , precipitationCal 로 되어있음. (변경 가능)
3. Button [...] 을 클릭하여 선택한 레이어가 변환되었을 때 저장될 폴더 경로를 선택

4. Layer List 목록의 레이어들이 Button [Apply]를 클릭하면 지정한 폴더 경로에 변환된 TIFF 파일이 생성된다.
5. 변환이 완료된 파일의 목록은 CLIP 메뉴의 Layer list 에서 확인할 수 있다.
   이때 _Convert로 끝마치는 file이 가로세로방향 오류를 조정한 최종본이다.
* 하단의 프로그레스 바로 진행률을 볼 수 있으나 프로그레스바가 정지하였다가 100%로 되는 경우가 있습니다.

# 3. Clip
![](https://github.com/floodmodel/repository/blob/master/GPM_plugins/png/clip_1.PNG)

# 4. UTM
![](https://github.com/floodmodel/repository/blob/master/GPM_plugins/png/utm_1.PNG)

# 5. Accum
![](https://github.com/floodmodel/repository/blob/master/GPM_plugins/png/Accum_1.PNG)

# 6. Make CSV
![](https://github.com/floodmodel/repository/blob/master/GPM_plugins/png/Make_csv_1.PNG)

# 7. Function
![](https://github.com/floodmodel/repository/blob/master/GPM_plugins/png/Function_1.PNG)

# 8. Make ASC
![](https://github.com/floodmodel/repository/blob/master/GPM_plugins/png/Make_ASC_1.PNG)

# 9. Satellite correction
 위성자료와 지상자료를 사용해 보정처리 결과를 생성합니다.
![](https://github.com/floodmodel/repository/blob/master/GPM_plugins/png/Satellite_correction_2.PNG)
※ 파일 경로에 한글이 들어갈 경우 오류가 발생할 수 있습니다.
![](https://github.com/floodmodel/repository/blob/master/GPM_plugins/png/Satellite_correction_2_User_Customize_1.PNG)
1) User Customize
- Output Path : 보정 처리된 결과 파일을 저장할 폴더를 선택할 수 있습니다.
- Decimal : SpinBox의 숫자를 조정하여 보정 처리 결과의 소수점 자리 표현을 지정할 수 있습니다.
(ex. 1 = 소수점 첫째자리까지 표현)
- Result load into canvas : CheckBox의 check 여부에 따라 결과 파일을 qgis map canvas 상에 바로 띄울 것인지 결정(기본 상태는 체크상태)
- Make PNG : 결과 ASC 파일에 대한 PNG 파일 생성 여부 선택(체크상태이면 생성)

![](https://github.com/floodmodel/repository/blob/master/GPM_plugins/png/Satellite_correction_2_ShapFile_1.PNG)
2) Input Reference ShapeFile
- Button[...]클릭하여 참조할 shape file을 선택

![](https://github.com/floodmodel/repository/blob/master/GPM_plugins/png/Satellite_correction_2_ASC_1.PNG)
3) Select ASC File

(1) Use Active Layer
<b>※ ASC파일을 QGIS map canvas에 load 시키고 플러그인을 Reload 후 사용해야 함.</b>
1.Reload 플러그인 설치 후. grm reload 2. 파일을 맵에 먼저 불러와야함.

- qgis map canvas 상에 올라와 있는 ASC 파일 목록을 불러옴

(2) Use Files
: 보정처리할 ASC 파일  사용자 직접 선택
: Button [...] 이 활성화 되며 파일을 선택할 수 있음.



(2) Use Files

![](https://github.com/floodmodel/repository/blob/master/GPM_plugins/png/Satellite_correction_2_CSV_1.PNG)
4) Convert File
- Convert target : 변환할 CSV 파일 선택
- Button [...] 클릭하여 변환하고자 하는 CSV 파일을 선택할 수 있음
- Button[Convert] 클릭 하면 아래 CSV 리스트 목록에 변환된 목록이 열거됨.



![](https://github.com/floodmodel/repository/blob/master/GPM_plugins/png/Satellite_correction_APPLY.PNG)

![](https://github.com/floodmodel/repository/blob/master/GPM_plugins/png/Satellite_correction_Apply_list_1.PNG)

# 10. Make Image
![](https://github.com/floodmodel/repository/blob/master/GPM_plugins/png/Make_image_1.PNG)