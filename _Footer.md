## 四角形の認識
https://dev.classmethod.jp/articles/avfoundation-opencv-findcontours/

や

https://tatsy.github.io/programming-for-beginners/python/figure-detection/

は助けになる.要は直線近似と、角が4つであること。

`cv::approxPolyDP(~~~);`
    と  `if (approx.size() == 4) {}`

角度の変換はいかほどに必要だろうか？