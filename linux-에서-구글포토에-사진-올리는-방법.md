= linux 에서 구글포토에 사진 올리는 방법 =

== gphotos-uploader-cli 사용 ==

* gphotos-uploader-cli 를 이용하여 linux(ubuntu)에서 구글포토로 사진/영상 Upload.

* https://gphotosuploader.github.io/gphotos-uploader-cli/#/getting-started

=== google-api-app 생성 ===

* Google Photos API를 사용하기 위해서, google-api-app을 만들고, app에 구글포토 사용할 계정의 gmail id 수동 등록 필요.(테스트모드이므로 gmail id 수동 등록)
* 해당 app 생성하면 APIAppCredentials(ClientID/ClientSecret) 정보를 가져올수 있음.

=== gphoto-uploader-cli init ===

* ~/.gphotos-uploader-cli 디렉토리에 config.hjson 파일을 만들어줌.
* 위에서 만든 google-api-app 의 APIAppCredentials 값을 config.hjson 에 설정.

=== gphoto-uploader-cli auth ===

* google OAuth 화면 접속해서, access_token 을 local에 저장.
* access_token 값에 대한 password 설정.

=== gphoto-uploader-cli push ===

* access_token에 대한 password 치면, config.hjson 에 등록된 대상directory 안의 사진/영상 파일들이 구글포토에 Upload 됨.