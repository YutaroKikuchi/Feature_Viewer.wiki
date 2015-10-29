#LineReader
 nvmファイルを読み込み，画像データの箇所と特徴点データの箇所を検出する
## 属性について
public:  
* std::vector<int> startImg  
 画像データを記している箇所の最初の行数  
* std::vector<int> endImg  
 画像データを記している箇所の最後の行数  
* std::vector<int> startFeature  
 特徴点データを記している箇所の最初の行数  
* std::vector<int> endFeature  
 特徴点データを記している箇所の最初の行数  

private:  
* string nvmpath  
 対象のnvmファイルのパス  

## メソッドについて
public:
* `void setLineNo()`  
 nvmファイルを読み込み，画像データの箇所と特徴点データの箇所を検出する  
 出力はstartImg,endImg,startFeature,endFeature  
* `int getNumOfModel()`  
 分断されたモデルの数を返す．

private:  
* `bool isStartLine(int size, int presize)`  
  size:現在の

