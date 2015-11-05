# ImageKeeperクラス
　画像，特徴点などのデータを格納するためのクラス

## 属性
public:  
private:  
* int ID  
    魚眼レンズでの画像が分割されたあとの画像内でのID  

* int camID  
    画像が分割画像のどの部分か指定するID

* int ModelID
    画像はどのモデルに属しているか指定するID

* cv::Mat img  
    画像データを行列として格納する  

* std::string name  
    画像ファイルの名前
	
* std::vector\<Feature\> points  
    画像が持つ特徴点のデータのリスト．要素ごとに，特徴点のIDと2次元座標を持つ．  
	
* int rows,cols  
    画像のピクセル数


## メソッド
public:

* `void setID(int in)`  
	属性`ID`のsetter

* `int getID()`  
	属性`ID`のgetter

* `void setCamID(int in)`  
	属性`camID`のsetter

* `int getCamID()`  
	属性`camID`のgetter

* `void setModelID(int in)`  
        属性`ModelID`のsetter

* `int getModelID()`  
        属性`ModelID`のgetter

* `void setIMG(cv::Mat in)`  
	属性`img`のsetter  
	同時に`rows`と`cols`も定義する

* `cv::Mat getIMG()`  
	属性`img`のsetter

* `void setName()`  
	属性`name`のsetter

* `std::string getName()`  
	属性`name`のgetter

* `int setIDbyName()`  
	属性の`name`を基に`camID`と`ID`を定義する．処理が終了したら，0を返し終了する

* `void setFeature(int id, float x, float y)`  
	特徴点のデータを取り込み，リストに追加する．

* `int getPointsSize()`  
	1つの画像に対する特徴点の数を変えす．

* `cv::Point2f getFeature(int index)`  
	引数に示されるインデックスのFeatureの座標を返す．

* `int getFeatureID(int index)`  
	引数に示されるインデックスのFeatureのIDを返す．

* `cv::Point2f getFeaturebyID(int id)`  
	引数に示される`id`と一致する特徴点IDを持つ特徴点の座標を返す．一致する特徴点IDが存在しなかった場合，座標(0.0, 0.0)を返す．

* `int setIDbyName()`  
	属性の`name`を基に`camID`と`ID`を定義する．処理が終了したら，0を返し終了する





