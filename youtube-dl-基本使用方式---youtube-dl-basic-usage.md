## 命令格式總覽（取自 youtube-dl manpage 使用手冊）
`$ youtube-dl OPTIONS (#options) URL [URL...]`

## 自動以程式預設值下載（會儘量用最高畫質，但是*目前* Youtube 1080p 及以上畫質不支援以此方式下載）
### 命令格式
```
$ youtube-dl 〈媒體網址〉
```

### 使用範例
```
$ youtube-dl "https://www.youtube.com/watch?v=iAy0tG56ZYg"
[youtube] iAy0tG56ZYg: Downloading video info webpage
[youtube] iAy0tG56ZYg: Extracting video information
[youtube] iAy0tG56ZYg: Downloading DASH manifest
[download] Destination: 奧步？台灣的選舉文化 -《台灣二三事》第0集 'Taiwan Trivia' Ep0 - Election-iAy0tG56ZYg.mp4
[download] 100% of 42.63MiB in 00:11
...
```

## 列出媒體可下載的（畫面與音訊編碼）格式(--list-formats)
### 命令格式
```
$ youtube-dl --list-formats 〈媒體網址〉
```

### 使用範例
```
$ youtube-dl --list-formats "https://www.youtube.com/watch?v=iAy0tG56ZYg"
[youtube] Confirming age
[youtube] iAy0tG56ZYg: Downloading webpage
[youtube] iAy0tG56ZYg: Downloading video info webpage
[youtube] iAy0tG56ZYg: Extracting video information
[youtube] iAy0tG56ZYg: Downloading DASH manifest
[info] Available formats for iAy0tG56ZYg:
format code extension resolution  note 
139         m4a       audio only  DASH audio   53k , audio@ 48k (22050Hz), 1.44MiB (worst)
171         webm      audio only  DASH audio  122k , audio@128k (44100Hz), 3.27MiB
140         m4a       audio only  DASH audio  133k , audio@128k (44100Hz), 3.83MiB
172         webm      audio only  DASH audio  189k , audio@256k (44100Hz), 4.96MiB
141         m4a       audio only  DASH audio  260k , audio@256k (44100Hz), 7.61MiB
278         webm      256x144     DASH video  101k , webm container, VP9, video only, 1.34MiB
160         mp4       256x144     DASH video  128k , video only, 3.09MiB
242         webm      426x240     DASH video  353k , video only, 3.01MiB
133         mp4       426x240     DASH video  288k , video only, 6.97MiB
243         webm      640x360     DASH video  785k , video only, 5.21MiB
134         mp4       640x360     DASH video  606k , video only, 7.23MiB
244         webm      854x480     DASH video 1507k , video only, 8.15MiB
135         mp4       854x480     DASH video 1128k , video only, 13.48MiB
247         webm      1280x720    DASH video 2271k , video only, 14.79MiB
136         mp4       1280x720    DASH video 2247k , video only, 23.90MiB
248         webm      1920x1080   DASH video 7240k , video only, 27.94MiB
137         mp4       1920x1080   DASH video 4154k , video only, 41.36MiB
17          3gp       176x144     
36          3gp       320x240     
5           flv       400x240     
43          webm      640x360     
18          mp4       640x360     
22          mp4       1280x720    (best)
$ 
```

## 指定以特定格式下載媒體（基本）(--format)
### 命令格式
```
$ youtube-dl --format 〈格式代碼（youtube-dl --list-format 命令輸出內容的「format code」欄位）〉 〈媒體網址〉
```

### 使用範例
```
$ youtube-dl --format 18 "https://www.youtube.com/watch?v=iAy0tG56ZYg"
[youtube] Confirming age
[youtube] iAy0tG56ZYg: Downloading webpage
[youtube] iAy0tG56ZYg: Downloading video info webpage
[youtube] iAy0tG56ZYg: Extracting video information
[youtube] iAy0tG56ZYg: Downloading DASH manifest
[download] Destination: 奧步？台灣的選舉文化 -《台灣二三事》第0集 'Taiwan Trivia' Ep0 - Election-iAy0tG56ZYg.mp4
[download] 100% of 13.71MiB in 00:03
$ 
```

