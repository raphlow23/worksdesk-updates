# Works Desk updates

Windows x64용 비공식 네이버웍스 전용 창 Works Desk의 업데이트 배포 저장소입니다. 네이버클라우드에서 운영하는 공식 저장소가 아닙니다.

Works Desk 2.1 이상은 시작 시점과 실행 중 6시간마다 `latest.txt`를 확인합니다. 새 버전이 있으면 앱에 내장된 공개 키로 서명을 확인하고, ZIP의 SHA-256 값을 대조한 후 다음 실행에 적용합니다. 열린 작업을 자동으로 종료하지 않습니다.

버전별 ZIP은 자동 업데이트용 내부 패키지입니다. 처음 사용할 때는 별도로 받은 `WorksDesk.exe`로 시작해 주세요. 앱에서 **더 보기 → 업데이트 확인**을 선택하면 즉시 확인할 수 있습니다.

배포 ZIP에는 Microsoft Edge WebView2 구성 요소의 LICENSE.txt 및 NOTICE.txt가 포함됩니다.
