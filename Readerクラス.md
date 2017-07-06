# Readerクラス
nvmファイルから画像のパスと特徴点のデータを読み取り，保存します．
## 属性の説明
* std::string imgpath  
    画像のパス  

* std::string nvmpath  
    nvmファイルのパス

* unsigned long int currentID  
    各画像に割り振られるID．nvmファイルには記されていないため，ソース上で割り振る．

* unsigned long int prevID  
    特徴点データを画像データに紐付けするために用いる

* unsigned long int currentFeatureID  
    各特徴点に割り振られるID

* std::vector<std::string> FeatureData  
    nvmファイルから取得した特徴点データをstring型として一時的に格納する

* `int modelID`  
    断裂した各モデルに割り振られるID．nvmファイルには記されていないため，ソース上で割り振る
    
public:  
* std::vector\<ImageKeeper\> ik  
    nvmファイルから取得した画像のデータをImageKeeper形式で格納する

## メソッドの説明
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

* `string getfileName(string in)`  
    * in: 画像データを記述した行の文字列

    画像データを記述してある文字列から,画像データのファイル名だけを抜き取り,文字列として返す.

* `void splitFeatureData(string in, vector<string> &FeatureData)`  
    * in: 特徴点データを記述した行の文字列
    * FeatureData: 特徴点データをstringで記述する

    特徴点データを行単位で入力し,それぞれの値をベクトルFeatureDataに分割する。