## 指定以特定格式下載媒體（用來下載影像資料流跟音訊資料流分開的 DASH 串流影片格式，`youtube-dl` 會分別將影像跟音訊資料抓下來後使用 FFmpeg/Libav 的轉檔命令(ffmpeg/avconv) 合併成單一影片檔案）(--format)
### 命令格式
```
$ youtube-dl --format 〈影像資料流格式代碼〉+〈音訊資料流格式代碼〉 〈媒體網址〉
```

### 使用範例
```
% youtube-dl --format 137+141 "https://www.youtube.com/watch?v=iAy0tG56ZYg"
[youtube] Confirming age
[youtube] iAy0tG56ZYg: Downloading webpage
[youtube] iAy0tG56ZYg: Downloading video info webpage
[youtube] iAy0tG56ZYg: Extracting video information
[youtube] iAy0tG56ZYg: Downloading DASH manifest
[download] Destination: 奧步？台灣的選舉文化 -《台灣二三事》第0集 'Taiwan Trivia' Ep0 - Election-iAy0tG56ZYg.f137.mp4
[download] 100% of 41.36MiB in 00:11
[download] Destination: 奧步？台灣的選舉文化 -《台灣二三事》第0集 'Taiwan Trivia' Ep0 - Election-iAy0tG56ZYg.f141.m4a
[download] 100% of 7.61MiB in 00:03
[ffmpeg] Merging formats into "奧步？台灣的選舉文化 -《台灣二三事》第0集 'Taiwan Trivia' Ep0 - Election-iAy0tG56ZYg.mp4"
$ 
```

## 列出媒體可下載的字幕格式(--list-subs)
### 命令格式
```
$ youtube-dl --list-subs 〈影像資料流格式代碼〉+〈音訊資料流格式代碼〉 〈媒體網址〉
```

### 使用範例
```
$ youtube-dl --list-subs "https://www.youtube.com/watch?v=iAy0tG56ZYg"
[youtube] Confirming age
[youtube] iAy0tG56ZYg: Downloading webpage
[youtube] iAy0tG56ZYg: Downloading video info webpage
[youtube] iAy0tG56ZYg: Extracting video information
[youtube] iAy0tG56ZYg: Looking for automatic captions
[youtube] iAy0tG56ZYg: Downloading XML
WARNING: Video doesn't have automatic captions
[youtube] iAy0tG56ZYg: Available subtitles for video: zh-TW,en,ja
[youtube] iAy0tG56ZYg: Available automatic captions for video:
$ 
```

## 下載媒體的同時下載(--write-sub)指定語言(--sub-lang)的媒體字幕
### 命令格式
```
$ youtube-dl --write-sub --sub-lang 〈以英式逗號間格的，youtube-dl --list-subs 命令輸出的字幕語言代碼序列〉  〈媒體網址〉
```

### 使用範例
```
$ youtube-dl --write-sub --sub-lang en,zh-TW,ja "https://www.youtube.com/watch?v=iAy0tG56ZYg"
[youtube] Confirming age
[youtube] iAy0tG56ZYg: Downloading webpage
[youtube] iAy0tG56ZYg: Downloading video info webpage
[youtube] iAy0tG56ZYg: Extracting video information
[youtube] iAy0tG56ZYg: Downloading DASH manifest
[info] Writing video subtitles to: 奧步？台灣的選舉文化 -《台灣二三事》第0集 'Taiwan Trivia' Ep0 - Election-iAy0tG56ZYg.zh-TW.srt
[info] Writing video subtitles to: 奧步？台灣的選舉文化 -《台灣二三事》第0集 'Taiwan Trivia' Ep0 - Election-iAy0tG56ZYg.en.srt
[info] Writing video subtitles to: 奧步？台灣的選舉文化 -《台灣二三事》第0集 'Taiwan Trivia' Ep0 - Election-iAy0tG56ZYg.ja.srt
[download] 奧步？台灣的選舉文化 -《台灣二三事》第0集 'Taiwan Trivia' Ep0 - Election-iAy0tG56ZYg.mp4 has already been downloaded
$ 
```

## 參考資料<br>Reference
* youtube-dl 的 manpage 使用手冊