# **Processamento Digital de Imagens**

Começamos essa tarefa por introduzir, resumidamente, o filtro de Canny ou o detector de bordas de Canny. Trata-se de um algoritmo que utiliza os conceitos de convolução digital e de cálculo do gradiente. A princípio, Canny buscava um algoritmo ótimo que, como provado, conseguiu, porém conseguiu para os três critérios que ele estabeleceu. O primeiro critério estabelecido por Canny foi o de que as bordas encontradas devem ser o mais próximas possíveis das verdadeiras, ou seja, ter baixa taxa de erro. O segundo foi que a distância entre um ponto marcado como uma borda e o centro da borda verdadeira deve ser a menor possível. E o último foi que o número de máximos locais retornados por uma borda deve ser mínimo. 
O filtro de Canny consiste em suavizar a imagem por um filtro Gaussiano, obter a magnitude do gradiente, bem como os ângulos da imagem, aplicar a supressão de não máximos, que tem por finalidade afinar as cristas da  imagem e a limiarização por histeresse que se utiliza de dois limiares.

Esta tarefa une os conceitos utilizados pelo detector de bordas de Canny e a técnica de Pontilhismo, que é uma técnica de pintura em que pequenas manchas, círculos ou pontos são introduzidos na imagem. 

Tendo como base os dois códigos disponibilizados no site do professor, http://agostinhobritojr.github.io/tutoriais/pdi/#_detec%C3%A7%C3%A3o_de_bordas_com_o_algoritmo_de_canny[canny.cpp] e http://agostinhobritojr.github.io/tutoriais/pdi/#_canny_e_a_arte_com_pontilhismo[pontilhismo.cpp], o código foi implementado mesclando as funcionalidades de cada um deles. Foi criada uma função para a implementação do pontilhismo, seguindo a mesma ideia do código referência, onde a função circle, disponibilizada pelo OpenCV, traça círculos de raios especificados pelo usuário. Vale lembrar que antes de tudo, o filtro de Canny é aplicado utilizando a função que o próprio OpenCV fornece,  Canny,  que recebe a imagem de interesse, a matriz onde o resultado do filtro será escrito e os limiares. Por último, vale destacar que pelo filtro retornar uma imagem com bordas, em um fundo escuro, fez-se necessário  que cada pixel fosse diminuído por 255, fazendo com que a imagem ficasse clara. A imagem original e o resultado seguem logo abaixo, assim como o código. Vale lembrar que para maiores informações das funções utilizadas aqui, basta dar uma olhada no http://agostinhobritojr.github.io/tutoriais/pdi/[site do professor]


[source, c++]
-----------------
int main(int argc, char const *argv[]) {
#include "opencv2/imgproc/imgproc_c.h"
#include <iostream>
#include <opencv2/opencv.hpp>
#include <fstream>
#include <iomanip>
#include <vector>
#include <algorithm>
#include <numeric>
#include <ctime>
#include <cstdlib>

using namespace std;
using namespace cv;

#define STEP 5
#define JITTER 3
#define RAIO 2

Mat image, border, points;
int width, height, gray;


void pontilhismo(void);
int main(int argc, char** argv){

	  image= imread(argv[1], IMREAD_COLOR/*IMREAD_GRAYSCALE*/);
	  namedWindow("canny",1);
    /*----Filtro de Canny----*/
	  Canny(image, border, 5/*top_slider*/, 3*5/*3*top_slider*/);

	   width=border.size().width;
	   height=border.size().height;

	  //Para que a imagem deixe de ser preta
	  for(int i=0; i < height;i++){
	      for(int j=0; j< width;j++){
		  border.at<uchar>(i,j) = 255 - border.at<uchar>(i,j);
	    }
	  }

	  pontilhismo();

	  return 0;
	}
/*-------Função que aplica o pontilhismo-------*/
void pontilhismo(void){
  vector<int> yrange;
  vector<int> xrange;
  int x, y;

  width=border.size().width;
  height=border.size().height;

  xrange.resize(height/STEP);
  yrange.resize(width/STEP);

  iota(xrange.begin(), xrange.end(), 0);
  iota(yrange.begin(), yrange.end(), 0);

  for(uint i=0; i<xrange.size(); i++){
    xrange[i]= xrange[i]*STEP+STEP/2;
  }

  for(uint i=0; i<yrange.size(); i++){
    yrange[i]= yrange[i]*STEP+STEP/2;
  }

  points = Mat(height, width, CV_8U, Scalar(255));

  random_shuffle(xrange.begin(), xrange.end());

  for(auto i : xrange){
    random_shuffle(yrange.begin(), yrange.end());
    for(auto j : yrange){
      x = i+rand()%(2*JITTER)-JITTER+1;
      y = j+rand()%(2*JITTER)-JITTER+1;
      gray = border.at<uchar>(x,y);

      /*----Aplicação dos círculos nos pixels----*/
      circle(points,
             cv::Point(y,x),
             RAIO,
             CV_RGB(gray,gray,gray),
             -1,
             CV_AA);
    }
   }
    imwrite("cannypoints.jpg", points);
}
-----------------
### Imagem original

![Image orginal](https://github.com/thalescast/PDI/blob/master/Imagens/flor.jpg)

### Imagem aplicando o filtro de Canny juntamente com a técnica do pontilhismo

![Image processada](https://github.com/thalescast/PDI/blob/master/Imagens/cannypoints.jpg)

