#Readerクラス
nvmファイルから画像のパスと特徴点のデータを読み取り，保存します．
##属性の説明
* std::string imgpath  
    画像のパス  
* std::string nvmpath  
    nvmファイルのパス

##メソッドの説明
* `void setImg(int startline, int endline)`  
    * startline: nvmファイルで画像データが表示される最初の行  
    * endliine:  nvmファイルで画像データの最後の行  

    nvmファイルのstartlineで定義してある行から，endlineで定義してある行までを読み込む．読み込むデータは画像ファイルの名前のみ．ファイル名から，IDなどを割り振る．

* `void setFeaturePoint(int startline, int endline)`  
    * startline: nvmファイルで特徴点データが格納されている最初の行  
    * endliine:  nvmファイルで特徴点データが格納されている最後の行  

    nvmファイルのstartlineで定義してある行から，endlineで定義してある行までを読み込む．読み込むデータは\<number of measurements\>，各\<Measurement\>である．  
属性で定義してある各ikに特徴点のデータを格納する．


* `ImageKeeper getIKbyID(int cam, int id)`  
    * cam: 分割画像毎に割り振られたID  
    * id: 分割された画像に対して割り当てられたID  

    例）cam = 3 id = 18　出会った場合，ファイル名が"0018-03.jpg"のImageKeeperが返される.引数から特定の画像と特徴点データをImageKeeper型として返す．

