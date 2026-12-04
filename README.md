# epg
电视电子节目

## 节目单文件

由 GitHub Actions 自动更新，每天 4 次（北京时间约 00:30 / 06:30 / 12:30 / 18:30）：

- XML: https://raw.githubusercontent.com/qjtv/epg/main/e.xml
- 压缩包: https://raw.githubusercontent.com/qjtv/epg/main/e.xml.gz

合并源：epg.51zmt.top (e1/e2)、kuke31/xmlgz、zzq1234567890/epg；下载后繁转简，按「频道 ID」与「频道 + 日期」整块去重，时区统一为 +0800。

手动触发：Actions → EPG Update → Run workflow
