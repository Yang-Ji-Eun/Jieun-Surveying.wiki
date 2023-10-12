저는 부산에 있는 동물병원 위치를 모아보았습니다.

1. 먼저 국가공간정보포털>행정구역시군구_경계>부산 zip 데이터를 다운로드 합니다.
<img width="776" alt="스크린샷 2023-10-12 185425" src="https://github.com/Yang-Ji-Eun/Jieun-Surveying/assets/144323734/d76b70c1-c905-4f16-89fd-997afa44f29a">

2. 공공테이터포털에 들어가서 경도와 위도 정보가 포함된 동물병원 위치 정보 csv 파일을 다운로드 받습니다.

3. QGIS에서 OpenStreetMap을 엽니다.
<img width="1280" alt="스크린샷 2023-10-12 190816" src="https://github.com/Yang-Ji-Eun/Jieun-Surveying/assets/144323734/1a9d5326-c2b4-46f4-8c79-e59fb62a880e">
오른쪽 하단에 보이듯 현재 좌표계는 EPSG:5186으로 설정되어있음을 알 수 있다.

4. 다운 받았던 부산 zip 파일에서 쉐이프 파일을 QGIS에서 엽니다.
<img width="1280" alt="스크린샷 2023-10-12 194120" src="https://github.com/Yang-Ji-Eun/Jieun-Surveying/assets/144323734/0bfcff55-d96b-441d-a7e1-3fde67e78dea">
<img width="1280" alt="스크린샷 2023-10-12 195403" src="https://github.com/Yang-Ji-Eun/Jieun-Surveying/assets/144323734/f301fbcc-dab0-4ba6-b656-caf62e6183fd">
<img width="1280" alt="스크린샷 2023-10-12 195414" src="https://github.com/Yang-Ji-Eun/Jieun-Surveying/assets/144323734/695e3e3c-de14-41f6-a969-f6c286a41eed">
심볼의 불투명도를 줄여서 지도와 일치하는지 확인합니다.

5. 레이어>레이어추가>구분자로 분리된 텍스트 레이어 추가로 들어가서 다운받은 csv 파일들을 엽니다.
<img width="1280" alt="스크린샷 2023-10-12 214147" src="https://github.com/Yang-Ji-Eun/Jieun-Surveying/assets/144323734/c735bae1-d7c5-4cea-a75a-04af211078ae">

6. 레이어 각각의 속성테이블을 확인하고 공통된 부분을 확인합니다.
<img width="812" alt="스크린샷 2023-10-12 214301" src="https://github.com/Yang-Ji-Eun/Jieun-Surveying/assets/144323734/3e361575-dea7-4306-ba68-3d9bac8c5e85">
<img width="812" alt="스크린샷 2023-10-12 214241" src="https://github.com/Yang-Ji-Eun/Jieun-Surveying/assets/144323734/7332a1b2-3e18-4142-8ec4-682296f0448d">
<img width="812" alt="스크린샷 2023-10-12 214248" src="https://github.com/Yang-Ji-Eun/Jieun-Surveying/assets/144323734/3bcbf0cf-36db-495c-90b9-61a83a996a0e">
<img width="812" alt="스크린샷 2023-10-12 214254" src="https://github.com/Yang-Ji-Eun/Jieun-Surveying/assets/144323734/a25dbd24-da58-4945-b64e-13573a01d22b">

7. SGG_NM과 시군구를 조인시킵니다.
<img width="414" alt="스크린샷 2023-10-12 214624" src="https://github.com/Yang-Ji-Eun/Jieun-Surveying/assets/144323734/0cfb02fb-f3ed-454b-8c0a-1740eb744bec">

8. 인터넷에서 적당한 부산 행정구역 사진을 다운 받습니다.
![부산광역시_행정구역](https://github.com/Yang-Ji-Eun/Jieun-Surveying/assets/144323734/a71e93d5-9688-4744-878e-69653e3edead)

8. 지오랜퍼런스 플러그인에 들어가서 행정구역 사진을 띄우고 GCP를 11개 찍습니다.
<img width="898" alt="스크린샷 2023-10-13 001019" src="https://github.com/Yang-Ji-Eun/Jieun-Surveying/assets/144323734/eeecc773-c353-4882-99bb-a61515689bef">
<img width="898" alt="스크린샷 2023-10-13 001735" src="https://github.com/Yang-Ji-Eun/Jieun-Surveying/assets/144323734/5abeedd1-c225-4575-986a-dbb43d2a4bfa">

9. 지오래퍼런싱을 실행하면 완료됩니다.
<img width="1280" alt="스크린샷 2023-10-13 002524" src="https://github.com/Yang-Ji-Eun/Jieun-Surveying/assets/144323734/92469e88-501c-49b7-8a0c-c6a36e461015">

