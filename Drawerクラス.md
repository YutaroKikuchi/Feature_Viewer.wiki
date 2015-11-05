# Drawerクラス
１枚の画像に対し，線分もしくは円を描写する役割

## メソッド
* `void DrawPoints(ImageKeeper img)`  
    * ImageKeeper img:特徴点を描写したい画像  
    入力画像に特徴点を中心とした円を描写する．

* `void DrawRoutes(std::vector<ImageKeeper> &imgs, cv::Mat out, std::vector<bool> &flags)`  
    * std::vector<ImageKeeper> &imgs : 画像データを格納したvector.表示したい画像を先頭に置き，それ以降はフレームの順に並べている.
    * cv::Mat out : 特徴点の軌跡を描写した画像の出力先
    * std::vector<bool> &flags : 各特徴点に対して，軌跡の描写を行うか判定するためのフラグ．vectorの長さは表示する画像の持つ特徴点の数と等しい．  

    imgsの長さの分だけの特徴点の軌跡を,画像に描写する.

    *引数の`flags`について  
    他のメソッドでは，画像をまたいで特徴点の軌跡を描写する．画像をまたいで描写される軌跡と，本メソッドで描写される軌跡は衝突することがあるため，画像をまたいだ軌跡に対して高い優先度を設定している．そのため，描写しないメソッドを引数といて設定している．

 