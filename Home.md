# **Processamento Digital de Imagens**
## Tarefa 1

[source, c++]
-----------------
int main(int argc, char const *argv[]) {

  Mat imagem = imread(argv[1], CV_LOAD_IMAGE_GRAYSCALE);
  Mat imagem1, imagem2, imagem3, imagem4;

  int largura = imagem.rows;
  int altura = imagem.cols;
  Mat nova_imagem(0,0, altura, largura);
  nova_imagem = imagem;
-----------------