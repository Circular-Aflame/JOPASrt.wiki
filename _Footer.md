# 参考项目成品
https://easypronunciation.com/zh/japanese-kanji-to-romaji-converter 输入日语即可标出日语发音网站

https://www.isuntone.com/ai.html 声通引擎的评测指标可以作为参考

https://www.gavo.t.u-tokyo.ac.jp/ojad/phrasing OJAD除评分外词句声调等全标注功能，教科书单词检索等。

https://techcommunity.microsoft.com/t5/ai-cognitive-services-blog/speech-service-update-hierarchical-transformer-for-pronunciation/ba-p/3740866 微软的发音评估做法

#语音识别模型系统：
[Investigation of Modeling Units for Mandarin Speech Recognition Using Dfsmn-ctc-smbr](https://ieeexplore.ieee.org/document/8683859)

# 语料数据库
https://github.com/Kyubyong/css10 含有日语朗读书籍的数据

https://research.nii.ac.jp/src/en/UME-JRF.html 含有外国学生阅读的日语语音数据库，附有日语老师的评分，语料库需要申请

# 模型论文
https://kns.cnki.net/kcms2/article/abstract?v=3uoqIhG8C475KOm_zrgu4lQARvep2SAk6nr4r5tSd-_pTaPGgq4znKj5RSjU08A8gznt2ry4D3a1G3oDbhlWODgUgsETzaq6&uniplatform=NZKPT 对英语发音质量的评价，里面对音准和音调的评价有一定的借鉴意义

https://kns.cnki.net/kcms2/article/abstract?v=sUjTZS0WmEgMdb8g5QYDRP4dA8wYJlKjicwz4xaWbwArUXd7I_hGa36bd3O0R-bUyjeCy1bvZ6sdNm496dCXxSirtyz_KxpWAi1QHmDtLLKbyD2vl6ffF0pJKuL-C-PnUkGKalMcGzLE1uASGHtMN8SGbzrRkVNd&uniplatform=NZKPT 系统整体设计和一些实现可供参考

https://arxiv.org/abs/2109.15166 PortaSpeech模型介绍，里面涉及melspectrogram的生成

# GitHub可用库
https://github.com/google/visqol 谷歌的开源评分模型

https://github.com/jameslyons/python_speech_features Python提取语音特征的MFCC算法库

https://github.com/keonlee9420/PortaSpeech Python实现文本直接到语音

https://github.com/tyiannak/pyAudioAnalysis/wiki 一个语音处理库，可以获取语音的处理后的特征值