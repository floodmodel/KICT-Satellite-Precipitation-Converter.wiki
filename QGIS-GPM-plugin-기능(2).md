# 6. Make CSV
![](https://github.com/floodmodel/repository/blob/master/GPM_plugins/png/Make_csv_1.PNG)
#### ※ 참조하는 Shape File과 Tiff 파일의 좌표계가 같은 것을 가정으로 실행됩니다.

### 1. Point SHP
#### - Button[...] 을 클릭하여 shape File을 선택
#### - 참조할 Field의 이름을 FieldName text에 입력합니다. 
##### (※ Shape File의 Data Source Encoing은 UTF-8이 되어야 합니다.)
### 2. Select TIFF
### 3. Output CSV


# 7. Function
![](https://github.com/floodmodel/repository/blob/master/GPM_plugins/png/Function_1.PNG)
##### <b>※ ASC파일을 QGIS map canvas에 load 시키고 플러그인을 Reload 후 사용해야 함.</b>
##### <i>1.Reload 플러그인 설치 후. grm reload 2. 파일을 맵에 먼저 불러와야함.</i>


# 8. Make ASC
![](https://github.com/floodmodel/repository/blob/master/GPM_plugins/png/Make_ASC_1.PNG)

# 9. Satellite correction
 위성자료와 지상자료를 사용해 보정처리 결과를 생성합니다.
![](https://github.com/floodmodel/repository/blob/master/GPM_plugins/png/Satellite_correction_2.PNG)
<b>※ 파일 경로에 한글이 들어갈 경우 오류가 발생할 수 있습니다.</b>

![](https://github.com/floodmodel/repository/blob/master/GPM_plugins/png/Satellite_correction_2_User_Customize_1.PNG)
### 1) User Customize
#### - Output Path : 보정 처리된 결과 파일을 저장할 폴더를 선택할 수 있습니다.
#### - Decimal : SpinBox의 숫자를 조정하여 보정 처리 결과의 소수점 자리 표현을 지정할 수 있습니다.
       (ex. 1 = 소수점 첫째자리까지 표현)
#### - Result load into canvas : CheckBox의 check 여부에 따라 결과 파일을 qgis map canvas 상에 바로 띄울 것인지 결정
      (기본 상태는 체크상태)
#### - Make PNG : 결과 ASC 파일에 대한 PNG 파일 생성 여부 선택(체크상태이면 생성)

![](https://github.com/floodmodel/repository/blob/master/GPM_plugins/png/Satellite_correction_2_ShapFile_1.PNG)
### 2) Input Reference ShapeFile
#### <b>※ 참조되는 SHP 파일은 반드시 PRJ 파일을 가지고 있어야 합니다.</b>
#### - Button[...]클릭하여 참조할 shape file을 선택       

![](https://github.com/floodmodel/repository/blob/master/GPM_plugins/png/Satellite_correction_2_ASC_1.PNG)
### 3) Select ASC File

#### (1) Use Active Layer
<b>※ ASC파일을 QGIS map canvas에 load 시키고 플러그인을 Reload 후 사용해야 함.</b>
<i>1.Reload 플러그인 설치 후. grm reload 2. 파일을 맵에 먼저 불러와야함.</i>
- qgis map canvas 상에 올라와 있는 레이어 파일 목록을 불러옴

### (2) Use Files
- 보정처리할 ASC 파일 사용자 직접 선택
- Button [...] 이 활성화 되며 파일을 선택할 수 있음.(N개 선택 가능)

![](https://github.com/floodmodel/repository/blob/master/GPM_plugins/png/Satellite_correction_2_CSV_1.PNG)
### 4) Convert File
- Convert target : 변환할 CSV 파일 선택
- Button [...] 클릭하여 변환하고자 하는 CSV 파일을 선택할 수 있음
ex) csv 파일은 다지점 csv
![](https://github.com/floodmodel/repository/blob/master/GPM_plugins/png/Satellite_correction_csv_ex_1.PNG)

- Button[Convert] 클릭 하면 convert 완료 메시지가 뜨고 아래 CSV 리스트 목록에 변환된 목록이 열거됩니다.
![](https://github.com/floodmodel/repository/blob/master/GPM_plugins/png/Satellite_correction_csv_convertMsg.PNG)
![](https://github.com/floodmodel/repository/blob/master/GPM_plugins/png/Satellite_correction_csv_convertList.PNG)

### 5) Apply (보정 처리 실행)
![](https://github.com/floodmodel/repository/blob/master/GPM_plugins/png/Satellite_correction_APPLY.PNG)
 위성 자료(ASC) 파일과 지상 자료(CSV) 가 준비가 되었을 때 버튼을 누르면 하단의 Apply List로 보정 처리가 된 파일이 열거가 됩니다.
![](https://github.com/floodmodel/repository/blob/master/GPM_plugins/png/Satellite_correction_Apply_list_1.PNG)

# 10. Make Image
![](https://github.com/floodmodel/repository/blob/master/GPM_plugins/png/Make_image_1.PNG)
### 1. Make ASC TO PNG FILES
#### 1) Button [select ASC Files]
#### 2) Button [Make PNG Files]

### 2. Make PNG TO GIF FIle


