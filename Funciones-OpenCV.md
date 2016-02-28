- **[Mat::at](http://docs.opencv.org/2.4/modules/core/doc/basic_structures.html#mat-at):** devuelve una referencia al elemento específico de la matriz de la imagen.
```c++
image.at<Vec3b>(Point(col, row)) = Vec3b(0, 0, 0);
```
- **[calcHist](http://docs.opencv.org/2.4/modules/imgproc/doc/histograms.html?highlight=calchist#calchist):** calcula el histograma de un conjunto de matrices.
```c++
calcHist(&bgr_planes[0], 1, 0, Mat(), b_hist, 1, &histSize, &histRange, uniform, accumulate);
```
- **[normalize](http://docs.opencv.org/2.4/modules/core/doc/operations_on_arrays.html?highlight=normalize#normalize):** normaliza la norma o el rango de los valores de una matriz.
```c++
normalize(b_hist, b_hist, 0, histImage.rows, NORM_MINMAX, -1, Mat()); 
```
- **[line](http://docs.opencv.org/2.4/modules/core/doc/operations_on_arrays.html?highlight=normalize#normalize):** dibuja una línea conectando dos puntos.
```c++
line(histImage,
  Point(bin_width * (i - 1), hist_height - cvRound(r_hist.at<float>(i - 1))),
  Point(bin_width * (i), hist_height - cvRound(r_hist.at<float>(i))),
  Scalar(0, 0, 255), 2, 8, 0);
```
- **[LUT](http://docs.opencv.org/2.4/modules/core/doc/operations_on_arrays.html?highlight=lut#lut)**: crea una look-up table para transformar una array.
```c++
Mat lut(1, 256, CV_8U);
for (int i = 0; i < 256; i++) {
  lut.at<uchar>(i) = 255 - i; // Invert
}
LUT(image, lut, result);
```