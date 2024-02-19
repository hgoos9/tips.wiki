# git useful command


## git diff summary

* git diff --stat ${rev}

```
goos2@bm100 ~/project/kokoon-v3-api/api (develop)$ git diff --stat 16bb72872a251c184a6cb3961a799d456cd1bdf9
 api/app.js                        |   2 ++
 api/config/local.json             |   6 ++++++
 api/curl_test/refresh.sh          |   2 +-
 api/curl_test/task_create.sh      |  15 ++++++++-------
 api/curl_test/task_get.sh         |  10 ++++++++--
 api/curl_test/video_sample_all.sh |  16 ++++++++++++++++
 api/curl_test/video_sample_get.sh |  26 ++++++++++++++++++++++++++
 api/routes/sample.js              | 123 +++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
 8 files changed, 190 insertions(+), 10 deletions(-)
goos2@bm100 ~/project/kokoon-v3-api/api (develop)$
```

## 특정 파일의 버전별 수정 내역(history) 모두 보기.

* git log -p ${file}

```
git log -p api/app.js
```