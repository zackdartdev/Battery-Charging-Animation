# Bateria em CSS

O desenho usa um gradiente repetido para separar as barras. A animação muda a largura do fundo em seis passos a cada dois segundos. O valor é visual e independe da carga do aparelho.

## No terminal

Na raiz do repositório, execute os comandos abaixo.

```sh
# Python 3 · Ctrl+C encerra o servidor
python -m http.server 8000 --bind 127.0.0.1 --directory "Battery Charging"
```

## Notas de desenvolvimento

Abra [a página local](http://127.0.0.1:8000/index.html). Em `index.html`, troque temporariamente `steps(6)` por `linear`. As barras passam a preencher aos poucos. Para mudar a quantidade de segmentos, ajuste também a distância entre as faixas do gradiente. Compare com [a outra versão](http://127.0.0.1:8000/index3.html).
