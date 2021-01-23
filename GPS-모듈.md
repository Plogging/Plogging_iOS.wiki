# GPS 모듈 개발 :round_pushpin:



## 개요

* 서비스 내 사용자 위치 정보를 활용하는 기능들을 구현하여 Manager 형식으로 제공
* 위치 정보에 대해 MapView 를 주입하면, 사용자 이동 경로에 대해 주입된 맵뷰에 오버레이를 입힘
* 위치 데이터 필터링 (오차: 10m 내외 / 최소 변동 거리: 10m / 시간 오차: 10초 내외)
* 일정 주기(신규 좌표 정보 10개)로 좌표 정보 백업 진행 로직 구현



## 주요 기능

### PathManager

#### Field

* locationList : [CLLocation]
  * 수신된 위치 정보 저장 배열
* distance : Integer
  * 사용자 이동 거리 총합 (단위 : meter)
* mapView : MKMapView
  * 경로 및 사용자 위치를 랜더링할 주입된 맵뷰 
* backupManager: BackupManager
  * 백업 관련 기능 수행 커스텀 객체
* locationManager: CLLocationManager
  * OS에 위치 정보 수집 요청 관련 객체



#### Feature Method

* init
  * 초기화 및 랜더링 대상될 맵뷰 주입
* startLocationUpdate
  * 위치 정보 수집 시작
* stopLocationUpdate
  * 위치 정보 수집 종료
  * 좌표 백업 데이터 제거
* drawPathOnMap
  * 수집된 경로 좌표에 대해 맵뷰에 경로 오버레이 렌더링
* retrievePath / backupPath
  * 경로 좌표 리스트 (locaitonList) 복구 / 백업 진행



#### Flow

**startLocationUpdate** >> (위치 정보 갱신 시, 시스템 콜백) **locationManager** >> **drawPathOnMap** (measureMapRegion > createPolyLine) >> **mapview.addOverlay** >> (시스템 콜백) **mapView(_, overlay)** >> **경로 출력**



### BackupManager

#### Entity

* Latitude: [Double]
* Longitude: [Double]
* startTime: Date
* endTime: Date



#### Feature Method

* performBackgroundTask로 쿼링을 진행



## Todo

* DB 스키마 및 쿼링 로직 최적화

* 리펙토링