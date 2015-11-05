## 属性
* `int FID`  
    特徴点ごとに割り当てられたID

* `cv::Point2f point`  
    特徴点の画像上の座標  

## メソッド

* `void fixPoint(int rows, int cols)`  
    * rows : nvmファイル上で示されるx座標
    * cols : nvmファイル上で示されるy座標

    nvmファイル上の座標と画像上の座標は,原点のとり方が異なるので調整するメソッド