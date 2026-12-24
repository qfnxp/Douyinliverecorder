<div align="center">
<h1><b>抖音直播录制工具</b></h1>
</div>

主要功能：

一、支持录制3种格式网址及批量导入

1、主播主页：https://www.douyin.com/user/MS4wLjABAAAAltwgvfEGZhxPKpLrpVYxrAE-

2、电脑端直播链接：https://live.douyin.com/xxx

3、手机端分享链接：https://v.douyin.com/xxx

4、同一主播只可选用上述任意一种方式添加直播间，如果选择多种方式添加会报重复，并在页面上方和右上角显示错误信息

二、支持录制不同清晰度的flv或者hls直播流

1、抖音平台主要提供四种清晰度：蓝光 / 超清 / 高清 / 标清 

2、时未开播的直播间添加时无法指定清晰度，一旦开播自动选择最高清晰度的flv流进行录制并在页面上方显示开播提醒

3、正在直播的直播间可以在添加的时候指定清晰度，也可以在添加完成后在网页界面设置里修改，修改后的清晰度在下次启动录制时生效

4、添加正在直播的直播间时默认选择最高清晰度flv流，可自行更改清晰度，也可改为录制hls流

5、电脑端直播链接和手机端分享链接支持仅录制声音，录制选项下拉框最后一项为仅音频

6、支持分段录制，默认配置为30分钟分段，可自行在配置文件里更改

三、录制完成自动转换格式

1、flv和hls流录制完成自动转为mp4

2、仅音频流录制完成根据配置文件的格式转换为mp3或m4a

3、flv流录制完成保留原文件，hls流不保留原文件

四、支持自定义是否监听及录制时间

1、直播间添加时默认启用自动监听检测直播间是否处于开播状态，可改为禁用，取消自动录制

2、默认24小时监听，开播自动录制，可改为指定任意时间进行录制

五、录制生成的文件名前缀支持自定义

1、配置文件config.yml里的默认配置

抖音/{{ with .Live.GetOptions.GirlName }}{{ . | filenameFilter }}{{ else }}{{ .GirlName | filenameFilter }}{{ end }}/[{{ now | date "2006-01-02 15-04-05"}}][{{ .GirlName | filenameFilter }}][{{ .GirlName | filenameFilter }}][{{ .RoomName | filenameFilter }}].flv

2、可用变量及说明

变量	            说明

.GirlName	      主播名称

.UniqueID	      抖音号

.Now	          当前时间（可通过 now 函数格式化）

3、config.yml配置示例

out_put_tmpl: "抖音/{{ .UniqueID }}/{{ now | date \"2006-01-02\" }}_{{ .GirlName | filenameFilter }}.flv"

out_put_tmpl: "{{ .GirlName | filenameFilter }}_{{ .UniqueID }}/[{{ now | date \"2006-01-02 15-04-05\" }}].flv"

使用方法（本程序仅适用于windows平台）：

1、下载“Douyinliverecorder-v1.0.zip”

2、解压缩得到“抖音直播录制工具.exe”和“config.yml”

3、自行下载ffmpeg，推荐使用ffmpeg-n8.0-16-gd8605a6b55-win64-gpl-8.0

4、根据需要修改“config.yml”里ffmpeg.exe的路径

5、运行“抖音直播录制工具.exe”
