# ImageViewer
    １２枚の画像を結合してウィンドウに表示する．
## 属性
* int numCam  
    画像の分割数を定義する．今回は１２となる
* int lengh  
    描写する軌跡の長さを定義する．

## メソッド
* `void setWindow()`  
    表示するウィンドウの設定を行う

* `int ImageViewer::showImgsTheta(std::vector<ImageKeeper> &imgs, std::vector<ImageKeeper> &preimgs)`  
    * std::vecotr<ImageKeeper> imgs  
        表示する画像をvectorとして参照渡しをする    
    * std::vector<ImageKeeper> preimgs  
        1フレーム前に表示された画像をvectorとして参照渡しをする．

    Thetaによって撮影し，１２分割された画像を表示する．
    表示した画像ないの特徴点が，ベクトルpreimgsに存在する場合，特徴点の軌跡として，preimgs内の特徴点とimgs内の特徴点の座標間に線分を描写する