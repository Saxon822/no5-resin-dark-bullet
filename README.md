# 5号树脂深色子弹头

两套新产品模型与实际训练数据。fabric: YOLO26n，脏污/破损；teeth: YOLO11n，缺齿。

数据以不超过40MiB的分卷保存。按文件名顺序二进制拼接 fabric_dataset.zip.part* 或 teeth_dataset.zip.part* 即可恢复ZIP。manifest.json提供每卷SHA256。解压后的data.yaml需更新为恢复位置；audit.json保留历史来源及数据划分。标签为YOLO检测框，正常图片为空TXT。图片未在本次归档中额外加增益。

测试数据同源，不能替代独立现场验收。
